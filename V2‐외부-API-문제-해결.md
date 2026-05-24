# 문제 발생

160RPS의 테스트 도중 에러율이 폭증하는 상황 발생하였습니다.

# 이상 현상 확인

<img width="1620" height="524" alt="{6A6629C7-ACF4-4776-8302-16DA97D7AD16}" src="https://github.com/user-attachments/assets/3fc948f3-90bc-4196-97af-d939c726558c" />

160RPS 가량의 요청량이 들어오자, CPU 사용량이 증가하였습니다. 또한, CPU보다 수행해야할 작업량이 많았기 떄문에, Run Queue의 압박이 있었고, 이는 Latency의 증가로 이어질 수 있는 가능성이 있었습니다. 

<img width="1620" height="467" alt="{286CEC95-A4CE-4A64-9F5F-DF4FB464D29C}" src="https://github.com/user-attachments/assets/cb4d2ada-4c8c-4abb-9ae9-558e2c1119c3" />

page swap이 증가하긴 했으나, CPU의 Procs Blocked가 거의 0이었기 때문에, 이로 인해 성능에 영향을 그리 크게 주지는 않았을 것이라 예상했습니다.

<img width="1618" height="627" alt="{04B71844-7012-4701-AA6D-B3BF7FCB6285}" src="https://github.com/user-attachments/assets/d3741de9-5f02-4a3f-a1a6-e11452bdaf55" />

JVM에서는 상황이 많이 달랐습니다. 21:30 시점 체류 요청 수가 급격하게 증가하였고, HikariCP의 Pending 쓰레드가 급격히 증가했습니다.

또한, 힙 사용량도 급격히 증가하였습니다.

최후에는 무수한 에러와 함께 Heap Out Of Memory로 JVM 프로세스 다운되었습니다.

# 로그 확인

21:30의 문맥을 파악하기 위해 로그를 분석해보았습니다.

<img width="190" height="123" alt="{B6BB5B8B-AD85-4A3F-91D3-A8AD326D29DF}" src="https://github.com/user-attachments/assets/5d7636c2-87a7-4ecc-9a0b-66d6407e213e" />

하나의 요청에서 6초를 소비함을 볼 수 있었습니다.

<img width="1028" height="53" alt="{962E4F9B-773C-454C-B8E6-211DC2BECEC5}" src="https://github.com/user-attachments/assets/644a3df6-0be8-43c3-9d90-da0a8a406bcc" />

<img width="298" height="19" alt="{FB1C377D-1E06-4780-A4AE-2642F9163A31}" src="https://github.com/user-attachments/assets/fd65e455-acde-4d50-9c7b-bfe39d3cdaf8" />

재시도 원인을 살펴보면 문맥은 아래와 같았습니다.

```
1. 승인 요청을 받았고, DB 저장 후 외부 API 호출
2. 외부 API 호출 중 알 수 없는 이유로, Timeout
3. `ResourceAccessException`으로 재시도
4. 이미 처리된 요청이므로 예외
5. 동기식에서 2번의 외부 API 호출로 Latency의 급격한 증가
```

# 문제 분석

우선, 아래와 같이 문제를 파악해야했습니다.

1. 근본적으로 외부 API 호출에서 왜 Timeout이 되었는가?
2. 에러가 폭증했을 때, 왜 heap Out Of Memory가 되었는가?

# 외부 API 호출에서 에러가 났을 때

외부 API의 경계는 아래의 4가지의 상황 나누어 봐야 한다고 생각했습니다.

1. 요청 처리 : 우리 서버가 외부 API에 제대로 요청을 보내는가?
2. 네트워크 통신(I/O)과 외부 API : 외부 API에서 요청을 처리한 응답을 우리 서버에서 제대로 받는가?(외부 API 상태와 우리 서버의 상태가 같은가?)
3. 응답 처리(역직렬화) : 응답을 받은 후 역직렬화를 제대로 하는가?

### 요청 처리: 제대로 된 요청을 보내는가?

이는, 애플리케이션 영역에서 확인이 가능했습니다.

PaymentKey로 멱등성을 책임지는데, 재시도를 통해 `이미 처리된 요청` 응답을 받을 시 제대로 된 요청을 보내는 것이었습니다.

### 네트워크 통신과 외부 API

이는 외부 API의 응답에 관한 내용이었습니다. 2가지로 나뉠 수 있었습니다.

1. 외부 API가 응답을 보냈지만, 우리 서버까지 안 온 경우
2. 외부 API가 응답조차 안 보낸 경우

이는 둘 다 응답을 못 받은 경우이기 떄문에, TCP 레벨에서 외부 API의 [SYN, PSH] 패킷을 못 받은 경우 2가지 모두 해당할 수 있었습니다.

### 응답 처리

응답을 제대로 받지만, 역직렬화를 제대로 못하는 경우입니다.

우리 서버에서는 `NIC -> Receive Socket Buffer -> Callback Queue(Tomcat) -> 역직렬화` 순으로 진행됩니다.

때문에, 이 과정 중 유실 혹은 에러를 확인해야 했습니다.

# TCP Dump + WireShark를 통한 분석

<img width="1778" height="201" alt="{9903B7D3-52E1-4BFB-8ACB-FC023D80C177}" src="https://github.com/user-attachments/assets/07705b26-aa88-4796-800a-3dc9c114ae82" />

위는 정상적인 TCP 요청<->응답 패킷 페이 로드입니다.(*3-Way-Handshake는 커넥션 재사용으로 없습니다.)

|    |1|2|3|4|
|---|---|---|---|---|
|서버|Seq 1 --(400)--> 401 --(101)--> 502 --(5)--> 507 |요청 완료|Ack 616|Ack 621|
|외부 API||Ack 401, 502, 507|Seq 311 --(305)--> 616|Seq 616 --(5)--> 621|

위와 같이 Psh,Ack로 패킷을 분할하여 보내고, Ack로 받았음을 표시합니다.

이 중 특별한 사항을 찾아보겠습니다.

<img width="1713" height="67" alt="{AB51B077-8017-406D-AD26-A1833D049338}" src="https://github.com/user-attachments/assets/a8ad90e4-0295-4ca9-b2f2-543b4c8d55f0" />

Syn -> Syn,Ack -> Ack 를 보니 새로운 커넥션이 생성되었습니다.

즉, 해당 시점 외부 API 호출량의 증가로 인해 새로운 커넥션을 생성한 것이었습니다.

해당 커넥션 기준 TCP Stream을 따라가보니, 아래와 같은 데이터가 발견되었습니다.

<img width="1864" height="273" alt="{FC838BB1-39AE-4F6D-9C84-32F2D3526065}" src="https://github.com/user-attachments/assets/5c7b557e-0987-40eb-b787-2bc2d1920d5d" />

대충 이건 원인이 아님

<img width="805" height="135" alt="{D7FDECA6-5ED2-48F9-9727-7FFEEC64960D}" src="https://github.com/user-attachments/assets/0647d086-fcd1-4043-bd41-0762e8364116" />

여러 네트워크 패킷 요청-응답을 살펴보았지만, 병목의 원인이 발견되지 않았습니다.(1.2초 이상의 Latency는 없었음)

# 결국, NIC <-> JVM의 문제

