# 문제 발생

계속된 테스트에서 HikariCP의 커넥션 사용 시간 MAX가 0.6초 가량이 나왔습니다.

이상 현상을 관측한 결과 총 3번의 150RPS 테스트에서 커넥션의 시간 MAX가 0.25~0.6초 가량으로 안정적이지 않은 사용 시간을 관측하였습니다.

Async-Profiler WALL-Time profile을 통해 관측한 결과, 

<img width="583" height="21" alt="{4847CC2D-1D95-4ED9-85CB-DBBA9C2D44C9}" src="https://github.com/user-attachments/assets/e9574d09-be59-43ea-aaa5-78c0e274cf74" />

<img width="370" height="31" alt="{59E8D409-BFB0-45FD-B0FC-D204766FE2AE}" src="https://github.com/user-attachments/assets/d495bf10-30b1-43f1-a852-0bc76a6b2299" />

-payment Wall-time Percent-

<img width="371" height="32" alt="{BF16A6F5-C7D9-44C0-A03F-64CAB096683A}" src="https://github.com/user-attachments/assets/147b15a6-2549-4ec1-98e3-ff81dbf0581f" />

-order Wall-time Percent-

위와 같이 0.24%의 Wall-Time을 차지하는 Payment 비즈니스 로직과는 다르게, Order 생성에서 3.34% 가량이 걸림을 알게 되었습니다.

# 문제 분석 - 병목 위치 식별

createOrder()는 3가지의 메서드로 구성됩니다.

1. Product reserve()
2. Order create()
3. Payment create()

<img width="403" height="28" alt="{77808CB9-3F9D-4B99-9D72-44952A74F7D1}" src="https://github.com/user-attachments/assets/f11d2ef8-7e5a-40e7-951b-0772bee56778" />

3.34%에서 2.82% 가량을 reserve()에서 사용되고 있음을 확인했습니다.

reserve()는 DB 쿼리 자체보다, 재고 차감의 원자성을 보장하기 위한 임계 구역에서 시간이 발생하고 있었습니다.

특히 여러 상품을 한 번에 차감하기 위해 상품 ID 기준으로 락을 획득하고, 캐시 재고를 검증 및 차감한 뒤 WAL append를 수행하는 구조입니다. 이 과정은 개별 요청 기준으로는 짧은 시간이지만, 150RPS 환경에서는 동일 상품 또는 인접한 Hot 상품에 대한 요청이 겹치면서 락 대기 시간이 순간적으로 증가할 수 있습니다.

그 결과 createOrder() 트랜잭션이 열린 상태에서 reserve() 구간이 길어지고, HikariCP 입장에서는 커넥션을 반납하기까지의 시간이 불안정하게 증가한 것으로 판단했습니다.

즉, 커넥션 사용 시간 MAX가 0.25~0.6초로 튀는 현상은 단순히 SQL 실행 시간이 길어서라기보다는, 트랜잭션 내부에서 수행되는 재고 예약 로직의 락 대기 및 WAL append 비용이 일부 요청에서 길어졌기 때문으로 분석했습니다.

# 문제 분석 - 병목 위치 분석

reserve()는 현재 아래와 같이 수행됩니다.

<img width="1194" height="118" alt="image" src="https://github.com/user-attachments/assets/a8516ee4-ae83-4e6e-8ea9-5eed1b23ecb1" />

즉, 캐시의 상품 재고를 원자적으로 차감하기 위해서는 read-write를 락으로 묶는 것이 불가피한 상황입니다.

하지만, 락 내부에서 하는 것들이 많습니다.

즉, 현재 재고 차감에서는 SSoT가 지켜지지 않고, 불필요한 로직이 많이 있었습니다.

# 문제 해결

### 1. Keep It Small - 불필요한 로직 삭제

현재, 캐시는 DB에서 분할 정복을 통해 재고를 가져옵니다. 이는, 후에 Redis 전환 시 가용성을 위해 설계한 방식입니다.

하지만, Keep It Small 원칙에 따라, 한 번에 캐시로 재고를 올려놓기로 하였습니다.

### 2. SSoT 정하기

전체 제고의 일부만을 캐시에 올려둠으로 SSoT의 경계가 무너지게 되었습니다.

Update를 