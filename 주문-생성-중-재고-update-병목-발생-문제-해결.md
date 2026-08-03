# 문제 발생

```
| 2026-08-03 06:20:02.595341 | 00:00:00.616147 | 00:00:00.615848 |         1 |             1 | payment | select p1_0.product_id,p1_0.name,p1_0.price,p1_0.stock_quantity from product p1_0 where p1_0.product_id in (601) order by p1_0.product_id for update of p1_0 |
| 2026-08-03 06:20:02.559189 | 00:00:00.637894 | 00:00:00.637576 |         1 |             1 | payment | select p1_0.product_id,p1_0.name,p1_0.price,p1_0.stock_quantity from product p1_0 where p1_0.product_id in (601) order by p1_0.product_id for update of p1_0 |
```

주문->결제 150RPS의 테스트를 진행 중 위와 같은 쿼리에서 Lock Time이 0.6초 이상으로 치솟는 문제가 발생했습니다.

