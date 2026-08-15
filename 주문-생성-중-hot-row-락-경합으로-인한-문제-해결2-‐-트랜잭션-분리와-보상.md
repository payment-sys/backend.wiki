# 문제 발생

주문 생성 hot row 락 경합으로 인해 에러율이 폭증하였습니다.

이를 쓰기 캐시 도입을 통해 해결하려 했습니다.

하지만, 여전히 HikariCP 커넥션을 얻기 위한 PENDING 쓰레드가 많이 발생하였습니다.

<img width="1875" height="567" alt="{046B1340-8791-4A17-B011-1B58C17507CD}" src="https://github.com/user-attachments/assets/33059e60-39d1-4d80-9c42-56eefe389bb8" />

Async-Profiler의 Wall-Profile을 통해 살펴본 결과, OrderService.create()가 가장 큰 시간을 소모하였고, 그 중 캐시 재고 차감 원자성을 보장하기 위한, 로컬 락이 가장 많은 시간을 소모함을 확인하였습니다.

# 문제 상황 분석





