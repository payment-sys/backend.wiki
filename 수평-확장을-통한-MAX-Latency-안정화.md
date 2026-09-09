# 문제 발생

계속된 테스트에서 MAX Latency가 2초 이상을 상회하는 연속된 결과가 발생하였습니다.

<img width="506" height="234" alt="image" src="https://github.com/user-attachments/assets/f7f12dcf-0823-4b88-9417-08a2788f38b4" />

해당 테스트 시 CPU의 지표는 아래와 같았습니다.

<img width="400" height="202" alt="image" src="https://github.com/user-attachments/assets/2098c5a6-2f7d-4ead-bd19-560b1b8cde9a" />

<img width="400" height="205" alt="image" src="https://github.com/user-attachments/assets/3badc199-0a96-47ca-bb52-fed51262d65c" />

<img width="404" height="203" alt="image" src="https://github.com/user-attachments/assets/1166e2ff-0054-4d05-b07e-ce6b7f3e7524" />

1. load_average: I/O 혹은 CPU 작업량이 코어 수 보다 많았습니다.
2. CPU PSI(15s): 작업들이 15초 간 평균 40%가량의 시간을 코어를 얻기 위해 대기하였습니다.
3. CPU Utilization: CPU 사용률은 약 6~70% 가량입니다.

따라서, load_average 단독이 아니라 CPU PSI와 latency spike가 함께 상승한 점을 근거로, 현재 2 vCPU 환경에서는 순간적인 CPU 코어 부족이 MAX latency 상승에 영향을 주었을 가능성이 높다고 판단하였습니다.

# 문제 분석

해당 가정을 조금 더 확실히 하기 위해서 CPU Core가 2개인 현재 small 인스턴스를 4개인 xLarge로 수직 확장 시켜보았습니다.

small에서 xlarge로 변경하면 CPU core 수와 메모리 용량이 함께 증가하므로, CPU만을 독립 변수로 둔 완전한 통제 실험은 아닙니다. 

다만 small 환경에서 메모리 사용량은 안정적이었고, swap 사용 증가나 memory PSI 상승 같은 메모리 압박 징후는 관찰되지 않았습니다. 

따라서 기존 병목의 주요 원인이 메모리 부족일 가능성은 낮다고 판단했습니다.

반면 CPU PSI는 40~60% 수준까지 상승했고, payment finalize 구간의 tail latency와 HikariCP pending이 함께 관찰되었습니다.

따라서 xlarge에서의 개선은 메모리 증가보다는 CPU core 증가로 인한 CPU scheduling pressure 완화의 영향이 더 컸다고 해석했습니다.

<img width="540" height="231" alt="image" src="https://github.com/user-attachments/assets/c371fc78-fd72-49a1-afd8-807a880e9da5" /> <매우 미미한 memory PSI>

### small vs xLarge 비교

| 항목 | small | xLarge | 해석 |
| --- | ---: | ---: | --- |
| CPU core count | 2 core | 4 core | xLarge에서 동시에 실행 가능한 CPU 작업 수 증가 |
| Load average | 최대 5~6 수준 | 최대 3.5~3.8 수준 | small은 core 수를 크게 초과, xLarge는 대부분 core 수 이하 |
| CPU PSI 15s | 약 40~60% | 평시 약 7~9%, 초기 spike 약 22% | xLarge에서 CPU 대기 시간이 크게 감소 |
| CPU utilization | 약 60~70% | 평시 약 35~40%, 초기 spike 약 75% | xLarge에서 평균 CPU 여유 확보 |
| Max latency | 지속적으로 2s 이상, 일부 3s 이상 | 대부분 1.1~1.3s 수준 | tail latency spike가 크게 완화됨 |
| P99 latency | 대략 1~2s 구간 | 약 1.1~1.2s 수준 | 상위 지연도 더 안정화 |
| Hikari 영향 | active max 도달, pending/timeout 발생 | pending/timeout 완화된 것으로 추정 | CPU 대기 감소로 커넥션 반환/획득 흐름 안정화 |
| 결론 | CPU scheduling pressure 존재 | CPU headroom 확보 | 병목 원인은 메모리보다 CPU headroom 부족 가능성이 높음 |

즉, HikariCP Pending, Max Latency, p99, 0.01 Over Error 모두 CPU의 병목으로 인한 결과로 확정하였습니다.

### 비싼 xLarge

