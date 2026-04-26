# 문제 발생

<img width="250" height="121" alt="image" src="https://github.com/user-attachments/assets/96141b51-b541-446b-ad84-02ad119eb49a" />

20개의 결제 승인 요청을 50초 간 총 1000개의 요청의 성능 테스트 진행하였습니다.

<img width="99" height="101" alt="image" src="https://github.com/user-attachments/assets/d1dcac50-8c59-4397-b4d0-d1d6df7c5833" />

총 1000개의 요청 중 에러율 30퍼센트로 특정 구간에서 예외가 폭등하였습니다.

# 이상 징후 발견

우선, 메트릭 수집과 테스트 결과를 통해 이상 징후를 발견하였습니다.

### 이상 징후 발견1 : 비 상식적인 에러율

20 RPS의 요청을 진행하며, 에러율이 비상식적으로 상승하였습니다.

### 이상 징후 발견2 : Latency 급증

<img width="437" height="322" alt="image" src="https://github.com/user-attachments/assets/9de16b88-ffc7-4a6f-81b6-1675ab3d9065" />

해당 API에서 p95와 p99가 22~23초까지 치솟았습니다.

또한, 평균 latency도 동시에 높은 것으로 보아 대부분의 요청이 평균적으로 느렸음을 볼 수 있었습니다.

# 영향 범위 확인

<img width="565" height="146" alt="image" src="https://github.com/user-attachments/assets/13ec5097-fea9-4f3d-bea0-0eca0b327923" />

> 요청의 처리 순서는 위의 사진과 같습니다. 때문에, 앞 단부터 차례로 메트릭을 관측했습니다.

### Tomcat

<img width="300" height="180" alt="image" src="https://github.com/user-attachments/assets/63cc531f-e6fb-4be2-b454-a46d1bf6a592" />

<img width="300" height="180" alt="image" src="https://github.com/user-attachments/assets/2a66e7e9-6519-4136-b885-1b52966b4a8a" />

```
1. 총 300개 이상의 커넥션
2. min: 10 max: 200 queue: 100으로 쓰레드가 200개까지 만들어짐
3. 3XX - 200 >= 100 이기 때문에, 더 이상 작업 요청을 저장하지 못함
```
> 즉, 높은 Latency와 낮은 Throughput으로 응답이 매우 길게 지연됐음을 알 수 있었습니다.

### JVM + CPU

<img width="1000" height="180" alt="image" src="https://github.com/user-attachments/assets/edb8d0f7-3945-453b-95df-56d3f9d8a927" />

```
1. 자원은 딱히 병목이 될만한 지점이 보이지 않음
```
> 서버 자원은 병목이 될만한 지점이 보이지 않았습니다.

### HikariCP

<img width="920" height="243" alt="image" src="https://github.com/user-attachments/assets/8e5099ff-dd80-47c2-9dde-6530345c0c5d" />

```
1. Hikaricp 커넥션 습득 평균 시간이 16초에 육박
2. 평균 풀 점유 시간이 1.xx초 대 최대 2
3. 따라, 200 가까운 PENDING 상태의 커넥션
```
> 즉, 커넥션 점유 시간 1~2초대로, 요청이 200개 가량 쌓여, 16초 가량의 평균 대기 시간을 만들어 냄을 알 수 있었습니다. 

# 로그 확인

로그는 방대합니다. 때문에, 메트릭을 통한 대략적인 범위를 분석 후 로그를 분석 해보았습니다.

### Hikaricp Connection 점유 실패 로그와 Reject Socket 로그

<img width="1602" height="34" alt="image" src="https://github.com/user-attachments/assets/09408d64-e7b8-4ba4-bb9b-e59ed87a9d7b" />

<img width="1783" height="171" alt="image" src="https://github.com/user-attachments/assets/15ea4d9a-71a3-487a-a14d-dda45b444ee6" />

```
1. 특정 요청이 Hikaricp Connection을 얻지 못해 timeout

2. 특정 요청이 톰캣 작업 대기 큐에 대기하지 못해 reject
```
> 메트릭으로 본 aquire 시간과 200개 가량의 PENDING 상태의 커넥션의 결과임을 알 수 있었습니다.

# 원인 분석

