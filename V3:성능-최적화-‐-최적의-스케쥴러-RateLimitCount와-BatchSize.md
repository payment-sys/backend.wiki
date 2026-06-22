# 가상 쓰레드와 Semaphore

개념 적기

# 테스트 진행1 - 메모리 안전한 가상 쓰레드 수 찾기

<img width="356" height="256" alt="{44C91E24-21CF-4B0A-87A5-0EDB309AF937}" src="https://github.com/user-attachments/assets/2d6a2d1f-f223-47f5-8869-ffaf7678a293" />

<img width="256" height="289" alt="{AC7414B0-339A-4C08-9C61-BB5C5B750DEA}" src="https://github.com/user-attachments/assets/6ae850ec-1623-483d-bf9b-ed527f2094c3" />

<img width="275" height="285" alt="{3CCDDA3F-AA52-4516-8079-22296D30E587}" src="https://github.com/user-attachments/assets/83d37c4c-e583-4c56-85a5-d0954cd2d874" />

최대 277개의 Worker 활성화 시 힙 메모리 부족으로 TCP 연결 close, Major GC 폭증, JVM 힙 포화 상태가 발생하였습니다.

때문에, 약 70%인 190을 Task(가상 쓰레드)의 한계로 설정할 수 있었습니다.

# 테스트 진행2 - 가장 효율적인 Polling Size 찾기

Polling에 있어서 통제할 수 있는 변수는 2가지로 `interval`과 `size`가 있었습니다.

아래는 이에 대한 가정입니다.

|변수|가정|
|-|-|
|interval|polling interval이 작을 수록 초당 Read가 늘어납니다. 즉, Read로 인한 오버헤드가 늘어날 수 있었습니다. 하지만, 요청 지연 시간이 늘어 날 수 있었기 때문에, 서버가 처리할 수 있을 시 바로 처리할 수 있어야 함|
|size|현재 로직 상 size만큼 가상 쓰레드를 생성합니다. 가상 쓰레드에서는 외부 API 호출과 DB 호출 작업을 수행합니다. 즉, Size가 클 수록 동시 수행하는 DB 작업이 늘 수 있었고, 작을 수록 Polling이 더 많이 수행되어 Read 빈도가 늘어날 수 있었습니다.|

위로 미루어보아 interval은 지연 시간과 크게 관련이 있었기 떄문에, 처리할 수 있을 때, 바로 처리할 수 있게끔 Semaphore를 통한 Concurrency Limiter에서 acquire이 성 공 시(서버 처리 가능) 바로 Polling 해올 수 있도록 하였습니다.

반면, Size는 DB 성능까지 확인해야 했기에  테스트 진행 후 값을 비교해보기로 하였습니다.



# 결론(나아가서)