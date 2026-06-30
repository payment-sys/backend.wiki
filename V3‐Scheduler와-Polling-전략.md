# Scheduler 사용 이유

메모리 이슈를 통해 DB를 Command Queue(Buffer)와 같은 역할로 둠에 따라, Queue의 데이터를 소비하기 위한 방식이 필요하였습니다.

DB를 Buffer로 사용하기 때문에, 서버에서 DB에 물어보는 형식의 단방향 Consume 방식을 사용해야 헀습니다.

이때, 사용될 수 있는 방식이 Polling, CDC가 있었습니다.

CDC를 적용하기에는 DEBEZIUM을 공부해야 했기 때문에, Polling 방식의 Consume 방식을 채택하였습니다.

폴링 방식을 구현하기 위해서는 주기마다 DB 조회가 필요했습니다.

이를 위해서, Spring Boot의 Scheduler를 사용하였습니다.

# Consumer와 Woker의 분리

Scheduler를 통한 비동기 구간은 아래의 세 가지 작업이 이뤄집니다.

1. BATCH_SIZE 만큼의 `PaymentPayload`를 가져옵니다.
2. 결제 API에 승인 요청을 보내 결괏값을 받아옵니다.
3. 결괏값을 DB에 저장합니다.

이때, 결제 API는 약 1~1.3초의 시간이 소요됩니다.

Scheduler는 1개의 쓰레드를 통해 DB의 저장 데이터를 가져옵니다.

만일, 결제 API에서 응답이 늦게 도착하거나, 장애가 난다면, 다음 polling 자체 지연으로 이어질 수 있었습니다.

때문에, Worker Thread가 수행해야 할 2,3번과 Poller Thread가 수행해야 할 1번을 격리해야 했습니다.

이를 위해, 동기적인 방식이 아닌, 비동기적 방식으로 작업을 새로운 Worker Thread Pool에 제출하는 방식을 채택하였습니다.(join vs 비동기)

# Batch Size, Batch Interval, Worker Count의 관계

요청이 들어오면 DB에 적재되고, Polling을 통해 Batch 해온 데이터로 Worker가 작업을 수행합니다.

즉, 이와 같은 식이 성립합니다.

```
DB에 요청이 쌓이지 않게 하는 조건

초당 소비량(Batch Size / Batch Interval) >= 초당 생산량(요청량 / 1초)
```

```
Worker Thread Pool 버퍼에 BackLog가 쌓이지 않게 하는 조건

초당 처리량(Worker Count / 평균 작업 처리 시간) >= 초당 소비량(Batch Size / Batch Interval)
```

### DB에 요청이 쌓이지 않게 하는 방법

`초당소비량(Batch Size / Batch Interval) >= 초당 생산량(요청량 / 1초)`

해당 프로젝트에서 목표 RPS는 200으로 요청량을 200을 고정할 수 있겠습니다.

이는 Rate Limiter나 필터 Semaphore를 통해 제어할 수 있습니다.

또한, Batch Size / Batch Interval이 200보다 크거나 같아야 합니다.

이는 처리량과 관련이 있기 때문에, 처리량과 같이 고려해야 합니다.

# Worker Thread Pool 버퍼에 BackLog가 쌓이지 않게 하는 방법

`초당 처리량(Worker Count / 평균 작업 처리 시간) >= 초당 소비량(Batch Size / Batch Interval)`

결국, DB에 완료된 결과를 최소의 Latency로 반영하기 위해서는 초당 소비량보다, 초당 처리량이 더 크거나 같아야 했습니다.

때문에, 위를 바탕으로 테스트를 진행하였습니다.

# 최적의 설정값을 위한 가이드

<img width="723" height="463" alt="{E0C97C2A-E079-448A-B19D-95428EE025FB}" src="https://github.com/user-attachments/assets/914ea000-65fc-47fa-8480-29f035b441c0" />

하나의 API이 하나의 트랜잭션으로 끝나는 것이 아닌, 여러 구간으로 나뉘어져 있었습니다.

때문에, 각 구간 별 처리량과 동시성 한계를 확인하여, 최적의 값을 설정하였습니다.

# 요청을 받아 저장하는 구간

이 구간은 비교적 속도가 빠릅니다. 또한, 1개의 트랜잭션과 긴밀한 연관이 있었습니다.

200RPS를 병목 없이 처리하기 위해서는 HikariCP의 커넥션 풀을 초 당 200개씩 잡고 사용할 수 있어야 했습니다.

가상 쓰레드 옵션을 켜놨기 때문에, `Semaphore`를 이용하여, max Worker, max Wait count, max Wait-Time을 비교하였습니다.

나머지 변인들로 인한 노이즈를 제거하기 위해, 다른 구간들의 HikariCP 이용을 제한하여 테스트를 수행하였습니다.



