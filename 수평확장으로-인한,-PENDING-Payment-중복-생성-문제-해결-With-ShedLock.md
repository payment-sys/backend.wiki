# 문제 발생

CPU 부족으로 인한, 수평 확장을 통해, MAX Latency를 안정화하려 하였습니다.

ALB, 2개의 인스턴스로 라운드 로빈 방식의 부하 분산을 하였습니다.

하지만, 테스트 도중 PENDING Payment 생성 시 에러가 대량 발생하였습니다.

<img width="583" height="39" alt="{B3DFA76B-56F1-4D6A-808C-1241F99035A6}" src="https://github.com/user-attachments/assets/0718322b-e825-41e6-9d70-9469a98835f8" />

# 문제 분석

<img width="871" height="350" alt="{BD60616B-8F24-4D1B-AAA8-D1A72D783296}" src="https://github.com/user-attachments/assets/0179a9f3-d9fd-4cd4-bc1d-3144826afc10" />

서버1,2에서는 하나의 DB Queue Table에 접근합니다.

그 후, 해당 Table에서 `READY` 상태의 PaymentQuantityEvent를 Select 해옵니다.

때문에, 단일 소비 지점만 있었던 전과는 다르게 동시에 공유 자원에 접근할 수 있는 임계 구역이 생기게 되었습니다.

# 문제 해결

문제를 해결하기 위해서는 DB Queue Consumer가 동시에 접근 시 직렬화를 통해, 중복된 이벤트를 소비할 수 없도록 해야 했습니다.

즉, `READY` 상태의 PaymentQuantityEvent를 Select할 시 락을 통해 중복되지 않는 이벤트를 소비시키고자 하였습니다.

```
SELECT /*+ JOIN_INDEX(e idx_pqe_status_id) ORDER_INDEX(e idx_pqe_status_id) */ e.*
        FROM product_quantity_event e
        WHERE status = :status
        ORDER BY product_quantity_event_id ASC
        LIMIT :limit
        FOR UPDATE SKIP LOCKED
```

위와 같이 이벤트를 Select해올 때, 락을 걸었습니다.

# 문제 발생

락을 걸자, 중복 생성 에러는 발생하지 않았습니다.

하지만, Order 생성 이후 결제 승인 API를 수행할 때, `PAYMENT NOT FOUND` 문제가 발생하였습니다.

<img width="443" height="73" alt="{773A18A4-9677-4D6F-893C-2D841E60384D}" src="https://github.com/user-attachments/assets/0a35c942-7c63-4dfe-ab97-f85565869527" />

# 문제 분석

<img width="900" height="694" alt="{7341CEED-EB66-4899-BB03-22DB7AE034F8}" src="https://github.com/user-attachments/assets/08dbcc10-023f-44c7-8ca7-cae538e3c796" />

위와 같이, 하나의 상품에 대한 재고 차감 시 직렬화가 발생하였고, 배치 처리의 시간으로 특정 이벤트 처리의 Latency가 늘어났습니다.

즉, 문제점은 `동일 product Update에 대한 락으로 인한 이벤트 처리 순서 보장 불가`였습니다.

### 1. 동일 product는 하나의 스케쥴러가 처리하기

스케쥴러에 대해, 특정 서버가 차감 Product의 ID를 파티션으로 처리하는 방식입니다.

이 경우는 동일 Product Update에 대해 락 경합을 제거해줄 수 있지만, 여러 상품 집합에 대해 한 번에 결제가 가능, 즉, 여러 상품을 원자적으로 차감해야 했기에 불가능했습니다.

### 2. ShedLock을 통한 Event Batch 처리 직렬화

DB에 ShedLock 테이블을 준비한 후 Event Batch 처리를 동시에 한 서버만 수행할 수 있도록 하는 방법입니다.

<img width="858" height="425" alt="{8BAB213C-A373-44EC-97FF-A175FA1330BB}" src="https://github.com/user-attachments/assets/48e7640a-52d0-4a4d-9229-25cc95cae71f" />

단일 서버 수행 시, 200RPS 시 생성되는 이벤트를 충분히 처리할 수 있었기 때문에, 해당 방식을 선택하였습니다.

# 문제 해결

<img width="180" height="140" alt="{5385F54C-A344-4DAA-B8CB-3F0BE56434BB}" src="https://github.com/user-attachments/assets/fcd0d64c-90ae-4067-85b0-3592648a026a" />

<img width="452" height="276" alt="{F97BC26B-BC4B-422E-8678-40D8981A7D7C}" src="https://github.com/user-attachments/assets/1bf9fd9a-d6e7-4415-bb17-df5003849abd" />

| 구분 | 지표 | 값 |
|---|---:|---:|
| 주문 생성 API | 평균 응답시간 | 27.7 ms |
| | p95 | 39.4 ms |
|  | p99 | 63.8 ms |
| 결제 승인 API | 평균 응답시간 | 1041.3 ms |
|| p95 | 1056.4 ms |
| | p99 | 1089.3 ms |
|| 최대 응답시간 | 1585.9 ms |

| 서버 | Endpoint | Error Rate |
|---|---|---:|
| payment-spring-1 | POST /orders | 0% |
| payment-spring-1 | POST /payments/approvals | 0% |
| payment-spring-2 | POST /orders | 0% |
| payment-spring-2 | POST /payments/approvals | 0% |
| payment-spring-3 | POST /orders | 0% |
| payment-spring-3 | POST /payments/approvals | 0% |

위와 같이 Error율 40% -> 0%로 개선하였습니다.