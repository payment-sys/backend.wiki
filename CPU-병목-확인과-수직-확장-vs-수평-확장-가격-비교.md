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

