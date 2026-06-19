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




| 2026-06-18 17:03:59.032164 | 00:00:00.077301 | 00:00:00.000001 |         0 |           100 | UPDATE payment_outbox
SET status = 'PROCESSING', attempt_count = attempt_count + 1
WHERE payment_outbox_id IN (5505,5506,5507,5508,5509,5510,5511,5512,5513,5514,5515,5516,5517,5519,5518,5520,5521,5522,5523,5524,5525,5526,5527,5528,5529,5530,5531,5532,5533,5534,5535,5536,5537,5538,5539,5540,5541,5542,5543,5544,5545,5546,5547,5548,5549,5550,5551,5552,5553,5554,5555,5556,5557,5558,5559,5560,5561,5562,5563,5564,5565,5566,5567,5568,5569,5570,5571,5572,5573,5574,5575,5576,5577,5578,5579,5580,5581,5582,5583,5584,5585,5586,5587,5588,5589,5590,5591,5592,5593,5594,5595,5596,5597,5598,5599,5600,5601,5602,5603,5604)
AND status = 'READY' |
| 2026-06-18 17:03:46.913740 | 00:00:00.031600 | 00:00:00.000001 |         0 |             1 | update payment_outbox set amount=1896,attempt_count=1,created_at='2026-06-18 17:03:44.871951',last_error_code=null,last_error_message=null,next_attempt_time='2026-06-18 17:03:44.871951',order_id='8717c0bf-d46b-4000-b329-2459298d6c2a',payment_key='test_payment_key_03896',status='PUBLISHED' where payment_outbox_id=3896                                                                                                                                                                                                                                                                                                                           |
| 2026-06-18 17:03:46.913736 | 00:00:00.030172 | 00:00:00.000001 |         0 |             1 | update payment_outbox set amount=1898,attempt_count=1,created_at='2026-06-18 17:03:44.882985',last_error_code=null,last_error_message=null,next_attempt_time='2026-06-18 17:03:44.882985',order_id='c61da404-0394-4da9-90d1-b1deff5ab560',payment_key='test_payment_key_03898',status='PUBLISHED' where payment_outbox_id=3898                                                                                                                                                                                                                                                                                                                           |
| 2026-06-18 17:03:46.913731 | 00:00:00.030607 | 00:00:00.000001 |         0 |             1 | update payment_outbox set amount=1893,attempt_count=1,created_at='2026-06-18 17:03:44.836469',last_error_code=null,last_error_message=null,next_attempt_time='2026-06-18 17:03:44.836469',order_id='556abaff-1489-4e98-a74f-8ff368f9ff21',payment_key='test_payment_key_03893',status='PUBLISHED' where payment_outbox_id=3890                                                                                                                                                                                                                                                                                                                           |
| 2026-06-18 17:03:46.913716 | 00:00:00.030843 | 00:00:00.000001 |         0 |             1 | update payment_outbox set amount=1880,attempt_count=1,created_at='2026-06-18 17:03:44.754593',last_error_code=null,last_error_message=null,next_attempt_time='2026-06-18 17:03:44.754593',order_id='49ac15ce-a803-4771-8394-e6076121a482',payment_key='test_payment_key_03879',status='PUBLISHED' where payment_outbox_id=3880                                                                                                                                                                                                                                                                                                                           |
| 2026-06-18 17:03:46.913714 | 00:00:00.031115 | 00:00:00.000000 |         0 |             1 | update payment_outbox set amount=1882,attempt_count=1,created_at='2026-06-18 17:03:44.77304',last_error_code=null,last_error_message=null,next_attempt_time='2026-06-18 17:03:44.77304',order_id='68bf9ef2-460c-4ff8-8783-2d1cb07950bd',payment_key='test_payment_key_03882',status='PUBLISHED' where payment_outbox_id=3882                                                                                                                                                                                                                                                                                                                             |
| 2026-06-18 17:03:46.913704 | 00:00:00.031322 | 00:00:00.000000 |         0 |             1 | update payment_outbox set amount=1860,attempt_count=1,created_at='2026-06-18 17:03:44.621044',last_error_code=null,last_error_message=null,next_attempt_time='2026-06-18 17:03:44.621044',order_id='c2f96e40-0d7a-436c-a2ea-795bf7df3b05',payment_key='test_payment_key_03860',status='PUBLISHED' where payment_outbox_id=3860                                                                                                                                                                                                                                                                                                                           |
| 2026-06-18 17:03:46.913682 | 00:00:00.033585 | 00:00:00.000001 |         0 |             0 | insert into payment_outbox (amount,attempt_count,created_at,last_error_code,last_error_message,next_attempt_time,order_id,payment_key,status) values (1182,0,'2026-06-18 17:03:46.879394',null,null,'2026-06-18 17:03:46.879394','654b9ca6-af39-4258-8363-2f39fc3cb58f','test_payment_key_04182','READY')                                                                                                                                                                                                                                                                                                                                                |
| 2026-06-18 17:03:46.913297 | 00:00:00.027079 | 00:00:00.000000 |         0 |             1 | update payment_outbox set amount=1903,attempt_count=1,created_at='2026-06-18 17:03:44.912419',last_error_code=null,last_error_message=null,next_attempt_time='2026-06-18 17:03:44.912419',order_id='0b69764f-af7e-4171-bc31-6c8787acfc20',payment_key='test_payment_key_03903',status='PUBLISHED' where payment_outbox_id=3902                                                                                                                                                                                                                                                                                                                           |
| 2026-06-18 17:03:46.913240 | 00:00:00.029624 | 00:00:00.000001 |         0 |             1 | update payment_outbox set amount=1895,attempt_count=1,created_at='2026-06-18 17:03:44.852983',last_error_code=null,last_error_message=null,next_attempt_time='2026-06-18 17:03:44.852983',order_id='7dcc3b28-5278-4f08-a745-a10cc5ebc39c',payment_key='test_payment_key_03895',status='PUBLISHED' where payment_outbox_id=3893                                                                                                                                                                                                                                                                                                                           |
| 2026-06-18 17:03:46.913231 | 00:00:00.035542 | 00:00:00.000001 |         0 |             0 | insert into payment_outbox (amount,attempt_count,created_at,last_error_code,last_error_message,next_attempt_time,order_id,payment_key,status) values (1183,0,'2026-06-18 17:03:46.876924',null,null,'2026-06-18 17:03:46.876924','de05019d-7714-4f13-bc4f-feab011f1c3a','test_payment_key_04183','READY')                                                                                                                                                                                                                                                                                                                                                |
| 2026-06-18 17:03:26.657749 | 00:00:00.035318 | 00:00:00.000000 |         0 |             0 | flush logs                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| 2026-06-18 17:03:23.980446 | 00:00:00.032221 | 00:00:00.000002 |         1 |             1 | SELECT NOW() - INTERVAL variable_value SECOND MySQL_Started FROM performance_schema.global_status WHERE variable_name='Uptime'                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| 2026-06-18 17:03:13.893302 | 00:00:00.029304 | 00:00:00.000001 |         1 |             1 | select po1_0.payment_outbox_id,po1_0.amount,po1_0.attempt_count,po1_0.created_at,po1_0.last_error_code,po1_0.last_error_message,po1_0.next_attempt_time,po1_0.order_id,po1_0.payment_key,po1_0.status from payment_outbox po1_0 where po1_0.payment_outbox_id=625 and po1_0.status='PROCESSING'                                                                                                                                                                                                                                                                                                                                                          |
| 2026-06-18 17:03:00.139982 | 00:00:00.034835 | 00:00:00.000002 |         0 |             1 | update payment set approved_amount=null,approved_at=null,failed_message=null,order_id='d6e1d800-9651-4087-b4a4-1131721993bc',payment_key='test_payment_key_00115',payment_method='CARD',payment_status='APPROVING',provider='TOSS',receipt_url=null,requested_amount=1115,requested_at='2026-06-12 04:34:32.035379',version=31 where payment_id=115 and version=30                                                                                                                                                                                                                                                                                       |
| 2026-06-18 17:03:00.117704 | 00:00:00.061521 | 00:00:00.000016 |         1 |             1 | select p1_0.payment_id,p1_0.approved_amount,p1_0.approved_at,p1_0.failed_message,p1_0.order_id,p1_0.payment_key,p1_0.payment_method,p1_0.payment_status,p1_0.provider,p1_0.receipt_url,p1_0.requested_amount,p1_0.requested_at,p1_0.version from payment p1_0 where p1_0.order_id='b318fb1e-cb3d-44e9-9f5c-1e86ef9398bd' and p1_0.payment_status='PENDING' and p1_0.requested_amount=1114 and p1_0.provider='TOSS' and p1_0.payment_method='TRANSFER'      


read-committed로 바꿨더니 확줄음

인덱스 둬도 DB 때문에 계속 터짐

한 번에 몰리는 현상 때문이라고 판단

DB에 나눠서 트래픽을 부여할 수 없을까?

0.5초당 batch를 100개씩 했을 때, 요청 한개당 사용할 수 있는 커넥션 획득 시간은 5ms
=> 말이 안됨

차라리
1초 10개씩 25ms 기준 25ms당 15개 1분에는 60000 /25 12000 / 5 2400

하나의 요청당 4개의 트랜잭션 200RPS + 100 300개 4개 1초당 1200트랜잭션 => 60 1200 1/20 5/100 0.05초가 최대 0.5 넘는거 1개

즉, 순간적인 몰림

