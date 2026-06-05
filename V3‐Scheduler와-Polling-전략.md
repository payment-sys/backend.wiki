# Scheduler 사용 이유

메모리 이슈를 통해 DB를 Command Queue(Buffer)와 같은 역할로 둠에 따라, Queue의 데이터를 소비하기 위한 방식이 필요하였습니다.

DB를 Buffer로 사용하기 때문에, 서버에서 DB에 물어보는 형식의 단방향 Consume 방식을 사용해야 헀습니다.

이때, 사용될 수 있는 방식이 Polling, CDC가 있었습니다.

CDC를 적용하기에는 DEBEZIUM을 공부해야 했기 때문에, Polling 방식의 Consume 방식을 채택하였습니다.

폴링 방식을 구현하기 위해서는 주기마다 DB 조회가 필요했습니다.

이를 위해서, Spring Boot의 Scheduler를 사용하였습니다.

# Consumer와 Woker의 분리

Scheduler를 통한 비동기 구간은 아래의 세 가지 작업이 이뤄집니다.

1. BATCH_SIZE 만큼의 Ids를 가져옵니다.
2. 결제 API에 승인 요청을 보내 결괏값을 받아옵니다.
3. 결괏값을 DB에 저장합니다.

이때, 결제 API는 약 1초의 시간이 소요됩니다.

Scheduler는 1개의 쓰레드를 통해 DB의 저장 데이터를 가져옵니다.

만일, 결제 API에서 응답이 늦게 도착하거나, 장애가 난다면, 다음 polling 자체 지연으로 이어질 수 있었습니다.

때문에, Worker Thread가 수행해야할 2,3번과 Poller Thread가 수행해야할 1번을 격리해야 했습니다.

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

|변수|설명|
|Batch Size|쿼리 Limit으로 Batch Size는 가장 바꾸기 쉬움. 리소스 소모라 하더라도, Worker 보다 적은 리소스 사용|
|Batch Interval|요청 처리 시간 뿐만 아니라 추가적인 Batch Interval 대기 때문에, Delay 없음|
|Worker 갯수|쓰레드 생성과 삭제, 리소스 소모로 인해 고정 후 사용 권장|
|Worker 평균 처리 시간| 고정 불가, 계속된 추적이 필요|

Worker Count / 평균 작업 처리 시간 >= Batch Size / Batch Interval >= 요청량 / 1초

`Worker Count / 평균 작업 처리 시간`을 크게 만들면 크게 할 수록 `Batch Size / Batch Interval` 또한 커질 수 있음

`Batch Size / Batch Interval`이 커질 수록 요청량 증가 가능합니다.

즉, 가장 먼저 `Worker Count / 평균 작업 처리 시간`의 최적 값을 찾는 것이 필요합니다.