위에서 살펴본 이상 징후와 범위들은 아래와 같이 정리될 수 있었습니다.

1. `Hikaricp 커넥션 점유 시간이 길었기` 때문에, `PENDING 커넥션이 쌓였`다.
2. `PENDING 커넥션이 쌓였기` 때문에, `acquire 시간이 길어`졌다.
3. `acquire 시간이 길어졌기` 때문에, 톰캣 `워커 쓰레드는 늦게 반환`되었다.
4. `톰캣 워커 쓰레드가 늦게 반환`됐기 때문에, `작업 대기 큐가 쌓였`다.
5. `작업 대기 큐 포화`됐기 때문에, `reject 예외`가 났다.

결론적으로 작업 대기 큐 포화로 인한 예외였습니다.

작업 대기 큐 포화를 안정적으로 처리하기 위해서는 아래와 같았습니다.

```
톰캣
1. 목표 RPS는 20이다.
2. 톰캣 쓰레드 최대 사이즈는 200이고, 큐 사이즈는 100이다.
3. 15초 간 쓰레드를 점유 시 워커 쓰레드 사용 불가 예외가 발생한다.

HikariCP
1. 목표 RPS는 20이다.
2. 커넥션 사이즈는 10이다.
3. 0.5초 간 커넥션을 점유 시 커넥션 풀에 커넥션이 없다.

-> 총 2개의 트랜잭션이 있다. 1개의 요청은 10초 간 쓰레드를 점유할 수 있으며, 두 트랜잭션 동안 0.5초의 커넥션을 점유할 수 있다.
-> 즉, 최대 9.5초의 실행 시간을 점유할 수 있고, 트랜잭션 각각 0.5 / 2 = 0.25초의 커넥션을 점유할 수 있다.
```

# 영향 범위 확인

SpringBoot에서 커넥션 점유와 관련이 있는 흐름은 아래와 같습니다.

<img width="800" height="133" alt="image" src="https://github.com/user-attachments/assets/2d3ef380-eff4-4896-bfe2-ea3fa06ba389" />

커넥션을 점유함에 있어, 어플리케이션의 추상화 코드 보다는 슬로우 쿼리를 먼저 확인해보았습니다.

### 슬로우 쿼리 확인

슬로우 쿼리의 기준은 각 트랜잭션에 허용된 최대 시간 0.2초로 잡았습니다.

<img width="438" height="98" alt="image" src="https://github.com/user-attachments/assets/dcd8dd15-7e03-4c5f-af16-7c33a263bc14" />

슬로우 쿼리는 없었습니다.

즉, DB 실행 병목을 뺀 나머지 어플리케이션 커넥션 점유 혹은 네트워크 문제임을 인식했습니다.

# 원인 분석

***외부 api 호출(대기) 직후 커넥션을 획득하려는 쓰레드가 20개 이상이다.***

<img width="82" height="430" alt="image" src="https://github.com/user-attachments/assets/62862cba-920d-49a3-99ae-0a03fefe5d1d" />

로그에서도 균등하지 못한 외부 API 완료 시각을 나타내고 있었습니다.

```
20 RPS로 요청은 평균적으로 유입되었지만,
외부 API 응답 시간이 균등하지 않아 외부 API 완료 직후 TX2 진입 요청이 특정 시점에 몰렸다.

이때 신규 요청의 TX1도 동시에 유입되면서 HikariCP 커넥션 획득 경쟁이 발생했고,
pool size 10의 처리 가능량을 순간적으로 초과했다.

그 결과 HikariCP pending thread가 증가했고, connection acquire time이 급증했다.
커넥션을 기다리는 동안 Tomcat worker thread도 반환되지 못해 queue가 포화되었다.
```

때문에, 동기 모델에서 해결 방안은 Hikaricp 커넥션 갯수를 늘리는 수 밖에 없었습니다.

<img width="470" height="180" alt="image" src="https://github.com/user-attachments/assets/8f13cb1d-37ba-4a69-a425-262c3460781d" />

에러율은 0.3%로 완화됐지만,

<img width="619" height="149" alt="image" src="https://github.com/user-attachments/assets/f8c412f3-9de7-4dc9-b078-564face360c8" />

슬로우 쿼리가 증가하였습니다.

