# 문제 발생

160RPS의 테스트 도중 계속된 GC 압박으로 인하여, 테스트가 실패하였습니다.

이를 위하여, Async-Profiler를 통하여 객체 생성량을 확인해본 결과

약 5.7% 가량의 메모리를 차지하고 있었습니다.

해당 5.7%에서 5.4% 가량이 앱 내 매트릭 값을 Prometheus OutputFormat을 위한 문자열 포멧으로 변환하는 비용이었습니다.

<img width="877" height="83" alt="{3C18E4AE-DD44-4BB6-BD4C-0A3C4373A23C}" src="https://github.com/user-attachments/assets/9048ec60-895e-4bba-8b26-475e62c378d2" />

# 문제 해결

<img width="668" height="131" alt="{47675877-5179-4D85-9354-94BF0ABC21DE}" src="https://github.com/user-attachments/assets/24361dc6-8761-49d2-8202-6bed65ac8d09" />

프로메테우스는 Micrometer를 통해 수집된 Metric을 scrape해가기 위해 특정 Output Format으로 변환하는 작업이 필요합니다.

이때, Scrape는 요청/응답의 형식으로 이루어지는데, Actuator 엔드포인트를 통해 Scrape 가능한 모든 메트릭을 Output Format으로 변환합니다.

이 때문에, 노출되는 메트릭이 많아질수록, 변환 비용이 증가하게 됩니다.

이러한 이유로 두가지의 해결책이 있었습니다.

1. 필요한 메트릭만 변환

2. 필요한 메트릭만 수집

하지만, 위의 그림과 같이 메트릭이 수집이 되면, MeterRegistry에 저장이 됩니다.

때문에, Grafana에서 사용중인 메트릭을 제외한 나머지 메트릭을 꺼두는 방식이 메모리 효율면에서 더 낫다고 판단하였습니다.

```java
@Configuration
public class MeterConfig {
    @Bean
    public MeterFilter dashboardMetricsOnlyFilter() {
        return new MeterFilter() {
            @Override
            public MeterFilterReply accept(Meter.Id id) {
                return isDashboardMetric(id.getName()) ? MeterFilterReply.NEUTRAL : MeterFilterReply.DENY;
            }
        };
    }

    private static boolean isDashboardMetric(String name) {
        return name.equals("http.server.requests")
                || name.equals("http.server.requests.active")
                || name.equals("pay.api")
                || name.startsWith("hikaricp.connections")
                || name.equals("jvm.memory.used")
                || name.equals("jvm.memory.committed")
                || name.equals("jvm.gc.pause")
                || name.equals("jvm.threads.live")
                || name.equals("jvm.threads.peak")
                || name.equals("jvm.threads.daemon")
                || name.equals("process.cpu.usage")
                || name.equals("system.cpu.usage");
    }
}
```

위처럼 현재 그라파나에서 사용하고 있는 특정 메트릭만을 수집할 수 있도록 하였습니다.

# 결과 확인

평균 heap 사용량 80MB에서 70MB로 감소 약, 12% 가량의 heap 사용량이 감소하였습니다.

하지만, 그럼에도 여전히 Major GC로 인한 압박으로 테스트가 실패하였습니다.

다시 Async-profiler를 통해 살펴보니, prometheus Output Format Write를 위한 객체 할당 비율이 5.4%에서 4.6%로 1퍼센트 밖에 줄지 않음을 확인하였습니다.

그 중 3.9% 가량이 writeHistogram이었습니다.

<img width="830" height="26" alt="image" src="https://github.com/user-attachments/assets/a7cce16c-0f4f-467e-8911-f34667df1440" />

때문에, Histogram의 형태의 메트릭에서의 객체 할당을 줄이고자 하였습니다.

> MeterFilter 적용 후 평균 heap 사용량은 감소했지만, scrape 시점의 allocation hotspot은 여전히 Prometheus 포맷 직렬화 경로에 남아 있었습니다. 이는 전체 meter 수는 줄었지만, 남아 있는 histogram 계열 meter의 출력 비용이 여전히 크기 때문이라고 판단했습니다.


# 문제 분석

Histogram은 Time Series의 묶음을 나타냅니다.

Time Series는 구간 별 메트릭을 포함합니다.

또한, Time Series는 다른 메트릭들과 같이 Label을 가질 수 있습니다.

이는, Label이 여러 개일 경우 {Label1의 카디널리티 * Label2의 카디널리티 * ... }와 같이 제곱수로 메트릭이 늘어날 수 있음을 의미합니다. 

또한, Label이 제곱수로 늘어남에 따라 Time Series의 구한의 곱도 포함되어 {구간의 수 * Label1의 카디널리티 * Label2의 카디널리티 * ...}와 같이 늘어날 수 있습니다.

즉, Output Format으로 작성해야 하는 비용이 극단적으로 늘어날 수 있을 것이라 가정했습니다.

# 문제 해결

메트릭 카디널리티 곱 객체 생성 문제를 해결하기 위해, Bucket에 해당하는 메트릭을 일일이 하나 하나 조회해보았습니다.

### 1. http_server_requests_seconds_bucket

이 메트릭은 P99/P95 값을 계산하기 위해 사용되는 값이었습니다.

조합 | method | uri | status | outcome | error | exception | bucket 수 | series 수
-- | -- | -- | -- | -- | -- | -- | -- | --
1 | POST | /payments/approvals | 500 | SERVER_ERROR | IOException | IOException | 69 | 69
2 | POST | /payments/approvals | 200 | SUCCESS | IOException | IOException | 69 | 69
3 | POST | /payments/approvals | 500 | SERVER_ERROR | none | none | 69 | 69
4 | POST | /payments/approvals | 200 | SUCCESS | none | none | 69 | 69

총 276개의 TimeSeries 노출

### 2. http_server_requests_active_seconds_bucket

조합 | metric | method | uri | status | outcome | exception | bucket 수 | series 수
-- | -- | -- | -- | -- | -- | -- | -- | --
1 | http_server_requests_active_seconds_bucket | POST | UNKNOWN | 200 | SUCCESS | none | 29 | 29

총 29개의 TimeSeries 노출

```java
    @Override
    public DistributionStatisticConfig configure(Meter.Id id, DistributionStatisticConfig config) {
        if (id.getName().equals("http.server.requests")) {
            return DistributionStatisticConfig.builder()
                    .serviceLevelObjectives(
                            Duration.ofMillis(100).toNanos(),
                            Duration.ofMillis(300).toNanos(),
                            Duration.ofMillis(500).toNanos(),
                            Duration.ofSeconds(1).toNanos(),
                            Duration.ofSeconds(2).toNanos()
                    ).build().merge(config);
        }
        return config;
    }
```

위와 같이 SLO Bucket을 사용했습니다.

<img width="1089" height="27" alt="image" src="https://github.com/user-attachments/assets/ef7a15f7-158b-4f61-a272-8eb30d3c79e5" />

3.67%의 Histogram Output Format 변경 객체 생성량이 1.46% 가량으로 줄었습니다.

하지만, 이렇게 최적화를 했음에도 계속된 GC 압박은 여전하였습니다.