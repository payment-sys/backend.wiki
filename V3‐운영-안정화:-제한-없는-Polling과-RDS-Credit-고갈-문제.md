# 문제 발생

계속해서 테스트를 진행하며, 테스트 결과를 수집하던 도중 갑자기 응답 Latency가 폭증하는 상황이 발생하였습니다.

<img width="117" height="97" alt="{EEE0D3F1-3735-4D6C-BDE1-1134B53B70BE}" src="https://github.com/user-attachments/assets/5e00adbb-8e9c-4aea-908d-2d9b5bc075b3" />

그에 맞춰, 에러율도 폭증하였습니다.

변수를 바꾸지 않았음에도, 갑자기 서버가 느려졌습니다.

이에 RDS CloudWatch를 통해 모니터링 결과를 살펴본 결과 Standard 모드의 t3.micro의 크레딧을 모두 소모했음을 발견하였습니다.

<img width="279" height="231" alt="{4382B8C9-17F4-4514-BC12-7E47583DC3E4}" src="https://github.com/user-attachments/assets/b1668bd9-21b8-4680-be8c-7237649b7168" />

# 원인 식별

문제는 코드의 Polling 로직에서 발생하였습니다.

순간적인 burst로 인한 DB에 command가 쌓이는 것을 방지하고자, 대기 없이 계속해서 Polling 하는 방식으로 구현했습니다.

하지만, 이로 인해, DB에 쿼리를 쉬지않고 계속 날리게 되었습니다.

즉, 1ms로 1초당 날리는 쿼리는 총 1000개 였습니다.

당연히 이로 인해, RDS의 credit은 차지 않고, 계속 고갈 상태가 되었고 비슷한 상황에서 CPU는 10% 밖에 안되는 가용 능력으로 처리를 하게 되었고,

응답 Latency가 폭증하는 상황 또한 발생하였습니다.

<img width="549" height="224" alt="{1BA57E70-BC26-49CD-A998-760459619C6F}" src="https://github.com/user-attachments/assets/bcf951ab-2dad-4d0c-a7d3-5a34e2b4d22d" />

위의 지표에서와 같이 일시적으로 서버를 정지시키자, credit Usage가 천천히 떨어짐을 볼 수 있습니다.

# 해결 방안

이 문제를 해결하기 위해서는 Polling 주기를 새로 설정해야 했습니다.

1. Data Insert 시 in-memory 신호로 Polling을 돌리는 경우

Data가 Insert 되었을 때, Insert의 수를 기억하여, 그만큼 Polling을 돌리는 경우 입니다.

하지만, 이 방식은 정확한 숫자를 기억하기 위한 동시성 제어가 필요했고, Insert Rollback 등의 문제에서 여러 구간에 걸쳐 memory에 원자적으로 데이터 insert 수를 업데이트 해야 했습니다.

때문에, 불필요한 동시성 제어로 대기로 인한 병목이 발생할 가능성이 있었으며, Data의 수가 알 수 없는 예외에 의해 정합성이 맞지 않게 될 경우 DB에서 폴링해오지 못 할 가능성이 있었습니다.

이러한 문제의 본질적인 해결 방안은 아래와 같습니다.

- Data가 들어온 경우 : 빠르게 데이터를 Polling 해와야 합니다. (Delay 시간 + 외부 API 시간을 포함한 처리시간)으로 인한 지연을 최소화하여야 합니다.

- Data가 더 이상 없는 경우 : DB에 불필요한 Credit소모를 줄이기 위해, Polling을 멈추거나, 줄여야 합니다.

2. Data Insert 시 in-memory 신호로 Polling을 돌리되, Polling의 결괏값이 없을 경우 천천히 Delay를 늘립니다.

이 경우는 3가지의 구성으로 데이터를 빠르고 안전하게 가져올 수 있게 합니다.

- In-Memory Siganl : 바로 Scheduling을 돌게 하여 Back-Off를 적용한 Delay 시간으로 지연이 증가함을 방지합니다.
- Back Off : DB에 Polling할 데이터가 없을 경우 서서히 적용하여, 불필요한 리소스 낭비를 줄입니다.
- Polling : In-Memory Signal에서 미처 잡지 못한 데이터를 2차적으로 확인합니다.



