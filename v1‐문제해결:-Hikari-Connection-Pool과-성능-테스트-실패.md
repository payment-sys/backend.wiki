# 문제 발생

<img width="250" height="121" alt="image" src="https://github.com/user-attachments/assets/96141b51-b541-446b-ad84-02ad119eb49a" />

20개의 결제 승인 요청을 50초 간 총 1000개의 요청의 성능 테스트 진행하였습니다.

<img width="99" height="101" alt="image" src="https://github.com/user-attachments/assets/d1dcac50-8c59-4397-b4d0-d1d6df7c5833" />

총 1000개의 요청 중 에러율 30퍼센트로 특정 구간에서 예외가 폭등하였습니다.

# 이상 징후 발견

우선, 메트릭 수집과 테스트 결과를 통해 이상 징후를 발견하였습니다.

### 이상 징후 발견1 : 비 상식적인 에러율

20 RPS의 요청을 진행하며, 에러율이 비상식적으로 상승하였습니다.

### 이상 징후 발견2 : Latency 급증

<img width="437" height="322" alt="image" src="https://github.com/user-attachments/assets/9de16b88-ffc7-4a6f-81b6-1675ab3d9065" />

해당 API에서 p95와 p99가 22~23초까지 치솟았습니다.

또한, 평균 latency도 동시에 높은 것으로 보아 대부분의 요청이 평균적으로 느렸음을 볼 수 있었습니다.

# 영향 범위 확인

한 개의 API에 대한 테스트였기 때문에, 병목 지점 확인 보다는 자원 지표를 활용하여 확인하였습니다.

### 영향 범위 확인1 : Hikaricp 커넥션 PENDING 수 증가

<img width="444" height="292" alt="image" src="https://github.com/user-attachments/assets/520884ad-70cb-49d0-8087-f38c3e5471a4" />

<img width="439" height="249" alt="image" src="https://github.com/user-attachments/assets/6bc4ff23-6167-4799-9a19-6b782811265b" />

10개의 MAX 커넥션을 가진 HikariCP에서 190개 가량의 PENDING 커넥션이 발생하였고, acquire 시간이 15초 이상 증가함을 보아, DB 커넥션 풀이 빠르게 고갈되었고, 요청 쓰레드들이 커넥션 획득 단계에서 장기간 대기한 것으로 추정되었습니다.



