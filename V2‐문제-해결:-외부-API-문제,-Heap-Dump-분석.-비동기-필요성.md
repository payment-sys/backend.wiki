# 문제 발생

HttpClient 측에서 외부 API 서버로 FIN 패킷을 전송하며 커넥션을 종료하는 현상이 확인되었습니다.

모니터링 결과

160RPS의 부하 처리 중 Major GC 동작 수행이 증가하였으며, 이에 따라, 외부 API 처리 지연도 증가하였습니다.

때문에, Timeout이 발생하게 되었고, Timeout이 발생하자 서버는 외부 API에 FIN 패킷을 보냄과 동시에 소켓을 닫았습니다.

# 문제 해결

문제를 해결하기 위해서는 "무엇이 Major GC를 수행하게 하였는가"를 식별하는 것이 중요하다 생각하였습니다.

떄문에, 해당 부하 시 힙의 상태를 보기 위해 Heap Dump 프로파일링을 사용하였습니다.

### Heap Dump

Major GC 동작 전과 Major GC 동작 후를 비교하여, Major GC로 인해 삭제되는 객체를 보고자 하였습니다.

***(GC를 수행하지 않은 heap dump(-all)와 Full GC 이후 live heap dump를 비교했습니다.)***

즉, Major GC로 인하여 사라지는 객체가 많다면, 해당 객체의 생성, 생명주기를 최적화 해야 함을 의미했기 때문입니다.

<img width="731" height="146" alt="{D337CFAA-5345-4E54-BF54-52AFF43DACBC}" src="https://github.com/user-attachments/assets/74f80371-449a-4478-b216-a6792853d897" />

비교 결과 Major GC 이후 약 3.5MB 가량이 삭제되었고, 남아있는 객체는 대부분 Http 요청 처리를 위한 객체였습니다.

Major GC를 돌았음에도, 약 3.5MB의 소량의 힙 메모리 밖에 정리하지 못했다면, 힙을 차지하던 대부분의 객체는 alive 상태로 도달 가능한 객체였습니다.

또한, 대부분이 Http 요청 처리를 위한 객체였기 때문에, 이는 

160RPS의 부하 상황에서 1초의 외부 API 지연과 2개의 트랜잭션 지연의 API에서 192MB라는 힙 영역은 매우 작다 판단하였습니다.