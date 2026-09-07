# 문제 발생

CPU 부족으로 인한, 수평 확장을 통해, MAX Latency를 안정화하려 하였습니다.

ALB, 2개의 인스턴스로 라운드 로빈 방식의 부하 분산을 하였습니다.

하지만, 테스트 도중 PENDING Payment 생성 시 에러가 대량 발생하였습니다.

<img width="583" height="39" alt="{B3DFA76B-56F1-4D6A-808C-1241F99035A6}" src="https://github.com/user-attachments/assets/0718322b-e825-41e6-9d70-9469a98835f8" />

# 문제 분석

<img width="871" height="350" alt="{BD60616B-8F24-4D1B-AAA8-D1A72D783296}" src="https://github.com/user-attachments/assets/0179a9f3-d9fd-4cd4-bc1d-3144826afc10" />

서버1,2에서는 하나의 DB Queue Table에 접근합니다.

그 후, 해당 Table에서 `READY` 상태의 PaymentQuantityEvent를 Select 해옵니다.

때문에, 단일 소비 지점만 있었던 전과는 다르게 동시에 공유 자원에 접근할 수 있는 임계 구역이 생기게 되었습니다.

# 문제 해결

문제를 해결하기 위해서는 DB Queue Consumer가 동시에 접근하지 못하도록 해야 했습니다.

