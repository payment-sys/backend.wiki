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

### 1. 동기식 처리에서 200개 이상의 Worker가 필요한 이유

현재 결제 요청은 다음과 같은 동기식 구조로 처리됩니다.

```
요청 수신
→ DB 처리
→ PG API 호출
→ PG 응답 대기
→ DB 처리
→ 최종 응답
```

이때 PG API 호출에는 평균적으로 약 1초가 걸립니다.

동기식 처리에서는 톰캣 Worker Thread가 PG 응답을 기다리는 동안 해당 요청에 계속 점유됩니다. 

스레드가 CPU를 계속 사용하는 것은 아니지만, PG 응답이 돌아올 때까지 다른 요청을 처리할 수는 없습니다.

초당 200개의 요청이 들어오고 하나의 요청이 약 1초 동안 처리 중인 상태로 머문다면, 동시에 처리 중인 요청 수는 다음과 같이 계산할 수 있습니다.

```
동시 처리 요청 수
= 초당 요청 수 × 요청 처리 시간
= 200RPS × 1초
= 약 200개
```

따라서 요청을 큐에서 오래 대기시키지 않고 200RPS를 동기식으로 처리하려면, 최소한 약 200개의 요청이 동시에 실행될 수 있어야 합니다.

톰캣에서는 요청 하나가 Worker Thread 하나를 점유하므로, 약 200개 이상의 Worker Thread가 필요합니다.

```
200개의 요청
→ 200개의 Worker Thread 점유
→ 대부분 PG 응답을 기다리며 WAITING
```

Worker 수를 줄이면 CPU 경쟁은 일부 완화할 수 있지만, 처리되지 못한 요청은 톰캣 큐에서 대기하게 됩니다.

예를 들어 Worker가 100개라면 처음 100개 요청이 PG 응답을 기다리는 동안 나머지 요청은 큐에 머뭅니다.

```
첫 번째 요청 그룹: PG 호출 약 1초
두 번째 요청 그룹: 큐 대기 약 1초 + PG 호출 약 1초
```

결과적으로 뒤에 들어온 요청은 외부 API 처리 시간 외에 큐 대기 시간까지 추가되므로 응답 지연이 증가합니다.

즉, 동기식 구조에서는 다음 두 가지 중 하나를 선택해야 합니다.

```
Worker 수를 줄임
→ 큐 대기 증가
→ 요청 Latency 증가

Worker 수를 늘림
→ 동시 처리량 증가
→ CPU 스케줄링 경쟁 증가
```

### 2. 동기식 구조에서 발생한 구조적 문제

대부분의 Worker Thread는 PG 응답을 기다리며 WAITING 상태였지만, 동기식 처리에서는 해당 스레드를 다른 요청에 사용할 수 없었습니다.

그리고 외부 API 호출 전후에는 많은 요청이 동시에 CPU 작업을 수행하면서 2개의 Core를 두고 경쟁했습니다.

정리하면 다음과 같습니다.

```
PG 호출 시간이 약 1초
→ 200RPS 처리를 위해 약 200개의 동시 요청 필요
→ 동기식이므로 요청마다 Worker Thread 하나 점유
→ 대부분의 Thread는 PG 응답을 기다리며 WAITING
→ PG 응답 전후로 다수의 Thread가 동시에 RUNNABLE 전환
→ 2개의 CPU Core를 두고 실행 경쟁
→ Run Queue 및 CPU Pressure 증가
→ 요청별 CPU 대기 시간과 최종 Latency 증가
```

즉, 동기식 구조에서는 긴 외부 API 대기 시간을 감당하기 위해 Worker 수를 늘려야 하지만, Worker 수가 증가할수록 외부 API 호출 전후의 순간적인 CPU 경쟁과 스케줄링 비용이 커질 수 있습니다.

# 문제 해결 방향

<img width="596" height="393" alt="image" src="https://github.com/user-attachments/assets/86f1ca61-7833-42f1-80ce-15579cffe474" />

`http-nio-8080-exec` 즉, 톰캣의 Worker Thread 200개 중 182개의 쓰레드가 WAITING 중이었습니다.

<img width="492" height="216" alt="image" src="https://github.com/user-attachments/assets/1f147a74-b426-4a2a-bf79-ec8ed887e9df" />

이 182개의 WAITING은 Thread-Dump로 봤을 때, `call()` 즉, 외부 API 호출(1초)에서 대기중이었습니다.

쓰레드 덤프를 통해 확인해본 결과 당연하게 많은 요청이 대기 중이었습니다.

즉, 200RPS의 요청이 한 번에 처리되고 한 번에 대기되는 형태는 CPU 비효율적이라 할 수 있었습니다.

이를 해결하기 위해서는 CPU Core 수를 늘리던가, 쓰레드를 줄이는 것이 필수적이었습니다.

때문에, 적은 쓰레드로 유휴 시간 다른 처리를 가능하게 하는(CPU 효율 증가) 방법으로 바꿔야 했습니다.

이를 위해서는 Non-Blocking I/O를 지원하는 Netty를 사용하거나, 가상 쓰레드를 사용하는 방법이 있었습니다.

Netty는 러닝 커브가 높고, 기존 Spring MVC 기반의 코드를 반응형 방식으로 변경해야 한다는 부담이 있었습니다.

반면 가상 스레드는 기존의 동기식 코드를 대부분 유지하면서도, 외부 API 응답을 기다리는 동안 플랫폼 스레드를 다른 작업에 사용할 수 있다는 장점이 있었습니다.

### 때문에, 가상 쓰레드를 사용하는 방식으로 마이그레이션을 시작합니다. 

