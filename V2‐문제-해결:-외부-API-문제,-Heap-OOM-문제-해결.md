# 프로파일링: Async-Profiler를 이용한 Alloc 분석과 Heap-Dump

<img width="460" height="296" alt="image" src="https://github.com/user-attachments/assets/2b978c03-61d3-4ea0-ba51-b99c800c0d4e" />

Heap Dump 분석 결과, GC Root에서 도달 가능한 live object는 약 55.3MB였습니다.

가장 큰 retained object도 수 MB 수준이며, 특정 객체 하나가 힙 대부분을 점유하는 형태는 관측되지 않았습니다.

따라서 이 시점의 문제는 특정 객체 누수보다는 부하 구간의 객체 생성량 증가와 GC 전 garbage 누적으로 인한 allocation pressure 가능성이 더 크다고 판단하였습니다.

즉, 특정 객체의 크기보단, 어느 구간에서 객체가 많이 생성되는지를 알아야 했습니다.

때문에, Async-Profiler를 이용하여 어느 구간에서 객체를 많이 생성하고 있는지 분석하였습니다.

### Platform Thread: HTTP 처리 계열(약 13%)

1. Tomcat Acceptor, Poller: 기본 요청 응답 소켓 처리(약 6.4%)

2. HttpClient request, response: HttpClient 외부 API 요청 응답 처리(약 6.5%)

### Virtual Thread: 로그 메트릭 등 모니터링 처리 계열(약 11%)

1. prometheus: 메트릭 출력-히스토그램, guage 등(약 6%)

2. Logback: 로그 출력, 저장 등(약 4.7%)

### Virtual Thread: 비즈니스 처리 계열(약 74%)

크게 3가지로 2개의 트랜잭션 처리, 1개의 외부 API 호출 처리로 나뉘었습니다.

각각 약 22% 가량을 차지하였습니다.

### Transaction 처리 분석

1. createTransactionIfNecessary(2.5%): 트랜잭션 처리를 위한 객체 생성

2. proceedWithInvocation(13.91%): 실제 비즈니스 로직 수행

3. commitTransactionAfterReturning(5.17%): 트랜잭션 flush() 이후 commit 작업 밑 부가 작업

# 객체 생명 주기 단축: Minor GC 후 시점에 살아남는 객체를 최소화 합니다.



# 객체 생성 최소화: 객체 생성을 최소화하여, 힙 압박을 근본적으로 해결합니다.



# 객체 생성 제한: Back Pressure를 통한 동시 처리량을 제한하여, 서버 내 메모리 할당을 줄입니다.



# GC 알고리즘 변경: GC 알고리즘을 변경하여, 최적화 합니다.

