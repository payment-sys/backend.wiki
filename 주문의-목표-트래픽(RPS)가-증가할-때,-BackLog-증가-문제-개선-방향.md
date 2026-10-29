# 문제 발생

부하가 더 증가한 600RPS의 상황에서 테스트를 수행하였습니다.

<img width="1882" height="84" alt="image" src="https://github.com/user-attachments/assets/b19f1016-40b5-4381-8694-e50f173b9752" />

주문 -> 2초 -> 결제의 테스트에서 결제 미 생성 문제가 발생하였습니다.

# 문제 분석

<img width="578" height="539" alt="image" src="https://github.com/user-attachments/assets/4f11b9d5-0e53-4b81-a63f-421adebe4c6b" />

모니터링을 통해, 미 처리 이벤트의 갯수를 살펴본 결과 최대 1200개까지 쌓이며, 이벤트 소비가 지연되었습니다.

즉, 1개의 서버에서 돌리는 폴링으로는 300RPS의 재고 차감 이벤트가 지속적으로 늘어나고 있었던 것입니다.

이러한 문제를 해결하기 위해서는 이벤트 처리량을 증가 시켜야 했습니다.

| 방안 | 설명 | 장점 | 한계 | 판단 |
|---|---|---|---|---|
| 1. Polling 주기 및 batch size 조절 | 현재 단일 스케줄러의 실행 주기를 줄이고, 한 번에 가져오는 이벤트 수를 늘린다. | 구현이 가장 쉽고, 단기적으로 처리량을 늘릴 수 있다. | 하나의 스케줄러 처리량에 의존한다. 트래픽이 더 증가하면 다시 병목이 생긴다. | 단기 완화책, 확장에 불리 |
| 2. 다중 Worker 구조로 전환 | 여러 서버 또는 여러 스레드가 `READY` 이벤트를 동시에 가져가 처리한다. `FOR UPDATE SKIP LOCKED`로 중복 처리를 방지한다. | 수평 확장이 가능하다. 서버 수나 worker 수를 늘려 이벤트 처리량을 증가시킬 수 있다. | 재고 차감 시 특정 상품 락에 대한 대비책 필요 | 현실적인 개선안, 확장에 유리 |

위와 같은 해결책들이 있었기 때문에, 확장에 유리한 다중 Worker 구조로 변환하고자 하였습니다.

# 문제 해결

### 1. 단일 상품 재고 차감 락 경합 주문 단위 재고 차감 상태 테이블을 통해 해결

재고 차감 이벤트를 소비할 때는 재고를 조회한 뒤 차감 `UPDATE`를 수행합니다.

여러 서버가 동일한 상품의 재고를 동시에 처리할 경우 동일 Row에 대한 Lock 경합이 발생할 수 있었습니다.

이를 줄이기 위해 상품을 기준으로 이벤트를 분산하여 특정 상품의 이벤트를 하나의 Consumer가 순차적으로 처리하는 방식을 고려했습니다.

하지만 하나의 주문에는 여러 상품이 포함될 수 있습니다.

상품별로 이벤트를 분리하면 하나의 주문에 포함된 상품들이 서로 다른 Consumer에서 독립적으로 처리되기 때문에, 특정 Consumer가 해당 주문 전체의 재고 차감 성공 여부를 판단할 수 없습니다.

따라서 상품별 재고 차감 결과를 개별적으로 처리하면서도, 하나의 주문에 포함된 모든 상품의 처리 결과를 집계하고 주문 단위의 최종 성공 여부를 판단할 수 있는 상태 관리 스키마가 필요했습니다.

### 2. 상품 책임 범위 

상품만큼 서버를 늘릴 수는 없습니다. 때문에, 상품:서버 N:1의 크기로 재고 차감 처리를 맡아야 합니다.

서버는 DB의 버킷 상태 테이블을 조회하여 동적으로 맡을 버킷을 선점합니다.

Skip Locked와 헬스 체크(마지막 체크 시간)를 통하여 동작 중인 서버를 식별하고 선점할 수 있습니다.

### 3. 실패 보상 로직

각 상품 중 하나라도 재고가 모자랄 시 주문 단위 롤백이 불가능합니다.

때문에, 보상을 통해 해당 주문 실패 처리를 해주어야 합니다.

이는 주문 실패 처리 메시지를 처리함으로 해결할 수 있습니다.

# DB Queue 방식의 한계

```
1. productId -> bucket 계산
2. bucket ownership/선점
3. 서버 장애 시 bucket 재할당
4. 차감 이벤트 Queue
5. 보상 이벤트 Queue
6. 주문 단위 처리 상태 집계
7. 중복 처리 멱등성
8. timeout
9. 보상 재시도
10. backlog 관리
```

DB Queue를 이용했을 때는 위의 모든 로직들을 직접 구현해야 했습니다.

즉, 코드가 비대 해지고, 복잡해질 수 있었습니다.

이러한 문제점을 해결하기 위해 MQ를 도입하고자 하였습니다.

# MQ 도입

### 1. 파티션 범위 상품 처리로 특정 재고 lock 경합 제거

<img width="1360" height="407" alt="image" src="https://github.com/user-attachments/assets/d1d90b90-6a97-473a-9f6f-084ec686e949" />

### 2. 재고 차감 완료 이벤트를 주문 단위로 변경함으로 주문 도메인 DB 쓰기 부하 줄이기

<img width="808" height="157" alt="image" src="https://github.com/user-attachments/assets/7d886411-7951-46a3-9a73-c17531720d08" />

위와 같은 방식은 100개의 재고가 차감 성공 시 주문 도메인으로 100개의 재고 차감 성공 이벤트를 보내줘야했습니다.

이렇게 되면, DB 부하가 증가할 수 있었습니다.

때문에, 상품 도메인에 이벤트 

<img width="726" height="818" alt="image" src="https://github.com/user-attachments/assets/4de4cc50-d99d-4ffe-992e-b3bbddea8631" />

# 결과

Order-Payment Server 1개 + Product Server 1개

<img width="335" height="240" alt="image" src="https://github.com/user-attachments/assets/33765394-76aa-4dbe-9b6c-340e4b04202b" />

Order-Payment Server CPU 사용률이 97.8%까지 오르며, 이로 인한 HikariCP 병목 및 에러 발생

<img width="786" height="64" alt="image" src="https://github.com/user-attachments/assets/8d8b2636-5590-466d-b18b-494ced070516" />

Order-Payment Server 2개 + Product Server 1개


