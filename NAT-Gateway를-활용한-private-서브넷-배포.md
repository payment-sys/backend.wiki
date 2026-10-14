# NAT Gateway를 사용한 Private Subnet 배포

## 1. 목적

Private Subnet의 EC2는 Public IP가 없기 때문에 기본적으로 인터넷에 직접 접근할 수 없다.

하지만 배포 과정에서는 다음과 같은 outbound 통신이 필요할 수 있다.

```text
apt update
Docker image pull
GitHub / GHCR 접근
외부 패키지 다운로드
외부 API 호출
```

따라서 다음과 같은 구조로 구성한다.

```text
Private EC2
   ↓
Private Route Table
   ↓
NAT Gateway
   ↓
Internet Gateway
   ↓
Internet
```

NAT Gateway는 외부에서 Private EC2로 들어오기 위한 장치가 아니라,
Private EC2가 외부 인터넷으로 나가기 위한 장치이다.

---

## 2. NAT Gateway 생성

AWS Console에서 다음 경로로 생성한다.

```text
VPC
→ NAT Gateways
→ Create NAT Gateway
```

현재 구성은 여러 가용 영역을 사용하므로 Regional NAT Gateway를 사용한다.

```text
Availability mode : Regional
Connectivity type : Public
Elastic IP        : Automatic
VPC               : payment-perf-vpc
```

사용 중인 가용 영역:

```text
ap-northeast-2a
ap-northeast-2b
ap-northeast-2c
```

---

## 3. Private Route Table 수정

Private Subnet이 사용하는 Route Table에 default route를 추가한다.

```text
payment-private-rt
```

라우팅 테이블:

```text
Destination      Target
--------------------------------
10.0.0.0/16      local
0.0.0.0/0        NAT Gateway
```

`0.0.0.0/0`은 모든 IPv4 목적지를 의미한다.

단, VPC 내부 주소인 `10.0.0.0/16`이 더 구체적인 경로이므로
VPC 내부 통신은 NAT Gateway를 거치지 않는다.

예:

```text
10.0.101.10
→ 10.0.0.0/16
→ local

github.com
→ 0.0.0.0/0
→ NAT Gateway
```

---

## 4. Private Subnet과 Route Table 연결

Route Table에 NAT 경로를 추가한 것만으로는 충분하지 않다.

실제 EC2가 존재하는 Private Subnet이
해당 Route Table을 사용하도록 연결해야 한다.

예:

```text
ecommerce-private-a1
ecommerce-private-b1
ecommerce-private-c1
```

Kafka Subnet도 외부 접근이 필요한 경우 동일한 Route Table을 사용할 수 있다.

```text
kafka-private-a1
kafka-private-b1
kafka-private-c1
```

반면 DB Subnet은 인터넷 접근이 필요 없다면
NAT Gateway 경로를 주지 않는 것이 더 적절하다.

---

## 5. Public Route Table / Internet Gateway

Public NAT Gateway가 인터넷으로 나가기 위해서는
Internet Gateway와 연결된 경로가 필요하다.

Public Route Table:

```text
10.0.0.0/16 → local
0.0.0.0/0   → Internet Gateway
```

전체 흐름:

```text
Private EC2
   ↓
Private Route Table
   ↓
NAT Gateway
   ↓
Internet Gateway
   ↓
Internet
```

---

## 6. Private EC2에는 Public IP가 필요하지 않음

Private Subnet의 EC2는 다음처럼 구성할 수 있다.

```text
Public IP  : 없음
Private IP : 있음
```

예:

```text
10.0.101.118
```

인터넷 접근은 EC2의 Public IP가 아니라 NAT Gateway를 통해 수행한다.

```text
EC2
 ↓
NAT Gateway
 ↓
Internet
```

---

## 7. NAT 통신 테스트

Private EC2에서 다음과 같이 테스트할 수 있다.

```bash
sudo apt update
```

또는:

```bash
curl -4 https://ifconfig.me
```

정상적으로 외부 인터넷에 접근되면 NAT Gateway 경로가 정상적으로 연결된 것이다.

---

## 8. NAT 장애 시 확인 순서

다음과 같은 오류가 발생할 수 있다.

```text
Could not connect to security.ubuntu.com
connection timed out
Network is unreachable
```

이 경우 다음 순서로 확인한다.

```text
EC2가 어느 Subnet에 있는가?
        ↓
해당 Subnet은 어느 Route Table을 사용하는가?
        ↓
0.0.0.0/0 → NAT Gateway가 존재하는가?
        ↓
NAT Gateway 상태가 Available인가?
        ↓
Security Group outbound가 허용되어 있는가?
        ↓
NACL이 outbound / return traffic을 막고 있지 않은가?
```

---

## 9. Private EC2 접속은 NAT와 별개

NAT Gateway의 역할:

```text
Private EC2 → Internet
```

관리자가 Private EC2에 접속하는 경로는 별도로 구성한다.

이번 구성에서는 EC2 Instance Connect Endpoint를 사용한다.

```text
Developer
   ↓
EC2 Instance Connect Endpoint
   ↓
Private IP
   ↓
Private EC2
```

역할을 구분하면 다음과 같다.

```text
NAT Gateway
= Private EC2 outbound 통신

EC2 Instance Connect Endpoint
= 관리자의 Private EC2 접속
```

---

## 10. 배포 시 NAT Gateway 사용

Private EC2에서 Docker 이미지를 pull하는 경우:

```text
GitHub Actions
      ↓
Private EC2 접속
      ↓
docker pull
      ↓
Private Route Table
      ↓
NAT Gateway
      ↓
Internet Gateway
      ↓
GHCR
```

예:

```bash
docker pull ghcr.io/example/payment-backend:latest
```

Private EC2는 NAT Gateway를 통해 GHCR에 접근한다.

---

## 11. NAT Gateway 비용 절감

개인 프로젝트에서는 NAT Gateway 비용이 상대적으로 크기 때문에
배포 시에만 NAT Gateway를 사용하는 방식도 고려할 수 있다.

```text
배포 시작
   ↓
NAT Gateway 생성
   ↓
Private Route Table에
0.0.0.0/0 → NAT Gateway 추가
   ↓
Docker Pull / 패키지 다운로드
   ↓
배포 완료
   ↓
0.0.0.0/0 Route 제거
   ↓
NAT Gateway 삭제
```

이 과정은 AWS CLI와 GitHub Actions를 통해 자동화할 수 있다.

단, 애플리케이션 실행 중 외부 인터넷 접근이 필요한 경우에는
NAT Gateway를 삭제하면 안 된다.

예:

```text
Payment Server
   ↓
외부 PG API
```

이런 구조에서는 런타임에도 NAT Gateway가 필요하다.

---

## 최종 구조

```text
                    Internet
                        │
                 Internet Gateway
                        │
                  NAT Gateway
                        │
                Private Route Table
                 0.0.0.0/0 → NAT
                        │
          ┌─────────────┼─────────────┐
          │             │             │
      Private-a     Private-b     Private-c
          │             │             │
        EC2-A          EC2-B          EC2-C
```

관리 접속:

```text
Developer
   ↓
EC2 Instance Connect Endpoint
   ↓
Private EC2
```

핵심은 애플리케이션 서버를 Private Subnet에 격리하고,
필요한 outbound 인터넷 통신만 NAT Gateway를 통해 허용하는 것이다.