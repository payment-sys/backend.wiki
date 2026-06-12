# 문제 발생

비동기 전환 후 160 RPS 테스트

에러울 상승

<img width="505" height="271" alt="{81AFCA2C-EAE8-41C0-AA77-9CF46F247CB2}" src="https://github.com/user-attachments/assets/0a8d0fd5-0163-4005-88be-45372bc1cb2a" />

대충 PENDING 상태 커넥션 증가

슬로우 쿼리 확인 시 느린 쿼리

<img width="518" height="249" alt="image" src="https://github.com/user-attachments/assets/5ccf8647-f025-49c6-926b-de05a53db2d6" />

batchSize 만큼의 id를 가져오는 쿼리가 느림

SkipLocked라 락 경합 없음

<img width="688" height="44" alt="image" src="https://github.com/user-attachments/assets/6e652a58-9264-442a-9706-152aabc154e3" />

17000 row 중 6.67% 뺴고 다버림
=> 비효율적 스캔을 필요한 범위만 스캔할 수 있도록