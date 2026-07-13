# 관측 목표 정의

1. `요청 -> 네트워크 -> 서버 -> OS -> JVM(Process) -> App -> 외부 API -> DB`의 요청 흐름을 메트릭을 통해 병목 구간을 파악합니다.
2. 병목 구간 파악 후 해당 병목 구간의 어떤 행위가 병목을 일으켰는지 로그를 통해 파악합니다.
3. 만일, 로그만으로 파악하기 어려울 시 App 내부 요청의 흐름을 구체적으로 파악하기 위해 Trace를 확인합니다.

# 관측 대상과 관측 데이터 정의

관측 대상 | 관측 데이터 | 생성·노출 도구 | 수집·전송 도구 | 저장소
-- | -- | -- | -- | --
서비스 요청 | RPS, Throughput, 평균·P50·P95·P99·Max Latency, 에러율 | Spring Boot Actuator, Micrometer | Grafana Alloy가 메트릭 엔드포인트 Scrape 후 전송 | Prometheus
CPU | 전체 CPU 사용률, JVM CPU 사용률, CPU 모드별 사용률, Load Average, CPU Wait, Context Switch | Alloy Unix Exporter, Micrometer | Grafana Alloy | Prometheus
디스크 | Read·Write Throughput, IOPS, 사용률, Read·Write Latency | Alloy Unix Exporter | Grafana Alloy | Prometheus
메모리 | 사용률, Free, Cached, Buffer, Anonymous Memory, Swap 사용량 | Alloy Unix Exporter | Grafana Alloy | Prometheus
메모리 압박 | Memory Pressure, Page Fault, Major Page Fault, Reclaim, AllocStall, Swap In·Out | Alloy Unix Exporter | Grafana Alloy | Prometheus
네트워크·TCP | TCP 재전송, Timeout, RST, SYN 재전송, Listen Queue Drop, 송수신 오류·Drop | Alloy Unix Exporter | Grafana Alloy | Prometheus
파일 디스크립터 | 열린 파일 디스크립터 수 | Alloy Process Exporter | Grafana Alloy | Prometheus
JVM | Heap, Eden·Survivor·Old 영역, GC, JVM CPU, Thread, 프로세스 RSS·Swap | JVM, Spring Boot Actuator, Micrometer, Process Exporter | Grafana Alloy | Prometheus
DB Connection Pool | 사용 중·유휴·최대 Connection, Pending, Connection 획득·사용 시간 | HikariCP, Micrometer | Grafana Alloy | Prometheus
애플리케이션 로그 | API 요청·응답, 비즈니스 처리, 외부 API 실패, 예외 Stack Trace | Spring Boot, Logback | Grafana Alloy가 로그 파일을 Tailing하여 전송 | Loki
JVM 로그 | GC 로그, JVM 경고·오류, 애플리케이션 실행 상태 | JVM, Spring Boot | Grafana Alloy가 파일 또는 컨테이너 로그 수집 | Loki
OS·Kernel 로그 | OOM, 프로세스 종료, 디스크·네트워크 오류, 커널 이벤트 | Linux Kernel, systemd-journald | Grafana Alloy가 Journal 또는 로그 파일 수집 | Loki
트레이스 | 요청 처리 경로, Span별 처리 시간, DB·외부 API 호출 시간, 오류 구간 | OpenTelemetry Java Agent | Java Agent가 OTLP로 Alloy에 전달하고 Alloy가 전송 | Tempo

# 아키텍처

<img width="836" height="414" alt="image" src="https://github.com/user-attachments/assets/130b00c6-2d86-4ee7-9bec-af0517eca804" />

관측을 위한 아키텍처는 위와 같습니다.

1. Payment Server의 메트릭, 로그, 트레이스를 Alloy로 수집 후 각 데이터를 Monitoring Server로 Push합니다.

2. 각각의 데이터를 수집 저장합니다.
    - **Metric**: Micrometer와 Alloy의 내장 Exporter가 노출한 메트릭을 Alloy가 주기적으로 Scrape한 후, `remote_write`를 통해 Prometheus로 전송합니다.
    - **Log**: 애플리케이션이 파일에 출력한 로그를 Alloy가 Tailing 방식으로 수집하여 Loki로 전송합니다.
    - **Trace**: OpenTelemetry Java Agent가 애플리케이션을 자동 계측하여 Trace 데이터를 생성하고, OTLP 방식으로 Alloy에 전송합니다. Alloy는 이를 수집·가공한 후 Tempo로 전달합니다.

3. 그 후, Prometheus-Metric, Loki-Log, Tempo-Trace를 저장합니다.

3. 그라파나에서는 Prometheus, Loki, Tempo 각각을 Datasource로 등록합니다.

4. 그라파나에서 PromQL로 Prometheus의 시계열 데이터를 조회할 수 있습니다.

5. 또한, Log와 Trace도 조회하여 가져옵니다.

# 배포 방식

# 참고자료

Alloy를 사용한 Push 방식 : https://insight.infograb.net/blog/2025/11/12/promtail-eof-use-alloy/