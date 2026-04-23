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
3. 3XX - 200 >= 100 이기 때문에, 더 이상 작업 요청을 저장하지 못하고, 
=> 3가지 응답(포화 시)
```
> 즉, 높은 Latency와 낮은 Throughput으로 응답이 매우 길게 지연됐음을 알 수 있었습니다.

### JVM + CPU

<img width="1000" height="180" alt="image" src="https://github.com/user-attachments/assets/edb8d0f7-3945-453b-95df-56d3f9d8a927" />


```
1. 
```

### HikariCP

<img width="920" height="243" alt="image" src="https://github.com/user-attachments/assets/8e5099ff-dd80-47c2-9dde-6530345c0c5d" />






