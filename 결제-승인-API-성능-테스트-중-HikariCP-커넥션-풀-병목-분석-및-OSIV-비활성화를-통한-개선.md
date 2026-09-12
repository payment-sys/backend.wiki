# 문제 발생

<img width="250" height="121" alt="image" src="https://github.com/user-attachments/assets/96141b51-b541-446b-ad84-02ad119eb49a" />

20개의 결제 승인 요청을 50초 간 총 1000개의 요청의 성능 테스트 진행하였습니다.

<img width="99" height="101" alt="image" src="https://github.com/user-attachments/assets/d1dcac50-8c59-4397-b4d0-d1d6df7c5833" />

총 1000개의 요청 중 에러율 30퍼센트로 특정 구간에서 예외가 폭등하였습니다.

# 이상 징후 발견1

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

> 결론적으로 HikariCP 커넥션 점유 시간 증가로 인한 작업 대기 큐 포화 예외였습니다.

# 영향 범위 확인

<img width="600" height="120" alt="image" src="https://github.com/user-attachments/assets/15c3f9e5-e13d-4978-b6cf-54c55b1e6645" />

Spring Boot JPA는 기본적으로 OSIV(Open Session In View)를 활성화합니다.

OSIV는 요청이 끝날 때까지 EntityManager와 영속성 컨텍스트를 열어두는 기능입니다.

OSIV가 활성화되면 요청 범위까지 EntityManager와 영속성 컨텍스트가 유지됩니다.
이 자체가 항상 커넥션 점유를 의미하지는 않습니다.

하지만 현재 환경에서는 Hibernate의 커넥션 처리 방식과 요청 범위의 EntityManager 유지가 결합되면서,
첫 DB 접근 이후 커넥션 반납 시점이 요청 종료 시점까지 지연된 것으로 가정했습니다.

즉, 커넥션 반납으로 영향 범위를 축소하였습니다.

# 로그 확인

### OSIV OFF 요청 시 커넥션 상태 - 로그 확인

<img width="780" height="41" alt="image" src="https://github.com/user-attachments/assets/c41508d8-ad83-4c2b-b10f-3a10aa777b26" />

<img width="1381" height="42" alt="image" src="https://github.com/user-attachments/assets/4a075343-37d3-4c43-9994-a6211d60adc1" />

### OSIV ON 요청 시 커넥션 상태 - 로그 확인

<img width="717" height="31" alt="image" src="https://github.com/user-attachments/assets/2432f381-6bbe-4560-a6b1-352c5727aae0" />

<img width="682" height="40" alt="image" src="https://github.com/user-attachments/assets/54ea8ec6-3941-4fcb-a8bd-f2cb786554ba" />

사진에서 보이는 것과 같이, OSIV ON 시 `validateApprovalReq()`에서 얻어온 커넥션을 요청 끝까지 반환하지 않음을 볼 수 있었습니다.

<img width="300" height="180" alt="image" src="https://github.com/user-attachments/assets/e191b650-2bf2-4921-89f3-3e0d23061a89" />
 
<img width="287" height="180" alt="image" src="https://github.com/user-attachments/assets/4b45aa27-9bcb-42fc-a3f4-d1ebc9c99765" />

왼쪽은 OSIV ON, 오른쪽은 OSIV OFF 입니다.

커넥션을 반환하지 않았기 때문에, 외부 API 호출(1초) 간 커넥션을 점유하게 되었고, 이로 무수히 많은 타임아웃이 발생하게 되었으며, 워커 쓰레드 또한 고갈되었습니다.

# 원인 분석

OSIV는 커넥션 자체가 아니라, EntityManager를 요청 시작 시 생성합니다.

<img width="756" height="15" alt="image" src="https://github.com/user-attachments/assets/84b7ad73-b205-4821-a1d7-6eacc0a6bd43" />

위처럼 스프링 부트의 Connection-Handling-Mode의 default값은 `delayed_acquisition_and_hold`이었습니다.

Hibernate는 Session 해제 시 커넥션을 풀에 반납하는 설정이었습니다.

EntityManager는 Hibernate라는 구현체를 표준 API로 Session의 Persistence Context 등 ORM 구현체를 사용합니다.

위의 내용을 정리하자면,

```
1. OSIV로 EntityManager가 요청과 생명 주기가 같다.
2. 첫 커넥션 획득 로직 시 HikariCP에서 커넥션을 가져온다.
3. 트랜잭션 범위가 끝나도, EntityManager가 아직 살아있기 때문에, 커넥션을 반환하지 않는다.
4. 요청 검증 트랜잭션, 외부 API 호출, 호출 결과 저장 트랜잭션 모두 하나의 커넥션을 통해 수행된다.
5. 1초를 포함한 2개의 트랜잭션을 하나의 커넥션을 통해 수행되기 때문에, 병목의 원인이된다.
```

이와 같았습니다.  

# 문제 해결

### 1. Connection Handling Mode 설정

|| 옵션 | 커넥션 획득 시점 | 반환 시점 |
| -- | -- | -- | -- |
|1|IMMEDIATE_ACQUISITION_AND_HOLD | Session 열릴 때 | Session 닫힐 때 |
|2|DELAYED_ACQUISITION_AND_HOLD | SQL 필요할 때 | Session 닫힐 때 |
|3|DELAYED_ACQUISITION_AND_RELEASE_AFTER_STATEMENT | SQL 필요할 때 | statement 실행 후 |
|4|DELAYED_ACQUISITION_AND_RELEASE_BEFORE_TRANSACTION_COMPLETION | SQL 필요할 때 | commit/rollback 직전 |
|5|DELAYED_ACQUISITION_AND_RELEASE_AFTER_TRANSACTION | SQL 필요할 때 | 트랜잭션 완료 후 |

위와 같은 설정 중 JTA에서 사용되는 3, 4번 그리고, 병목의 원인이었던 1,2 번을 제외하고, 5번 `DELAYED_ACQUISITION_AND_RELEASE_AFTER_TRANSACTION`을 사용하면 커넥션 점유를 해당 트랜잭션에서만 할 수 있게 할 수 있었습니다.

### 2. OSIV 끄기

OSIV는 @Transaction 이후에도 지연 로딩을 이용할 수 있게 하기 위해 나온 기능입니다.

현재는 코드 가독성 또는 성능을 위해 @Transaction 내부에서만 영속 책임을 갖기 때문에, 끄는 방법도 있었습니다.

# 결론

결론적으로, OSIV는 현재 필요하지 않는 기능이기 때문에, Session을 @Transaction 메서드 내부에서만 살려두는 방식으로 OSIV 설정을 비활성화 시켜주었습니다.

<img width="453" height="172" alt="image" src="https://github.com/user-attachments/assets/5a836a8d-6da2-4bb4-9800-d1bd9619d0e7" />

위와 같은 방식으로 20RPS 테스트에서는 에러율 42%->0%로 개선할 수 있었습니다.

<img width="399" height="206" alt="image" src="https://github.com/user-attachments/assets/7fe663aa-7b53-4a5b-b5a2-618e67ffb768" />

하지만, 목표인 200RPS에서 2초 이상의 p99가 나타나며, 다시 테스트를 실패하게 됩니다.

<img width="399" height="206" alt="image" src="https://github.com/user-attachments/assets/1e619931-f73d-424f-b78c-129534c1d964" />
