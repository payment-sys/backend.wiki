# 배경

외부 API에서 문제가 생겨 지속된 Error를 반환할 때, 서버는 재시도나, 보정 처리를 합니다.

이때, 문제 상황은 대체로 정상적이지 않음으로 비교적 적은 빈도수를 가짐으로 생각됩니다.

때문에, 설계도 많은 트래픽을 요구하지 않는 로직으로 판단됩니다.

그럼에도, 외부 API에서 많은 문제가 발생한다면, 서버 또한 문제가 생길 위험이 있습니다.

예를 들어, 모든 외부 API 호출이 1초를 넘어 Timeout 직전까지 간다면, 그 시간동안 메모리 사용량이 급증합니다.

# 서킷 브레이커의 상태

### 1. CLOSED

서킷 브레이커가 열리지 않음을 의미합니다. 즉, 정상 상황입니다.

정상 상황이란 아래와 같습니다.

1. Sliding Window 알고리즘을 이용하여 최근 N개의 요청 결과를 봅니다.(Sliding Window 크기)
2. Sliding Window 크기에서 최소 N개의 요청이 들어오기 전까지는 요청 결과로 서킷 브레이커가 작동해야하는지 판단하지 않습니다.(최소 기록량)
3. 외부 API 호출 시 사용자가 정의한 예외 상태가 Sliding Window에 빠르게 쌓입니다.(사용자 정의 에러)
4. 만일, 일정 비율 이상 에러가 쌓인다면, OPEN 상태로 서킷 브레이커를 수행합니다.(서킷 브레이커 OPEN 전환 비율)

### 2. OPEN

서킷 브레이커가 외부 API 문제로 발동했음을 의미합니다.

OPEN 상태에서는 외부 API로 요청을 더 이상 보내지 않습니다.

들어오는 요청은 바로 fallback 처리 합니다.

### 3. HALF_OPEN

OPEN 이후 일부만 요청을 보내 잘 작동하는지 시험하는 상태를 의미합니다.

1. 서킷 브레이커 OPEN 특정 시간 이후 HALF-OPEN 상태로 변환합니다.(HALF-OPEN 전환 특정 시간)
2. 모든 요청을 보내지 않고, 일부만 시험합니다.(시험 요청 허용 갯수)
3. 결과가 좋을 시 CLOSED, 나쁠 시 OPEN 상태로 전환합니다.

# circuit breaker 설정법

위 상태에서 나타난 변수들을 모아봅니다.
1. Sliding Window 크기
2. 최소 기록량
3. 사용자 정의 에러
4. 서킷 브레이커 OPEN 전환 비율
5. HALF-OPEN 전환 특정 시간
6. 시험 요청 허용 갯수

# Circuit Breaker 적용

```
implementation 'io.github.resilience4j:resilience4j-circuitbreaker:2.3.0'
```

의존성 추가 후

```
    circuit-breaker:
      sliding-window-size: 50  //슬라이딩 윈도우 50개를 관찰
      minimum-number-of-calls: 20  //20개 이상 쌓였을 때부터 에러율 관측
      failure-rate-threshold: 50  //50%로 25개 이상이 슬라이딩 윈도우에 에러면 OPEN
      slow-call-rate-threshold: 70
      slow-call-duration-ms: 1500  //1.5초 이상 걸린 요청이 70% 이상일 시 OPEN
      wait-duration-in-open-state-ms: 10000  //OPEN 10초 후 HALF-OPEN
      permitted-number-of-calls-in-half-open-state: 5  //HALF-OPEN 시 5개의 요청
```

서킷 브레이커 설정 변수를 yml에 세팅합니다.

```
    circuit-breaker:
      sliding-window-size: 50
      minimum-number-of-calls: 20
      failure-rate-threshold: 50
      slow-call-rate-threshold: 70
      slow-call-duration-ms: 1500
      wait-duration-in-open-state-ms: 10000
      permitted-number-of-calls-in-half-open-state: 5
```

circuit-breaker config를 생성합니다.

```
    @Bean
    public CircuitBreaker tossPaymentConfirmCircuitBreaker(TossPaymentCircuitBreakerProperties properties) {
        CircuitBreakerConfig config = CircuitBreakerConfig.custom()
                .slidingWindowType(CircuitBreakerConfig.SlidingWindowType.COUNT_BASED)
                .slidingWindowSize(properties.slidingWindowSize())
                .minimumNumberOfCalls(properties.minimumNumberOfCalls())
                .failureRateThreshold(properties.failureRateThreshold())
                .slowCallRateThreshold(properties.slowCallRateThreshold())
                .slowCallDurationThreshold(Duration.ofMillis(properties.slowCallDurationMs()))
                .waitDurationInOpenState(Duration.ofMillis(properties.waitDurationInOpenStateMs()))
                .permittedNumberOfCallsInHalfOpenState(properties.permittedNumberOfCallsInHalfOpenState())
                .recordException(this::shouldRecordException)
                .recordResult(this::shouldRecordResult)
                .build();

        CircuitBreaker circuitBreaker = CircuitBreaker.of(CIRCUIT_BREAKER_NAME, config);
        circuitBreaker.getEventPublisher()
                .onStateTransition(event -> log.warn("toss payment circuit breaker 상태 변경. 현 상태 = {}",
                        event.getStateTransition()))
                .onCallNotPermitted(event -> log.warn("toss payment circuit breaker로 호출 실패. state = {}",
                        circuitBreaker.getState()));

        return circuitBreaker;
    }

    //슬라이딩 윈도우에서 에러로 볼 예외를 정의
    private boolean shouldRecordException(Throwable throwable) {
        return throwable instanceof ResourceAccessException || throwable instanceof RuntimeException;
    }

    //응답 결과를 보고 에러로 볼 예외를 정의
    private boolean shouldRecordResult(Object result) {
        if (!(result instanceof PaymentConfirmRes)) return false;
        if (result instanceof TossPaymentConfirmErrorRes errorRes) {
            Integer statusCode = errorRes.httpStatusCode();
            return statusCode != null && (statusCode == 429 || statusCode >= 500);
        }
        return false;
    }
```

적용 할 부분에 적용합니다.

```
Supplier<PaymentConfirmRes> approveSupplier = CircuitBreaker.decorateSupplier(
        tossPaymentConfirmCircuitBreaker,
        () -> exchangeApprove(paymentPayload)
);
```

데코레이터 패턴으로 호출해야 하는 함수를 감싼 후 수행합니다.

