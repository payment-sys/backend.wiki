# 문제 발생

현재 테스트는 아래와 같은 시나리오로 진행됩니다.

```
1. 여러 상품 분산된 부하
- 600개의 상품 200RPS의 트래픽
2. 2개의 상품 집중된 부하
- 2개의 상품 200RPS의 트래픽
3. 100개의 상품과 1개의 상품 각각 100RPS 씩의 부하
```

또한, 이때, 상품의 재고 차감을 위해 `SELECT FOR UPDATE`로 비관 쓰기락을 잡고 재고 차감을 진행합니다.

2번째 집중된 상품 부하의 상황에서 Latency가 2초 이상의 폭증했고, Timeout 또한 동시에 폭증하였습니다.

# 이상 현상 발견

<img width="689" height="244" alt="{6DC7AB2D-9076-47E6-8AAD-2F82AB89FE11}" src="https://github.com/user-attachments/assets/7dc0a312-4801-4b6b-b964-4d51e9fe3575" />

서버의 HikariCP 자원 고갈로 인한 PENDING 상태의 쓰레드가 대량으로 발생했습니다.

해당 상황에서 DB를 살펴보자, 아래와 같은 대량의 슬로우 쿼리가 발생하였습니다.

```
| 2026-08-03 06:20:02.595341 | 00:00:00.616147 | 00:00:00.615848 |         1 |             1 | payment | select p1_0.product_id,p1_0.name,p1_0.price,p1_0.stock_quantity from product p1_0 where p1_0.product_id in (601) order by p1_0.product_id for update of p1_0 |
| 2026-08-03 06:20:02.559189 | 00:00:00.637894 | 00:00:00.637576 |         1 |             1 | payment | select p1_0.product_id,p1_0.name,p1_0.price,p1_0.stock_quantity from product p1_0 where p1_0.product_id in (601) order by p1_0.product_id for update of p1_0 |
```

