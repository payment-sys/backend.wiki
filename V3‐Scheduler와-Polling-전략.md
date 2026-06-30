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

GC 수거 되지 않은 Heap Dump를 통하여 메모리 사용량을 확인할 수 있었습니다.

테스트는 부하가 없을 때를 기준으로 두고, 가상 쓰레드 제한이 전부 찼을 경우를 관측해야 했습니다.

| 객체명 | 증가 MiB | 역할 설명 |
|---|---:|---|
| `java.lang.VirtualThread` | `0.026 MiB` | 외부 API 호출 작업을 수행 중인 가상 스레드 객체입니다. `+200`이므로 outbox 작업 200개가 JVM 안에 올라온 직접 증거입니다. |
| `jdk.internal.net.http.common.MinimalFuture` | `0.080 MiB` | JDK `HttpClient` 내부 비동기 처리 상태를 표현하는 Future 계열 객체입니다. 요청/응답 완료, relay, timeout 처리 흐름에서 증가합니다. |
| `java.util.concurrent.CompletableFuture...` | `0.025 MiB` | JDK `HttpClient`의 비동기 파이프라인에서 후속 작업 연결, 완료 콜백, 예외 전파 등에 쓰이는 객체입니다. |
| `java.util.concurrent.CompletableFuture...` | `0.021 MiB` | 위와 같은 CompletableFuture 파생 객체입니다. HTTP 요청 처리 단계가 여러 Future 체인으로 구성되면서 증가합니다. |
| `java.nio.ByteBuffer[]` | `0.110 MiB` | HTTP 송수신 버퍼를 담는 배열입니다. 실제 direct/native buffer 본체는 heap dump에 전부 잡히지 않을 수 있고, 여기서는 heap wrapper/배열 증가분입니다. |
| `java.lang.String` | `0.021 MiB` | URI, header, 로그 메시지, 에러 메시지, JSON 처리 과정 등에서 생성된 문자열입니다. |
| `java.lang.String[]` | `0.047 MiB` | 문자열 배열입니다. HTTP header, reflection/Jackson/Spring 내부 메타데이터, 파라미터 처리 등에서 증가할 수 있습니다. |
| `java.lang.CharSequence[]` | `0.043 MiB` | 문자열류 데이터를 담는 배열입니다. JDK HTTP client, header 처리, 문자열 조합 과정에서 쓰일 가능성이 있습니다. |
| `java.lang.Object[]` | `0.101 MiB` | 범용 객체 배열입니다. 컬렉션 내부 저장소, Future 체인, HTTP client 내부 자료구조, framework metadata 등 다양한 곳에서 증가합니다. |
||총 0.475MiB||

사실상, `0.474MiB` 가량 밖에 증가하지 않았기 때문에, virtual thread 몇 개를 생성하든 heap에 무리가 갈 상황은 아니었습니다.

<img width="634" height="24" alt="{58E478E5-1E79-4642-8D5E-6C5DA80EF1F1}" src="https://github.com/user-attachments/assets/37e3f039-8ab1-40e6-be89-2205f99ea444" />

<img width="633" height="33" alt="{A41A26E1-BEA3-4471-A9BB-7F00CB7FC8EF}" src="https://github.com/user-attachments/assets/f4e92b20-827c-4689-8697-7e53075d7cff" />



# 결과 반영 구간 - HikariCP와 결과 대기

이 구간은, 1개의 트랜잭션을 통해 외부 API의 결과들을 저장하는 구간이었습니다.

즉, 이 또한 HikariCP를 관측할 수 있었습니다. 또한, API 응답으로 많은 대기가 몰릴 때, 대기 상태 또한 관측할 수 있었습니다.

> 관측 지표: HikariCP 사용량과 그에 따른 결과 응답 대기

# 폴링

폴링 또한 HikariCP를 이용했습니다.

1개의 조회와 1개의 mark 업데이트가 있었습니다.

하지만, 가상 쓰레드 제출 Limiter를 통해 가상 쓰레드 제출 구간의 능력에 맞게 유동적으로 조절할 수 있었기 때문에,

이 구간은 가상 쓰레드 제출 구간에 의존하는 경향이 있었습니다.

때문에, 이 구간은 "가상 쓰레드 제출 시 최대한으로 이용할 수 있는가?"를 중점적으로 관측하였습니다.

