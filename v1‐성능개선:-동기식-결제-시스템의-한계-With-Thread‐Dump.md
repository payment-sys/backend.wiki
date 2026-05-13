# 문제 발생

160RPS의 테스트에서 워커 쓰레드의 `Queue Capacity is full` 에러가 발생했습니다.

# 이상 현상 확인

<img width="400" height="194" alt="image" src="https://github.com/user-attachments/assets/734df67d-fc59-4f0e-9acd-a8b445868152" />

<img width="410" height="189" alt="image" src="https://github.com/user-attachments/assets/0d6c584a-f49e-44a1-ab4b-b4f72e38991e" />

현 톰캣 워커 쓰레드 설정인 max 200개가 모두 생성되었습니다.

또한, 피크 시간대에 톰캣 커넥션 수가 총 300개로 확인되었습니다.

Tomcat Worker Thread는 max 설정값인 200개까지 생성되었고, 추가 Socket 처리 작업이 Executor Queue로 밀리며, `Queue Capacity is full` 에러가 발생하였습니다.

<img width="1351" height="185" alt="image" src="https://github.com/user-attachments/assets/7c5af8f0-3a6e-402f-bc36-1734063f0bec" />

CPU 사용량이 높아지긴 하였으나, CPU 자체가 1차 병목이라고 단정할 근거는 부족했습니다.

<img width="721" height="193" alt="image" src="https://github.com/user-attachments/assets/50b81608-de0b-4cf0-8347-ae9caf5c3459" />

총 10개의 HikariCP 커넥션이 최대 6개까지만 사용됨을 볼 수 있습니다.

# 로그 확인

<img width="521" height="184" alt="image" src="https://github.com/user-attachments/assets/46b22a52-8418-4811-a564-f4b015e6117b" />

API 로그에서는 톰캣 Queue가 가득 차, 예외를 반환하는 상황이었습니다.

### Thread-Dump 확인

정확한 병목 지점 확인을 위해 쓰레드 덤프를 확인해보았습니다.

<img width="596" height="393" alt="image" src="https://github.com/user-attachments/assets/86f1ca61-7833-42f1-80ce-15579cffe474" />

`http-nio-8080-exec` 즉, 톰캣의 Worker Thread 200개 중 182개의 쓰레드가 WAITING 중이었습니다.

<img width="492" height="216" alt="image" src="https://github.com/user-attachments/assets/1f147a74-b426-4a2a-bf79-ec8ed887e9df" />

이 182개의 WAITING은 Thread-Dump로 봤을 때, `call()` 즉, 외부 API 호출(1초)에서 대기중이었습니다.

# 분석

```
1. 160RPS
2. 1초의 외부 API와 2개의 트랜잭션. 즉, 1 + a의 시간이 필요
3. 톰캣 커넥션 300개까지 포화
4. `Queue Capacity is full`에러 발생
5. +a의 시간에는 컨텍스트 스위칭, 코드 수행 시간, 로그, 쿼리 실행 시간 등 시간 포함
```

즉, 1초의 시간을 격리하지 않는 이상, 목표인 200RPS까지 도달은 불가능으로 보였습니다.

또한, API에서 에러 발생으로 재시도가 발생한다면, 연쇄적으로 대량의 장애가 예상되었습니다.

때문에, 이를 해결하기 위해서 구조적인 개선이 필요하였습니다.

# 해결 방안 적용
 
1. Tomcat Worker Thread 증가 테스트

Tomcat Worker Thread 수를늘려 Queue Full 문제가 완화되는지 확인했습니다. 

<img width="439" height="329" alt="image" src="https://github.com/user-attachments/assets/9cfe132d-cb56-4bee-8982-e2e2a375be8f" />

하지만, Worker Thread 수를 늘리자, 더 많은 요청이 서버 내부에 체류하게 되었고, OS 메모리 사용량이 더욱 빠르게 증가했습니다.

때문에, OS 메모리 고갈로 인해, 서버가 현저히 느려지게 되었습니다.

2. DB-Backend Queue

결국, 문제를 해결하기 위해서는 160RPS에서 1초의 API 호출 시간을 톰캣의 워커 쓰레드와 격리 시켜야 했습니다.