| 항목 | t3.small | t3.xlarge | 차이 |
| --- | ---: | ---: | ---: |
| vCPU | 2 | 4 | +2 |
| Memory | 2 GiB | 16 GiB | +14 GiB |
| 시간당 비용 | $0.026/hr | $0.208/hr | +$0.182/hr |
| 일 비용, 24h | $0.624/day | $4.992/day | +$4.368/day |
| 월 비용, 730h 기준 | $18.98/month | $151.84/month | +$132.86/month |
| 배율 | 1x | 8x | 8배 |

다만, xLarge는 t3.small의 8배의 가격으로 백수인 제게 너무도 많은 돈이었습니다.

# 수평 확장

수직 확장을 통해 CPU scheduling pressure가 tail latency에 영향을 주고 있음을 확인할 수 있었습니다.  

그러나 t3.xlarge는 t3.small 대비 약 8배의 비용이 발생하므로, 개인 프로젝트 환경에서 지속적으로 운영하기에는 부담이 컸습니다.

또한 수직 확장은 단일 인스턴스의 성능을 높이는 방식이기 때문에, 인스턴스 장애가 발생하면 전체 서비스가 중단될 수 있다는 한계도 존재했습니다.

따라서 비용과 가용성을 함께 고려하여, 하나의 큰 인스턴스 대신 여러 개의 작은 인스턴스로 요청을 분산하는 수평 확장 구조를 검토하였습니다.

수평 확장을 위해서는 크게 두 가지 요소가 필요했습니다.

1. 여러 개의 애플리케이션 인스턴스
2. 요청을 분산할 로드밸런서

이에 따라 3개의 t3.small 인스턴스를 구성하고, ALB를 통해 요청을 분산하는 구조를 선택했습니다.

# 수평 확장 시 고려해야 할 점

다만 수평 확장은 단순히 인스턴스 수를 늘리는 것만으로 끝나지 않았습니다.  
애플리케이션 인스턴스가 여러 대가 되면서, 기존 단일 인스턴스 환경에서는 드러나지 않던 운영 문제가 발생할 수 있었습니다.

대표적으로 다음과 같은 문제가 있었습니다.

1. 각 인스턴스의 스케줄러가 동시에 실행되어 동일 이벤트를 병렬 처리할 수 있음

2. 배포 중 특정 인스턴스가 내려가면 진행 중인 요청이 끊길 수 있음

위와 같이 문제를 해결하였습니다.

# 문제 해결 성능 비교

| 항목 | 기존 small 단일 | 수직 확장 xLarge 단일 | 수평 확장 small 3대 | 해석 |
| --- | ---: | ---: | ---: | --- |
| 인스턴스 구성 | t3.small 1대 | t3.xlarge 1대 | t3.small 3대 + ALB | 수직 확장은 한 대의 성능 증가, 수평 확장은 요청 분산 구조 |
| 총 vCPU | 2 core | 4 core | 6 core | 수평 확장은 총 CPU 자원 기준으로 가장 큼 |
| 메모리 | 2 GiB | 16 GiB | 6 GiB | xLarge는 메모리 증가 폭이 크고, 수평 확장은 필요한 만큼 서버를 추가하는 방식 |
| CPU Utilization | 약 60~70% | 평시 약 35~40%, 초기 spike 약 75% | 각 인스턴스 약 25~30% | 수평 확장 후 인스턴스별 CPU 사용률이 낮고 안정적 |
| Max latency | 지속적으로 2s 이상, 일부 3s 이상 | 대부분 1.1~1.3s 수준 | Approval Max 1585.9ms | 수직/수평 확장 모두 기존 small 단일 대비 tail latency가 완화됨 |
| P99 latency | 대략 1~2s 구간 | 약 1.1~1.2s 수준 | Approval P99 1089.3ms | 수평 확장 후 승인 API의 상위 지연도 1.1초 내외로 안정화됨 |
| 비용 | 1배 | 약 8배 | 약 3배 + ALB 비용 | xLarge보다 수평 확장이 비용 대비 현실적 |
| 장애 내성 | 낮음 | 낮음 | 높음 | 수평 확장은 한 인스턴스 장애 시 나머지 인스턴스가 요청 처리 가능 |
| 결론 | CPU scheduling pressure 존재 | CPU headroom 확보 | 요청 분산으로 인스턴스별 CPU 부담 완화 | 수평 확장은 비용과 가용성을 함께 고려한 대안 |