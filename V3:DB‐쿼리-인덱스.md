# 문제 발생

비동기 전환 후 160 RPS 테스트

에러울 상승

<img width="505" height="271" alt="{81AFCA2C-EAE8-41C0-AA77-9CF46F247CB2}" src="https://github.com/user-attachments/assets/0a8d0fd5-0163-4005-88be-45372bc1cb2a" />

대충 PENDING 상태 커넥션 증가

슬로우 쿼리 확인 시 느린 쿼리

<img width="518" height="249" alt="image" src="https://github.com/user-attachments/assets/5ccf8647-f025-49c6-926b-de05a53db2d6" />

batchSize 만큼의 id를 가져오는 쿼리가 느림

SkipLocked라 락 경합 없음

<img width="688" height="44" alt="image" src="https://github.com/user-attachments/assets/6e652a58-9264-442a-9706-152aabc154e3" />

17000 row 중 6.67% 뺴고 다버림
=> 비효율적 스캔을 필요한 범위만 스캔할 수 있도록

```
200 RPS 기준

200 transaction/sec : validateApproval()
2 transaction/sec   : 500ms polling loadApproves()
200 DB calls/sec    : preApprove()
200 transaction/sec : postApprove()
```

200 * 점유 시간 + 2 * 점유시간 + 200*점유시간 + 200*점유시간 <= 15 * 1초

점유시간 * (200) <= 15

약 점유시간 평균 <= 15/200

즉, 점유시간 평균 <= 75ms

요청 한건당 평균 점유시간은 75ms를 넘으면 안됩니다잉

한 트랜잭션 당 쿼리 총 3개 가량

25ms를 넘으면 슬로우 쿼리 취급

1. insert의 lock_time
<img width="1846" height="36" alt="{5F995A2E-3094-49AF-94C6-693A19F3CC0A}" src="https://github.com/user-attachments/assets/8ce3e10d-6189-4bb8-ae15-e7ae329ebd21" />

2. 