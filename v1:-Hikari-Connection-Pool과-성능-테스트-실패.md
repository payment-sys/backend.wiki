# 문제 발생

<img width="250" height="121" alt="image" src="https://github.com/user-attachments/assets/96141b51-b541-446b-ad84-02ad119eb49a" />

20개의 결제 승인 요청을 50초 간 총 1000개의 요청의 성능 테스트 진행하였습니다.

<img width="99" height="101" alt="image" src="https://github.com/user-attachments/assets/d1dcac50-8c59-4397-b4d0-d1d6df7c5833" />

총 1000개의 데이터 중 에러율 44퍼센트로 특정 요청 수 이상이 될 시 모든 요청에서 예외가 발생하였습니다.

# 문제 인식

1. 에러율 44% 발생

2. 모니터링 툴 grafana를 이용하여, 정보 수집

<img width="819" height="389" alt="image" src="https://github.com/user-attachments/assets/742473ce-f0e2-4bb6-931b-608a7014aa97" />

<img width="817" height="385" alt="image" src="https://github.com/user-attachments/assets/8198b35c-42b7-456f-878d-baa8d8d38da7" />

3. 04:09:15 ~ 04:10:30 동시 처리 약 60개 수준의 요청이 있었지만, DB 커넥션은 10개 뿐.

4. 약 50개 가량의 PENDING 커넥션 발생

즉, "DB 자원의 문제로 에러율이 44퍼센트까지 치솟는 상황이 발생하였다."고 가정하였습니다.

# 문제 분석1 : Hikari CP 개념 이해

### Hikari Connection Pool

어플리케이션에서 DB 접근 시 아래와 같은 절차를 따릅니다.

<img width="389" height="299" alt="image" src="https://github.com/user-attachments/assets/9da25fb5-ea75-48f8-bc36-818126fbcf21" />

만일, Hikari CP에 커넥션이 없다면, 쓰레드 블록 후 기다립니다.

그 기다리는 쓰레드를 PENDING Connection이라고 부를 수 있습니다.

해당 쓰레드는 timeout을 설정해줄 수 있습니다.

### Hikari 병목 발생 원인 두가지

1. 커넥션 점유 시간이 길다.

2. 커넥션이 근본적으로 부족하다.

# 문제 분석2 : 문제 확인

<img width="652" height="362" alt="image" src="https://github.com/user-attachments/assets/faa7340d-5227-43d0-980d-cd6ffe31b523" />

평균적으로 1초의 커넥션 점유 시간과 2초의 최대 커넥션 점유 시간을 확인할 수 있었습니다.

즉, 긴 커넥션 점유 시간으로 커넥션이 부족하다고 가정하였습니다.

> 커넥션 점유 시간 = (쿼리 수행 시간) + (그 외 커넥션 점유 시간)

이 될 수 있기 때문에, 먼저 Slow Query를 분석 해 보았습니다.

### 1. slow query 확인

<img width="546" height="107" alt="image" src="https://github.com/user-attachments/assets/3b0eb8b8-4f21-4359-81e8-00de4dfac19e" />

0.4초 이상의 슬로우 쿼리는 발견되지 않았습니다.

### 2. 

