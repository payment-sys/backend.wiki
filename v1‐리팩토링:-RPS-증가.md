# 성능 목표 설정

성능 테스트는 20 -> 40 -> 60 -> 80 -> 100 순 3분 간 진행할 예정이었습니다.

문제는 40RPS의 성능 테스트에서 발생했습니다.

```
1. 1초의 외부 API 호출 시간
2. 2개의 트랜잭션
3. 40RPS에서 초당 80개의 커넥션 필요, 현재 10개의 커넥션
```

`커넥션 1개당 처리해야 하는 횟수 = 80회/sec ÷ 10개 = 8회/sec`

따라서 커넥션 1회 점유 시간이 평균 0.125초 이하여야 이론상 대기열이 증가하지 않았습니다.

만약, 0.125초를 넘는다면, 계속해서 PENDING 쓰레드가 늘어나고, 이로 톰캣 쓰레드 풀이 고갈되거나, 무수히 많은 timeout 에러가 발생할 수 있었습니다.

<img width="456" height="289" alt="image" src="https://github.com/user-attachments/assets/90fe8b0a-ac7a-4cf4-8baf-b28c353803e4" />

<img width="591" height="287" alt="image" src="https://github.com/user-attachments/assets/1b387747-b8c1-4095-aef2-cb506078101e" />

<img width="452" height="289" alt="image" src="https://github.com/user-attachments/assets/001571e9-6f2d-4af6-8b98-e0e8d0669cd8" />

실제로, 테스트 결과 40RPS 시 평균 커넥션 점유 시간이 0.125를 넘었기 때문에, PENDING 상태의 쓰레드가 증가했고, 이로 톰캣 쓰레드마저 고갈되었습니다.

# 인덱스 설정

<img width="1103" height="104" alt="image" src="https://github.com/user-attachments/assets/ab337a64-e3d1-4a59-9b64-6391eeb35218" />

에러율 0%로 처리가능

# 유휴 쓰레드와 비동기 처리 필요성

<img width="613" height="287" alt="image" src="https://github.com/user-attachments/assets/27a6f795-071c-43e2-be79-9293be4fbdda" />

100RPS까지는 잘 버티는 모습

200RPS

1초 간 
