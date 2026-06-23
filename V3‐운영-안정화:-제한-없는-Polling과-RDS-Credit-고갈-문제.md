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