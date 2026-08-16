# 문제 발생

주문 생성 hot row 락 경합으로 인해 에러율이 폭증하였습니다.

이를 쓰기 캐시 도입을 통해 해결하려 했습니다.

하지만, 여전히 HikariCP 커넥션을 얻기 위한 PENDING 쓰레드가 많이 발생하였습니다.

<img width="900" height="280" alt="{046B1340-8791-4A17-B011-1B58C17507CD}" src="https://github.com/user-attachments/assets/33059e60-39d1-4d80-9c42-56eefe389bb8" />

Async-Profiler의 Wall-Profile을 통해 살펴본 결과, OrderService.create()가 가장 큰 시간을 소모하였고, 그 중 캐시 재고 차감 원자성을 보장하기 위한, 로컬 락이 가장 많은 시간을 소모함을 확인하였습니다.

# 문제 상황 분석

<img width="765" height="500" alt="image" src="https://github.com/user-attachments/assets/d1ac94ff-a645-425c-9bc9-5bed4a21ec59" />

현재 하나의 트랜잭션에 상품 재고 차감, 주문 생성, 결제 생성의 작업을 수행합니다.

재고 차감에서는 캐시에 재고가 있는 지 확인, 재고 DB에서 로드, DB에서 재고 차감, 캐시에서 재고 차감, WAL의 기록을 수행합니다.

즉, 재고의 차감으로 특정 상품에 X락이 걸리고, 다른 주문 요청 또한 해당 주문 프로세스의 처리를 기다려야 합니다.

때문에, 재고의 차감을 다른 트랜잭션으로 X락을 빠르게 반환하는 것을 고려해 보았습니다.

### 비교1 - 하나의 트랜잭션으로 묶는 경우

<img width="775" height="507" alt="image" src="https://github.com/user-attachments/assets/93e8a6fc-4ebe-4ac4-8144-f513db2dac4d" />

### 비교2 - 재고 차감과 주문 생성 + 결제 생성을 다른 트랜잭션으로 분리하는 경우

<img width="775" height="507" alt="image" src="https://github.com/user-attachments/assets/d3166db4-4612-4bd0-9bb3-c02751cf7ab4" />

### 선택과 이유

결론적으로 트랜잭션의 분리를 선택하였습니다.

1. Hot Record에 대한 경합의 핵심은 락 시간 감소입니다.

2. 여러 상품에 대해 락이 걸릴 때, 교집합인 다른 요청들도 대기가 생길 수 있습니다.

3. createOrder()와 createPendingPayment()의 실패의 조건이 비즈니스적으로 깐깐하지 않기 떄문에, 보상으로 인한 비용이 많이 발생하지 않을 것입니다.

# 적용과 문제 비교

reserve() 메서드 수행 시 `@Transactional(propagation = Propagation.REQUIRES_NEW)`를 적용함으로 트랜잭션을 분리했습니다.

Async-Profiler를 통해 CPU WALL을 비교해본 결과는 다음과 같습니다.

| 항목 | 이전 `payment-wall` | 이후 `wall-profile-cpu2` | 변화 |
| --- | ---: | ---: | ---: |
| app 전체 | 5.926% | 5.154% | -0.772%p |
| product package | 2.883% | 2.465% | -0.418%p |
| product/cache | 2.882% | 1.592% | -1.290%p |
| LockManager 전체 | 2.882% | 1.264% | -1.619%p |
| LockManager.lock | 2.504% | 1.260% | -1.244%p |
| transaction | 5.617% | 4.981% | -0.636%p |
| afterCommit/sync | 0.121% | 0.147% | +0.026%p |
| DB/JDBC/Hibernate | 3.386% | 4.128% | +0.741%p |
| HTTP/OkHttp/Toss | 9.928% | 9.428% | -0.500%p |

| 항목 | 캐시 적용 후 | 트랜잭션 분리 후 |
| --- | --- | --- |
| PENDING 관측 | 대부분 0, 단발성 spike | 대부분 0, 단발성 spike | 
| 최대 PENDING | 약 140 | 약 40 | 
| 지속성 | 순간적 | 순간적 | 
| 에러율 | 0.1 ~ 0.5% | 약 0.06 ~ 0.15% | 
| avg latency | 1.1 ~ 1.5s | 약 1.18s | 
| p95 latency | 1.8 ~ 2.5s | 약 1.6s | 
| p99 latency | 3 ~ 5s | 약 2.4 ~ 2.5s | 
| 판단 | 일시 병목 | 락 대기 감소, 커넥션 풀 대기 완화. 병목은 트랜잭션/DB 비용으로 일부 이동 |