# 문제 발생

200RPS의 테스트를 진행하던 도중 에러율이 폭증하는 문제가 발생하였습니다.

# 이상 현상 발생

<img width="454" height="236" alt="{7491DF51-BCB4-44BF-8858-9193DA49A2CC}" src="https://github.com/user-attachments/assets/7b1276fa-4b4d-4f37-b1a6-53b1f63abd91" />

<img width="457" height="245" alt="{8CAB12B7-49C4-4A45-856B-EA54041CB4D9}" src="https://github.com/user-attachments/assets/f8748193-dd6f-4e89-9d78-0f219ff3f1c5" />

PG 호출이 평균 1초 가량이 걸렸음에도 불구하고, 최종 응답의 P50이 2초 가량으로 증가하였습니다.

즉, PG 호출을 제외한 하나의 요청-응답 사이클이 0.x초~1초 가량이 걸렸음을 의미했습니다.

<img width="449" height="244" alt="{89FF457D-8CDC-468A-AF54-49DB7EBC9EEA}" src="https://github.com/user-attachments/assets/d1971922-4d5c-41c4-9a5e-c60e17d68715" />

<img width="458" height="250" alt="{AE461F6D-446D-4496-AF20-5E60BCB5B1C4}" src="https://github.com/user-attachments/assets/35fa3c11-bd36-48ca-aafb-177c43ca2637" />

DB 병목을 확인하기 위해 HikariCP 사용량을 살펴보니 순간적인 1의 PENDING을 제외하고는 그리 병목의 증거를 찾을 수 없었습니다.

<img width="451" height="240" alt="{01814310-3FEA-4BB3-9FFC-B19B8191B78D}" src="https://github.com/user-attachments/assets/aa01db3d-f4a8-4014-8728-f0a857a6eb51" />

<img width="448" height="241" alt="{75018C26-E8EB-4E3E-B820-151FE42F586B}" src="https://github.com/user-attachments/assets/03a1f5b1-a519-4667-81cb-a4df27b2efe9" />

CPU 병목 확인을 위해 Run Queue 지표를 살펴보니, 최대 20개의 작업이 CPU를 할당받기 위해 묶여있었음을 볼 수 있었습니다.

또한, 15초간 60%의 대기 시간 또한 볼 수 있었습니다.

즉, 2개의 Core를 가진 CPU가 수행해야 하는 작업이 많았다고 해석할 수 있었습니다.

# 원인 추론

### 1. 직렬 vs 병렬

외부 API가 1초 가량 걸릴때, 초당 200개의 요청을 처리하기 위해서는 200개의 Worker를 둬야 합니다.

큐를 늘리고, max worker를 줄인다면, 몇개의 요청은 직렬로써 처리되어, 앞의 요청 1초에 더해 자신의 외부 API 시간 2초 가량을 대기하게 됩니다.

그렇게, max worker를 늘릴 경우 위와 같이 2개의 코어를 가진 CPU는 200개 이상의 작업을 병렬적으로 처리하게 됩니다.

즉, 200개 이상의 작업을 병렬적으로 실행함은 직렬로 인한 마지막 요청의 처리가 매우 길어지는 현상을 막기 위함입니다.

### 2. 병렬 수행의 플러스 알파

200개를 병렬로 처리하기 위해서는 worker가 200개가 필요하니, 동기식에서는 200개의 톰캣 worker가 필요합니다.

이때, 200개의 요청이 한 번에 들어온다면, 순간적으로 CPU는 많은 부하를 받게 됩니다.

이로 인해, 순간적으로 CPU를 점유하기 위한 경쟁이 일어나고 Run Queue 또한 증가하게 됩니다.

200개를 병렬로 처리한다면, 외부 API 시간인 1초

# 문제 해결



<img width="596" height="393" alt="image" src="https://github.com/user-attachments/assets/86f1ca61-7833-42f1-80ce-15579cffe474" />

`http-nio-8080-exec` 즉, 톰캣의 Worker Thread 200개 중 182개의 쓰레드가 WAITING 중이었습니다.

<img width="492" height="216" alt="image" src="https://github.com/user-attachments/assets/1f147a74-b426-4a2a-bf79-ec8ed887e9df" />

이 182개의 WAITING은 Thread-Dump로 봤을 때, `call()` 즉, 외부 API 호출(1초)에서 대기중이었습니다.

쓰레드 덤프를 통해 확인해본 결과 당연하게 많은 요청이 대기 중이었습니다.

즉, 200RPS의 요청이 한 번에 처리되고 한 번에 대기되는 형태는 CPU 비효율적이라 할 수 있었습니다.



