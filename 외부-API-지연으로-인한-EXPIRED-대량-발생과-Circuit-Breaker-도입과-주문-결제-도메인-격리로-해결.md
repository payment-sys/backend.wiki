# 문제 발생

<img width="1257" height="234" alt="image" src="https://github.com/user-attachments/assets/b5bc4143-04f3-40cd-8381-469a8a238ff2" />

주문, 결제 400RPS의 상황에서 외부 API 호출 latency를 3초로 일시적으로 올려, 테스트를 진행했습니다.

<img width="1728" height="488" alt="image" src="https://github.com/user-attachments/assets/9e2bf0ae-f632-459a-821a-97645ba2b0eb" />

2초의 timeout에 걸려, 대부분의 결제 승인 요청들이 UNKNOWN 상태로 저장됨을 확인했습니다.

<img width="172" height="17" alt="image" src="https://github.com/user-attachments/assets/2e41f07f-7233-4c11-8297-2353272b3f9c" />

2분 간 외부 API 호출 지연에 약 2만건의 UNKNOWN 결제들이 생성되었습니다.

```
    fixed-delay-ms: 5000
    in-progress-stale-after-seconds: 5
    unknown-stale-after-seconds: 5
    batch-size: 100
```
현재 UNKNOWN 복구 스케쥴러는 설정과 같이 5초에 한 번씩 수행됩니다.

100개의 UNKNWON 결제를 가져와 처리할때, 최소 2만건은 1000초 즉, 600초의 결제 만료 시간을 가진 Toss PG는 400초 이상의 모든 요청을 EXPIRED로 처리합니다.

때문에, 사용자는 영문도 모른 채 어렵게 잡은 주문을 EXPIRED로 놓쳐버릴 수 있었습니다.

# 해결

### 1. 결제의 생명주기를 포함하는 주문 생명주기

현재는 주문 생성 시 READY 상태의 결제가 1건 생성되고, 이후 해당 결제만 승인할 수 있습니다.

즉, 주문과 결제가 1:1로 강하게 묶여 있어 결제 시도가 만료되거나 실패해도 주문이 유효한 동안 새 결제를 생성할 수 없습니다.

이로 인해 외부 PG 지연 또는 timeout으로 결제가 UNKNOWN/EXPIRED 상태가 되었을 때, 사용자는 주문 예약 시간이 남아 있음에도 새 결제를 시도하지 못하고 주문 만료를 기다려야 합니다.

이를 해결하기 위해 주문은 재고 예약과 만료 시간을 관리하고, 결제는 주문에 속한 개별 결제 시도로 분리할 수 있습니다.

주문이 아직 만료되지 않았다면 기존 결제 시도가 DONE이 아닌 경우 새 결제 시도를 생성할 수 있도록 합니다.

주문은 모든 결제 시도가 최종 실패 상태이고, 주문 예약 만료 시간도 지난 경우에만 만료 처리합니다.

### 2. Circuit Breaker로 외부 PG 장애/지연 구간에서 승인 요청을 빠르게 차단

많은 결제 지연으로 인해 UNKNOWN으로 전환 시 사용자는 많은 시간을 기다려야 했습니다.

이보단, 사용자에게 새롭게 결제 승인 시도를 할 기회를 주어 처리 가능할 시 빠르게 결제 시도할 수 있도록 합니다.

다만, 이를 위해서는 무차별적인 승인 시도를 방지하기 위해 API 자체 Circuit Breaker를 통해, 불필요한 DB 자원 소모를 막아야 합니다.

### 3. 서킷 브레이커 OPEN 예외 시 결제 시도를 READY 상태로 전환하여 사용자에게 재시도 기회를 제공한다.

서킷 브레이커에 걸렸을 때, READY로 전환하여 계속 결제를 이어갈 수 있도록 합니다.

### 4. 결제 만료 시 재결제 시도가 가능하도록 payment 생성 설계 혹은 결제 만료 시간보다 짧은 주문 만료 시간




Order는 재고 예약과 주문 만료를 관리한다.
PaymentAttempt는 각 결제 시도의 생명주기를 관리한다.

새 PaymentAttempt는 기존 시도가 최종 실패 상태일 때만 생성한다.
UNKNOWN/IN_PROGRESS가 있으면 새 결제를 만들지 않고 상태 확정을 기다린다.

주문은 예약 시간이 지났더라도 모든 결제 시도가 최종 상태로 확정된 뒤에만 만료한다.