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

Polling을 통해 Batch 해온 데이터로 Worker가 작업을 수행합니다.

즉, 이와 같은 식이 성립합니다.

```
처리율(Worker Count * Worker 처리 시간) >= 유입량(Batch Size * Batch 시간)
```

