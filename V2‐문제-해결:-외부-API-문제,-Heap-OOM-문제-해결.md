# 프로파일링: Async-Profiler를 이용한 Alloc 분석과 Heap-Dump

<img width="460" height="296" alt="image" src="https://github.com/user-attachments/assets/2b978c03-61d3-4ea0-ba51-b99c800c0d4e" />

Heap Dump 분석 결과, GC Root에서 도달 가능한 live object는 약 55.3MB였습니다.

가장 큰 retained object도 수 MB 수준이며, 특정 객체 하나가 힙 대부분을 점유하는 형태는 관측되지 않았습니다.

따라서 이 시점의 문제는 특정 객체 누수보다는 부하 구간의 객체 생성량 증가와 GC 전 garbage 누적으로 인한 allocation pressure 가능성이 더 크다고 판단하였습니다.

즉, 특정 객체의 크기보단, 어느 구간에서 객체가 많이 생성되는지를 알아야 했습니다.

때문에, Async-Profiler를 이용하여 어느 구간에서 객체를 많이 생성하고 있는지 분석하였습니다.

# 객체 생명 주기 단축: Minor GC 후 시점에 살아남는 객체를 최소화 합니다.



# 객체 생성 최소화: 객체 생성을 최소화하여, 힙 압박을 근본적으로 해결합니다.



# 객체 생성 제한: Back Pressure를 통한 동시 처리량을 제한하여, 서버 내 메모리 할당을 줄입니다.



# GC 알고리즘 변경: GC 알고리즘을 변경하여, 최적화 합니다.

