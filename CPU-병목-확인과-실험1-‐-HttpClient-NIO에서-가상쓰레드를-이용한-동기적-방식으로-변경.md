# 문제 발생

Hot Record 집중 부하 시 락 경합으로 인한 성능 이슈를 발견하고 쓰기 캐시의 도입으로 에러율을 낮췄습니다.

하지만, 여전히 P99 ~ MAX의 값이 2초를 초과하는 경우가 있었고, 성공 응답률도 99.99% 이상이 발생하였습니다.

USE 중 이용률, 포화도를 확인해본 결과는 다음과 같았습니다.

지표 | 부하 전 | 부하 중/최대 부하
-- | -- | --
CPU Usage | 약 5~10% | 약 60~80%
CPU Load Average | 약 0~0.5 | 약 5~7
CPU PSI / Waiting | 거의 0% | 약 50~70%
Memory Available | 약 300~400 MiB | 약 90 MiB
Memory PSI | 거의 0% | 약 0.1~0.3%

즉, 현재 CPU 작업을 위한 대기 시간이 매우 긴, CPU 포화 상태라고 볼 수 있었습니다.

# 문제 분석

async-profiler를 통해 CPU Time을 추적한 결과는 아래와 같습니다.

<img width="738" height="500" alt="{40D251C1-BC45-45B2-99D1-F6B6CDC572BA}" src="https://github.com/user-attachments/assets/26476d84-e9eb-413c-8274-46f94b4b61e1" />

<img width="540" height="29" alt="{CC8F9082-3393-4911-B1C9-E9DAA25C9894}" src="https://github.com/user-attachments/assets/d3726743-61cf-44bf-87d9-135e9c424e1c" />

현재, HttpClient를 사용한 외부 API 호출에서 여러 Worker Thread가 생성된 것을 볼 수 있습니다.(나누어진 여러 칸)

<img width="600" height="400" alt="image" src="https://github.com/user-attachments/assets/c2acf88c-5b2e-40fa-bd2e-278c7c3362e3" />

위의 그림과 같이 가상 쓰레드로 요청 검증 후 HttpClient 내부 NIO Worker Thread로 작업이 디스패치되며, 이후 완료 이벤트를 통해 Virtual Thread가 재개됩니다.

이 `NIO Worker Thread로 디스패치`되어, HttpClient의 역직렬화 등 플랫폼 쓰레드로 수행된다는 뜻입니다.

즉, 외부 API 호출 및 대기, 콜백 처리를 기존 Virtual Thread로 계속해서 처리하는 것이 낫다고 판단하였습니다.

# 결과 확인

<img width="900" height="250" alt="{C3656E2F-6354-4F63-AE8C-59F8C440B019}" src="https://github.com/user-attachments/assets/920a9f38-a734-4b06-a58b-196dcc11acf4" />

동기식으로 바꾼 후 Async-Profiler를 통한 Profile에서 HttpClient를 위한 쓰레드 생성이 사라짐을 볼 수 있었습니다.(나누어진 여러 칸이 사라짐)

아래는 HttpClient 방식에 따른 비교 지표입니다.

|지표|NIO 방식|동기식(가상 쓰레드) 방식|
|--|---|----|
|p95|1.18초|1.17초|
|p99|1.429초|1.369초|
|CPU Load Average|최대 5.54 최소 3.95|최대 3.78 최소 1.48|
|평균 CPU PSI(15s)|약 40%|약 22%|
|평균 Context Switch|19649|15504|

즉, 현재 구조에서는 NIO 실행 모델의 플랫폼 스레드 스케줄링 비용보다, 가상 스레드에서 동기식 호출을 유지하는 방식이 훨씬 효율적이었슴을 볼 수 있었습니다.

<img width="934" height="373" alt="{FEA5487E-0858-414A-A88F-11ACAFDC0BBC}" src="https://github.com/user-attachments/assets/585f09bd-4468-460c-ae06-555b601e9373" />

위를 아래와 같이 바꿈으로 CPU 효율을 높일 수 있었습니다.

<img width="959" height="195" alt="{9A7DA1B4-5C44-4A5B-8CF1-F6F48F67B3FF}" src="https://github.com/user-attachments/assets/c6b768b3-3979-4bec-adb1-c3828065001f" />

