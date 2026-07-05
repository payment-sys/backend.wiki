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

때문에, 각 구간 별 관측해야 하는 지표와 해당 지표의 성능을 확인하며 테스트를 진행하였습니다.

# 요청을 받아 저장하는 구간 - HikariCP와 요청 대기

이 구간은 비교적 속도가 빨라, Major GC 확률이 낮아 비교적 메모리 효율이 좋은 구간이었습니다.

또한, 1개의 트랜잭션과 긴밀한 연관이 있었습니다. 

> 관측 지표: HikariCP 사용량과 그에 따른 요청 대기 병목

200RPS를 병목 없이 처리하기 위해서는 HikariCP 내 제한된 커넥션으로 초당 200개의 짧은 DB 작업을 처리할 수 있어야 했습니다.

가상 쓰레드 옵션을 켜놨기 때문에, `Semaphore`를 이용하여, max Worker, max Wait count, max Wait-Time을 비교하였습니다.

나머지 변인들로 인한 노이즈를 제거하기 위해, 다른 구간들의 HikariCP 이용을 제한하여 테스트를 수행하였습니다.

|max|max-wait|max-wait-time|관측 결과|결과|
|---|--------|-------------|--------|---|
|8|100|1000|최대 요청 처리 쓰레드는 5개까지 증가 됨. HikariCP 커넥션 사용량과 동일한 양상을 띔|최대 5까지 증가로 보수적 8개 가능|
|5|100|1000|타이트한 요청 처리 쓰레드로 5개 max까지 쓰레드 사용 빈번함. 순간적으로 0.2%의 429 에러 발생, p99가 0.1초인것을 보아 10개 이상의 대기가 문제였음.|대기로 인한 429 에러 발생, worker는 8개로 롤백, `waitable count 100`, `worker 8`, `p99 0.1초` 기준 이론상 최소 timeout은 약 1.4초지만, p99의 보수값 0.13 ~ 0.14초를 적용하면 운영 timeout은 1.8 ~ 2.0초가 적절함|
|8|100|1800|한 번의 8번 Peak 평시 5, p99는 그대로 0.1초. 에러율 0%|즉, 순간적인 처리 지연으로 대기열이 발생했지만, wait timeout 1.8초 내에서 worker 8개가 이를 흡수하여 429 없이 정상 처리된 것으로 보임|

# 가상 쓰레드 제출 구간 - 메모리

이 구간은 1~1.5초의 외부 API가 있었기에, 가상 쓰레드 Time-Wait 시 메모리 부하를 관측해야 했습니다.

또한, 가상 쓰레드 자체는 싼 리소스지만, 무제한으로 늘리기엔 객체의 비용이 우려되었습니다.

> 관측 지표: 메모리 사용량

100개의 virtual thread 제한에서 300개의 virtual thread 제한으로 올리자, 요청 처리 중 Queue의 포화로 인한 429 에러가 많이 발생하였습니다.

<img width="1497" height="363" alt="{F3265E47-88B6-41C6-AB32-BA2A7D258949}" src="https://github.com/user-attachments/assets/b29c9916-4998-4572-b85b-3e5c4b1c9a57" />

<img width="922" height="719" alt="{8A6B5F5C-7CF6-4860-AB77-0F4A8ED10628}" src="https://github.com/user-attachments/assets/92842351-9a0d-411a-89f7-b9ce948c43d3" />

이상 현상으로는 UserMode CPU 사용량 증가로 인해 IDLE CPU가 4% 가량으로 떨어진 것이었습니다.

이 원인을 확인하기 위해 Async-Profiler CPU를 확인해보았습니다.

구간 | 196 | 300 | 변화
-- | -- | -- | --
Cont thaw return barrier | 41.9% | 36.1% | -5.8%p
ForkJoinWorkerThread.run | 19.1% | 31.2% | +12.1%p
java/lang/Thread.run | 17.2% | 19.8% | +2.6%p
clone | 11.5% | 2.5% | -9.0%p
InnocuousThread.run | 6.2% | 7.1% | +0.9%p
HttpClientImpl$SelectorManager.run | 2.8% | 3.1% | +0.3%p
nmethod_entry_barrier | 0.6% | 0.0% | -0.6%p

# 결과 반영 구간 - HikariCP와 결과 대기

이 구간은, 1개의 트랜잭션을 통해 외부 API의 결과들을 저장하는 구간이었습니다.

즉, 이 또한 HikariCP를 관측할 수 있었습니다. 또한, API 응답으로 많은 대기가 몰릴 때, 대기 상태 또한 관측할 수 있었습니다.

> 관측 지표: HikariCP 사용량과 그에 따른 결과 응답 대기

초기 총 8개의 Connection 제한을 통해, 결과 반영을 하고자 하였습니다.

하지만, Pending 상태의 쓰레드가 생겨나며, 다량의 `Queue is Capacity`라는 메시지와 함꼐, 429 에러를 발생시켰습니다.

즉, 8개의 커넥션 사용량에 대한 부하가 증가하며, 초기 설정했던, 톰캣의 동시성 min 8, max 30, max-queue 100, timeout 1.8초의 설정 값이 무너지기 시작했습니다.

<img width="259" height="183" alt="{4565841A-D36E-4FA7-8CBB-5A9D8A030C3E}" src="https://github.com/user-attachments/assets/a3e6076b-211b-45ca-909c-004cd976a819" />

병목의 원인은 HikariCP Write Latency 였습니다. 초당 600개 가량의 쓰기가 발생하며, commit의 시간이 길어졌습니다.

이를 해결하기 위해서는 아래 3가지 방법이 필요했습니다.

1. 결과 저장 transaction batch 처리로 write 트랜잭션 줄이기
- 외부 API 결과 batch 실패 시 대량의 batch 결과 저장 재시도 필요. 한 번의 트랜잭션 필요
- 각기 다른 latency를 queue로 다시 모아 batch 처리 어려움
2. fsync group commit 직후 binlog fsync 및 redo log 비동기 배치 처리
- 결제 도메인 장애 시 DB 복구 어려움
3. 상태 update 트랜잭션 줄이기
- 상태 outbox 저장 시 바로 `published`로 저장

그렇게 과감하게 Polling 전략을 버리고, 아웃박스 저장 직후 바로 외부 API로 요청을 보내는 방식을 선택하였습니다.


