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

