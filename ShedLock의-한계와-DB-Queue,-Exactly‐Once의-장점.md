# 문제 발생

### -> 해당 문제는 가정을 기반으로 작성했습니다.

ShedLock에 대해 살펴보던 도중 `lockAtMostFor`이라는 변수를 작성해야 했습니다.

```
    @SchedulerLock(
            name = "productQuantityEvent.consumeReady",
            lockAtMostFor = "10s",
            lockAtLeastFor = "200ms"
    )
```

해당 변수는 Timeout으로 특정 인스턴스 스케쥴러가 특정 이유로 락을 해제하지 못하는 경우, 락 선점이 불가능한 문제를 해결하기 위한 시간이었습니다.

### 1. 락을 정상적으로 해제하지 못하고 락을 잃어버리는 경우 - ShedLock Timeout으로 해결

<img width="856" height="169" alt="{7A537AED-82E2-40E6-96F3-827FA84BCF1F}" src="https://github.com/user-attachments/assets/316227a8-4842-4318-a1e9-0846512e8054" />

위와 같이 락을 획득한 서버가 장애나 강제 종료로 인해 락을 정상 해제하지 못하면, 다른 서버는 해당 락이 만료되기 전까지 스케줄 작업을 수행할 수 없습니다.

즉, `lockAtMostFor`는 이러한 상황에서 락이 무한히 점유되는 것을 방지하기 위한 최대 락 유지 시간입니다.

### 2. 락을 정상적으로 해제하지 못하고 대기에 빠지는 경우 - ShedLock Timeout의 한계

<img width="1491" height="284" alt="{034DFA86-5647-468C-8359-71A2DAF759D2}" src="https://github.com/user-attachments/assets/4d50adec-8c4e-4868-be21-c886bae2ec59" />

다른 경우로, GC pause나 외부 API 지연처럼 일시적인 대기 상황에서 락이 먼저 만료될 수 있는 상황이 있습니다.

이후 다른 인스턴스가 락을 획득해 동일 스케줄 작업을 수행하고, 기존 인스턴스도 대기에서 회복되어 작업을 이어가면 동일 로직이 중복 실행될 수 있습니다.  

따라서 `lockAtMostFor`는 일반적인 처리 시간보다 충분히 길게 설정하되, 장애 시 복구가 지나치게 늦어지지 않는 범위에서 결정해야 합니다.

즉, ShedLock 사용 시 중복 수행은 완화는 가능하나, 완벽한 해결은 한계가 있습니다.

# Exactly-Once vs At-Least-Once + 멱등

### Exactly-Once

현재는 아래와 같이 Exactly-Once로 구현돼있습니다.

```
tx1 트랜잭션 시작
1. ProductQuantityEvent 조회
2. 상품 조회
3. 재고 차감
4. PENDING 상태 Payment 생성
5. PaymentQuantityEvent CONSUME 상태로 업데이트
tx1 트랜잭션 끝
```

이 구조에서는 이벤트 소비 상태 변경과 비즈니스 변경이 하나의 트랜잭션 안에서 함께 처리됩니다.

즉, 트랜잭션이 성공하면 재고 차감, 결제 대기 데이터 생성, 이벤트 소비 상태 변경이 모두 반영됩니다.

반대로 중간에 예외가 발생해 트랜잭션이 롤백되면 재고 차감과 결제 대기 데이터 생성도 함께 취소되고, 이벤트는 다시 처리 가능한 상태로 남게 됩니다.

```
tx1 commit 성공
-> 재고 차감 반영
-> PENDING Payment 생성
-> ProductQuantityEvent CONSUMED 처리
-> 이후 동일 이벤트는 다시 조회되지 않음

tx1 rollback
-> 재고 차감 취소
-> PENDING Payment 생성 취소
-> ProductQuantityEvent는 READY/RETRY 상태 유지
-> 이후 재시도 가능
```


또한 이벤트 조회 시 FOR UPDATE SKIP LOCKED를 사용하고 있기 때문에, 여러 인스턴스에서 스케줄러가 동시에 실행되더라도 동일 이벤트를 동시에 처리하지 못합니다.

```
인스턴스 A: event_id = 1 조회 후 row lock 획득
인스턴스 B: event_id = 1은 locked 상태이므로 skip
인스턴스 B: 다른 처리 가능한 이벤트 조회
```

따라서 ShedLock의 lockAtMostFor가 만료되어 스케줄러가 중복 실행되는 상황이 발생하더라도, 실제 이벤트 처리 단계에서는 DB row lock과 트랜잭션 경계에 의해 동일 이벤트가 중복 처리되는 것을 방지할 수 있습니다.

즉, ShedLock은 스케줄러 중복 실행을 줄이기 위한 1차 방어선이고, 실제 중복 처리 방지는 이벤트 처리 트랜잭션에서 보장됩니다.

1. ShedLock
-> 스케줄러 중복 실행 완화

2. FOR UPDATE SKIP LOCKED
-> 동일 이벤트 row 중복 선점 방지

3. DB Transaction
-> 이벤트 소비 상태와 비즈니스 변경을 원자적으로 반영
이 방식은 메시지 소비 상태와 비즈니스 로직을 하나의 트랜잭션으로 묶을 수 있을 때 사용할 수 있는 Exactly-Once 방식입니다.