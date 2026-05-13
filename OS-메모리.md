# User Space와 Kernel Space

리눅스 운영체제는 크게 두 영역으로 나뉠 수 있다.

User Space: 일반 프로그램이 실행되는 공간이다.

Kernel Space: 리눅스 커널이 실행되는 공간이다.

일반적으로 프로세스(JVM - User Space)이 수행되다, 커널 모드 전환이 필요할 시 시스템 콜을 날려, 커널 모드로 전환한다. 이 커널 모드에서는 Kernel Space에 접근할 수 있는 권한이 있다.

# 물리 메모리와 가상 메모리

물리 메모리는 실제 RAM이다.

이러한 RAM에서 독립된 프로세스를 안전하게 분리하고, 효율적으로 사용하기 위해, 가상 메모리라는 개념을 도입한다.

# 페이징과 Page Fault

### 페이징

위에서 가상 메모리라는 개념을 도입했다.

리눅스에서 가상 메모리는 아래와 같은 순서로 바인딩된다.

Symbolic Address(링킹 로딩) -> Page(VPN + Offset) -> Page Table -> Frame(Physical Frame + Offset)

즉, 페이징을 통해, 물리적으로 랜덤하게 분포된 프로세스들을 User Process가 순차적으로 접근할 수 있듯이 만들어준다.

### Page Table

다단계 테이블

# Anonymous Memory와 File Backed Memory

```
watch -n 1 'grep -E "MemAvailable|AnonPages|Cached|SwapTotal|SwapFree|Dirty|Writeback" /proc/meminfo'
```

이 명령어를 통해 메모리의 구조를 볼 수 있다.

<img width="279" height="188" alt="{C0FADDC9-6FA1-46A2-831C-7CB37A928A81}" src="https://github.com/user-attachments/assets/fff320c3-c545-4a66-8696-29e48e7f34ef" />

```
1. AnonPages : 파일과 직접 연결되지 않은 메모리
- JVM 메모리, 런타임 데이터, malloc 메모리 등을 포함
- AnonPages 증가 시 JVM의 메모리 사용량이 증가함을 추측할 수 있음

2. File-backed Memory : 파일과 직접 연결된 메모리. 즉, 커널이 해당 페이지를 디스크의 어디에서 왔는지 알고 있음
- Cached: Page Cache
- Dirty: 메모리에서는 수정됐지만, 아직 디스크에 기록되지 않은 페이지
- writeback: 현재 디스크로 쓰는 중인 Page 양

3. Swap : 디스크-메모리 스왑 관련 페이지
- SwapTotal/SwapFree: 스왑
```

** mmap: 디스크의 파일과 메모리를 연결해 일부를 메모리에 올려 쓸 수 있도록 함

# Page Cache
   - buff/cache
   - Cached
   - MemAvailable
   - cache 회수

# Page Fault

Page Fault란 Page를 Page Table에서 찾을 수 없을 때, Page를 Table에 올리는 작업이다.

이는 Page를 메모리에 일부씩만 올려놓고 사용하기에 필요하다.

```
1. 아직 메모리에 올리지 않은 페이지 접근
2. mmap을 통해 메모리에 올라온 파일의 일부를 Page Table에 올림
3. fork된 2개의 프로세스 중 하나의 프로세스가 쓰기를 하면, 복사본을 만듦
4. Swap-In을 통해, 디스크로 밀려났던 데이터를 다시 메모리로
```

- Minor Page Fault: 디스크 I/O 없이 발생하는 Page Fault로 큰 병목이 아님
- Major Page Fault: 디스크 I/O가 필요한 Page Fault로 큰 병목이 될 수 있음

# Swap
   - swap in/out
   - swap 없음의 의미
   - anonymous memory 압박

# OOM
   - Java OOM
   - OS OOM Killer
   - Container OOMKilled

# JVM과 OS 메모리 연결
   - Heap
   - Metaspace
   - Direct Memory
   - Thread Stack
   - Code Cache
   - RSS와 JVM 메모리 차이

# OS 메모리 보기

<img width="802" height="80" alt="{3718899B-5DE3-4094-89B8-AF95EDCB0BA5}" src="https://github.com/user-attachments/assets/3dcae8ca-2edd-46f2-9ec4-21600fb63071" />

리눅스에서 `free -h` 명령어를 통해, 메모리의 상태를 볼 수 있다.

```
total : 전체 물리 메모리
used : 사용중인 메모리
free : 완전히 비어있는 메모리
buff/cache : 파일 캐시, 버퍼
available : 새 프로세스/기존 프로세스가 추가로 쓸 수 있다고 추정되는 메모리
swap : 스왑 영역
```




