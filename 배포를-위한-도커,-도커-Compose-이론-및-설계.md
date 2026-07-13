# 컨테이너

컨테이너란, App Code와 라이브러리, 환경을 하나의 패키지로 묶어 `격리된 환경`에서 실행할 수 있도록 가상화 한 것입니다.

### 격리된 환경(중요)

물리적인 서버에서 각각의 프로세스는 Host OS 위에서 CPU, Memory, Disk, Network라는 리소스들을 공유/스위칭 되며 수행됩니다.

하지만, 컨테이너를 통하여 이러한 리소스들을 격리, 제한하여 사용할 수 있습니다.

이는, 하나의 서버, Host OS 위에서 각각의 프로세스들이 각각의 `논리적으로 격리`된 리소스들을 갖고 있음을 의미합니다.

즉, 물리적으로는 같으나, 가상화를 통하여 격리된 듯 한 리소스들을 사용합니다.

### 가상 머신 vs 컨테이너

가상 머신은 스스로의 Guest OS를 가집니다. 즉, Guest OS 자체 스케쥴링 알고리즘이 적용됩니다.

하지만, 근본은 Host OS 위에서 Guest OS들을 수행하는 CPU 또한 스케쥴링됩니다.

즉, Host OS가 VM에 물리 CPU를 할당하지 않을 시 실제로 Guest OS의 쓰레드는 수행될 수 없습니다.

```
Guest OS: 지금 Java 스레드를 실행하자
Hypervisor: 다른 VM이 CPU를 사용 중이므로 대기
```

위 처럼 작업 대기로 인한 CPU 낭비 시간이 발생할 수 있습니다.

또한, 각각의 Guest OS로 인해, 메모리 낭비가 발생할 수 있습니다.

> 컨테이너에서는 이 격리 가 상당히 중요합니다.

때문에, 이러한 낭비를 보완하고자 컨테이너를 사용할 수 있습니다.

# Linux의 Cgroup과 namespace

도커는 기본적으로 Linux의 cgroup과 namespace를 이용합니다.

### Cgroup-core

Linux 커널이 여러 프로세스와 쓰레드를 하나의 그룹으로 묶고, 해당 그룹이 사용하는 CPU, 메모리, 디스크, 프로세스 수 등의 자원을 측정하고 제한하는 기능입니다.

Cgroup은 트리의 형태로 프로세스와 쓰레드 묶음을 관리합니다.

```
root cgroup
├─ system.slice
│  ├─ ssh.service
│  ├─ docker.service
│  └─ docker-container-A.scope
│      └─ Java 프로세스
│
└─ user.slice
   └─ 사용자 프로세스
```

자식들의 제한은 부모의 제한을 넘을 수 없습니다.

```
부모 cgroup: 메모리 최대 2GB
├─ 자식 A: 최대 1GB
└─ 자식 B: 최대 1.5GB  => 자식 A + 자식 B = 2.5 GB   0.5GB 사용 불가
```

### Cgroup-Subsystem

트리로 관리되는 프로세스/스레드들의 리소스 사용량을 측정하고, 제한합니다.

1. CPU Control: 모든 Task의 CPU 실행 시간을 합산한 후, 남은 시간이 모두 소진 시 시간을 재충전할 때까지 프로세스의 CPU 할당을 멈추고 기다립니다. 특정 컨테이너가 CPU를 더 많이 사용할 수 있도록 우선순위를 설정할 수 있습니다.
2. Memory Control: 각 메모리 페이지를 그룹에 귀속한 후, High 제한값 초과 시 page reclaim을 통해 회수합니다. max 초과 시 특정 cgroup OOM을 발생시킵니다.
3. Disk Control: 읽기 쓰기 대역폭과 IOPS를 측정 제한합니다. 한도 초과 시 대기합니다.

### namespace

cgroup이 공유 자원 사용률을 측정 제한했다면, namespace는 컨테이너 별 자원을 격리합니다.

Network, Mount(file sys), IPC, User 권한, Cgroup, Time 등을 namespace 별 격리할 수 있습니다.

# Docker 격리

Docker는 애플리케이션과 실행에 필요한 환경을 하나의 이미지로 묶고, 이를 격리된 컨테이너 형태로 실행·배포하게 해주는 플랫폼입니다.

### Docker 컨테이너의 격리

컨테이너는 위에서 설명한 것과 같이 별도의 운영체제를 실행하지 않습니다.

즉, 리소스가 물리적으로 공유된다 할 수 있습니다.

이 물리적으로 공유되는 리소스를 컨테이너 별 격리 시킬 수 있습니다.

cgroup-core와 같이 도커의 컨테이너는 Main Process-Sub Process의 트리 구조로 관리됩니다.

대상 | 주요 Linux 기술 | 역할
-- | -- | --
Network | Network namespace | IP, 인터페이스, 라우팅, 포트 공간 분리
CPU | cgroup CPU controller | CPU 사용량, 우선순위, 코어 접근 통제
Memory | cgroup Memory controller | 메모리 상한, 회수, OOM 처리
Disk | Mount namespace, OverlayFS, Volume, I/O cgroup | 파일 시스템 분리, 영속성, 디스크 I/O 통제

### Network의 격리

도커는 컨테이너마다 독립된 네트워크 환경을 제공할 수 있습니다.

<img width="1236" height="924" alt="image" src="https://github.com/user-attachments/assets/c4db8c66-2e54-4452-88b2-ccf3445ee58d" />

위와 같이 내부에서 가상의 네트워크 통신을 하기 때문에, 도커 컨테이너에 Docker Network를 붙여줘야 합니다.

### CPU의 격리

