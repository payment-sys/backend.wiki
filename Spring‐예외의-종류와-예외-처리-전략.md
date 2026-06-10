# 예외의 종류

자바에서 버그는 Throwable로 나타내어 집니다. 

Throwable을 상속한 클래스로는 Error와 Exception이 있습니다.

Exception의 하위 클래스로는 RuntimeException이 있는데, 이 RuntimeException을 상속한 예외 여부에 따라 Unchecked와 Checked로 나뉩니다.

### Error

에러는 코드단에서 처리할 수 없는 버그를 의미합니다.

StackOverFlow, OOM 등이 Error에 해당합니다.

### Checked Exception

Checked는 Exception을 상속합니다.

Checked Exception은 try-catch를 강제합니다.

이 예외는 개발자에게 명확하게 처리해야함을 나타내고, 이를 처리하지 않을 시 컴파일러 에러가 발생할 수 있습니다.

### Unchecked Exception

Unchecked Exception은 Runtime Exception을 상속합니다.

이 예외는 컴파일러 에러는 발생시키지 않습니다.

# Unchecked와 Checked 발생 전략

초기 Unchecked와 Checked를 분리한 이유는 "Checked 시 해당 예외가 발생 가능하니 복구를 고려하라!"와 "Unchecked 시 해당 예외는 복구가 어려우니, 상위로 넘겨라!" 라는 의미를 포함하고 있었습니다.

하지만, Checked 예외는 아래와 같은 이유로 지양하게 되었습니다.

1. Spring의 계층 아키텍처로 예외를 처리하지 않아야 하는 계층에서는 그냥 예외를 상위로 던집니다. 이는 throws의 불필요한 증가로 코드가 더러워질 수 있었습니다.

2. 스프링 Transaction 시 Error와 Unchecked Exception만을 롤백 해줍니다.

3. 정의된 Checked 예외로는 예외가 너무 넓어 예외의 의미를 정확하게 파악하기 어려웠습니다.(ex: SQLException => 왜 이 예외가 DB에서 발생했는가? 파악 어려움)

때문에, 이러한 방식을 사용할 수 있습니다.

1. Checked 시 명확한 의미를 가진 Unchecked Exception으로 예외 전환

2. 후에 상위 객체에서 예외를 처리

이런 식으로 예외 처리 계층을 호출자로 제한하는 것이 아닌, 여러 계층으로 제한할 수 있습니다.

# 예외 처리 전략 3가지

예외를 처리 전략에는 예외 회피, 전환, 복구가 있습니다.

### 예외 회피

예외 처리를 직접 하지 않고, 호출 상위 객체로 던집니다.

```java
try {
    methodA()
} catch(Exception e) {
    log.warn("loglog");
    throw e;
}
```

### 예외 전환

예외를 다른 예외로 전환합니다.

예외는 Checked -> Unchecked로 전환할 수 있습니다.

이 예외 전환에서는 Cause 예외를 등록하는 것이 중요합니다.

만일, 전환 시 어떤 예외가 전환되었는지 알 수 없다면, stack trace 등 원인을 파악하기 어려워지기 떄문입니다.

```java
try{
    methodA();
} catch(Exception e) {
    throw new RuntimeException("for log", e);
}
```

### 예외 복구

예외를 복구하거나, 예외 시 정상적인 흐름으로 이어줍니다.