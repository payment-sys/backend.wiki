# 아키텍처

<img width="836" height="414" alt="image" src="https://github.com/user-attachments/assets/130b00c6-2d86-4ee7-9bec-af0517eca804" />

관측을 위한 아키텍처는 위와 같습니다.

### 1. Payment Server

기술 | 선택 이유
-- | --
AWS EC2 t3.micro | 초기에는 작은 인스턴스로 시작하여 운영 비용을 최소화하고, 부하 테스트와 리소스 관측 결과를 바탕으로 추후 수직·수평 확장하기 위해 선택
Java 21 | 외부 API 호출과 같은 I/O 대기 작업을 가상 스레드로 처리하여, 적은 플랫폼 스레드로 많은 동시 요청을 처리하기 위해 선택
Spring Boot | 기존에 학습한 Java·Spring 기반 지식을 활용해 빠르게 애플리케이션을 구현하고, Actuator와 Micrometer를 통해 관측 데이터를 쉽게 노출하기 위해 선택
Grafana Alloy | 내장 Exporter와 다양한 수집 컴포넌트를 활용하여 메트릭, 로그, 트레이스를 통합 수집하고, Prometheus·Loki·Tempo 등의 저장소로 전달하기 위해 선택
OpenTelemetry Java Agent | 애플리케이션 코드를 직접 수정하지 않고도 HTTP 요청, DB 쿼리, 외부 API 호출 등의 구간을 자동 계측하고, 요청 처리 흐름과 구간별 지연 시간을 트레이스로 수집하기 위해 선택

### 2. Monitoring Server

기술 | 선택 이유
-- | --
Prometheus | Spring Boot Actuator, Micrometer 및 Exporter가 노출하는 시계열 메트릭을 저장하고, PromQL을 통해 처리량·지연 시간·CPU·메모리 등의 변화를 분석하기 위해 선택
Grafana Loki | 애플리케이션과 운영체제 로그를 저장하고, 메트릭으로 발견한 이상 시간대의 구체적인 예외와 실행 맥락을 확인하기 위해 선택
Grafana Tempo | OpenTelemetry Java Agent가 생성한 트레이스를 저장하고, 하나의 요청이 거친 처리 경로와 DB·외부 API 등 구간별 지연 시간을 파악하기 위해 선택
Grafana | Prometheus의 메트릭, Loki의 로그, Tempo의 트레이스를 하나의 대시보드에서 통합 조회하고, 신호 간 상관관계를 분석하기 위해 선택

# 관측 데이터 흐름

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