목적 | 개념 | 설명
-- | --
최대 사용량 제한 | CPU quota, period | period 동안 quota 시간만큼의 CPU를 사용하는 것을 허가한다.
경쟁 시 우선순위 | CPU weight/share | .. |
특정 코어만 사용 | cpuset | .. |

하지만, 아래의 글처럼 CPU를 제한하는 일은 사용하지 않는것이 좋겠습니다.

<a href=https://home.robusta.dev/blog/stop-using-cpu-limits> cpu 제한 멈춰! </a>

### Memory의 격리

```
services:
  payment-backend:
    image: payment-backend
    mem_limit: 512m
    mem_reservation: 400m
```

위와 같은 설정으로 메모리를 제한할 수 있습니다.

트리 구조로 관리되는 cgroup이 메모리 사용량을 추적하여, 설정 값 이상 메모리를 사용한다면, 메모리를 제한합니다.

설정 | mem_reservation | mem_limit | 동작
-- | -- | -- | --
둘 다 없음 | 없음 | 없음 | 명시적 제한 없이 호스트 메모리 사용
Limit만 설정 | 없음 | 512MB | 512MB까지 사용, 초과 시 OOM 가능
Reservation만 설정 | 400MB | 없음 | 경합 시 400MB 아래로 회수하려 하지만 절대 상한 없음
Reservation < Limit | 400MB | 512MB | 정상적으로 512MB까지 사용 가능, 경합 시 400MB를 목표로 회수
Reservation = Limit | 512MB | 512MB | soft limit 구간이 없어 사실상 512MB hard limit만 의미 있음
Reservation > Limit | 600MB | 512MB | 잘못된 구성에 가까움. Hard limit 512MB가 먼저 적용되어 reservation은 의미 없음

### Disk의 격리

도커 컨테이너는 이미지를 컨테이너로 감쌈으로 생성됩니다.

이 이미지는 하나의 파일이 아닌, 여러개의 디렉토리를 모아 하나의 파일처럼 보여주는 `Union File System`을 기반으로 합니다.

도커 이미지는 Docker File에 명령어 집합을 정의함으로 생성됩니다.

```
FROM ubuntu:24.04
RUN apt-get update
RUN apt-get install -y nginx
COPY app.jar /app/app.jar
```

위와 같은 Docker File이 있을 때, 아래와 같이 Layer가 생성됩니다.

```
Layer 4: /app/app.jar 추가 => Image Layer
Layer 3: nginx 관련 파일 추가 => Image Layer
Layer 2: apt 패키지 목록 추가 => Image Layer
Layer 1: ubuntu:24.04 기본 파일 => Base Image Layer
```

<img width="1198" height="1313" alt="image" src="https://github.com/user-attachments/assets/8e79fbaa-1942-406e-ae21-3ea14556786f" />

즉, 위와 같이 Docker 파일 쓰기는 기존 이미지가 있었을 경우 Copy 이후 Copy된 파일에 씁니다.

이러한 비효율을 해결하기 위해 Volume을 사용할 수 있습니다.

Volume 사용을 고려할 시 고려해야할 점은 아래와 같습니다.

기준 | 이유
-- | --
이미지 레이어에 이미 존재하는 파일인가? | 기존 이미지 파일을 처음 수정하면 Writable Layer로 copy-up이 발생하기 때문이다.
기존 파일의 크기가 큰가? | 일부만 수정하더라도 최초 수정 시 파일 전체가 복사될 수 있어, 파일이 클수록 디스크 I/O와 지연이 커질 수 있기 때문이다.
파일 생성·수정·삭제가 빈번한가? | 잦은 파일 작업은 OverlayFS의 경로 탐색, inode 변경, 디렉터리 메타데이터 갱신, 삭제 표시인 whiteout 처리 비용을 증가시키기 때문이다.
컨테이너 삭제 후에도 보존해야 하는가? | Container Writable Layer는 컨테이너 삭제 시 함께 제거되므로, 영속성이 필요한 데이터는 Volume이나 외부 저장소에 저장해야 하기 때문이다.

# Docker Container 생명주기

단계 | 상태 | 진입 명령·원인 | 프로세스 상태 | Writable Layer | 다시 실행 가능 | 주요 특징
-- | -- | -- | -- | -- | -- | --
이미지 준비 | Image | docker pull, docker build | 없음 | 없음 | 해당 없음 | 컨테이너 생성의 기반이 되는 읽기 전용 레이어
컨테이너 생성 | Created | docker create | PID 1 실행 전 | 생성됨 | docker start | 환경 변수, 네트워크, 볼륨, 실행 명령 등이 설정됨
컨테이너 실행 | Running | docker start, docker run | PID 1 실행 중 | 유지·변경됨 | 실행 중 | PID 1이 살아 있는 동안 컨테이너도 실행 상태 유지
일시 정지 | Paused | docker pause | 프로세스 실행만 정지 | 유지됨 | docker unpause | 메모리와 프로세스 상태를 유지한 채 CPU 실행 중단
정상·비정상 종료 | Exited | docker stop, PID 1 종료, 오류, OOM Kill | 없음 | 유지됨 | docker start | 컨테이너는 남아 있으며 종료 코드와 로그 확인 가능
재시작 중 | Restarting | Restart Policy에 따른 자동 재시작 | 종료와 실행 반복 | 유지됨 | 자동 재실행 | 애플리케이션이 계속 실패하면 재시작 루프 발생
비정상 정리 상태 | Dead | Docker가 컨테이너 정리에 실패 | 일반적으로 없음 | 남아 있을 수 있음 | 상황에 따라 다름 | 파일 시스템이나 Docker Daemon 문제로 발생
컨테이너 삭제 | Removed | docker rm, docker rm -f | 없음 | 삭제됨 | 불가능 | 다시 사용하려면 이미지에서 새 컨테이너를 생성해야 함