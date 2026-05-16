# 메모리 구조 기본

컴퓨터의 메모리 구조는 쓰레드 관점 공유 메모리인지를 판단하는 것이 중요합니다.

JVM의 메모리 구조는 아래와 같습니다.

<img width="500" height="480" alt="image" src="https://github.com/user-attachments/assets/e520e47b-b16c-4591-b246-953ddb22e331" />
<출처:https://inpa.tistory.com/entry/JAVA-%E2%98%95-JVM-%EB%82%B4%EB%B6%80-%EA%B5%AC%EC%A1%B0-%EB%A9%94%EB%AA%A8%EB%A6%AC-%EC%98%81%EC%97%AD-%EC%8B%AC%ED%99%94%ED%8E%B8>

## 스택

스택은 Stack Frame으로 메서드 실행 정보를 저장합니다.

Stack Frame은 메서드 실행 시 생성됩니다.

Stack Frame 내부에는 지역 변수가 저장될 수 있습니다.

중요한 점은 JAVA는 Pass-By-Value 즉, `메서드 끼리는 값을 항상 복사해서 전달`한다는 점입니다.

```
public class Main {
    public static void main(String[] args) {
        User user = new User("jiho", 25);

        change(user);
    }

    static void change(User user) {
        user = new User("other", 99);
    }
}
```

위와 같은 코드에서 main 메서드 Stack Frame의 User는 절대 new User("other", 99)로 변하지 않습니다.

때문에, 객체를 다룰 때 참조값을 복사하여, 해당 참조(객체)에 접근해 값을 바꿔야 합니다.

메서드가 끝났을 시 LIFO 구조인 스택에 의해 해당 Stack Frame은 삭제됩니다.

만약, 스택에 할당된 메모리를 초과한다면, `StackOverFlowError`가 발생합니다.

## 힙

객체는 헤더, 인스턴스 필드, 메서드들로 이루어집니다.

이때, 힙은 객체의 헤더(해시코드, GC 정보, 락 정보 등)와 인스턴스를 저장합니다.

힙의 객체는 생명주기가 Stack Frame처럼 뚜렷하지 않기 때문에, GC를 통해 객체를 삭제해줄 수 있습니다.

Heap에 객체가 많이 생겨 힙의 특정 구간이 가득 차려 하면, GC가 작동합니다.

GC는 더 이상 참조되지 않는 객체를 삭제하는 역할을 합니다.

이때, Stop-The-World를 통해 어플리케이션을 잠시 멈춥니다.

이로 인해, 성능 이슈가 발생할 수 있습니다.

또한, 힙의 객체는 생명주기가 명확하지 않기 때문에, OOM이 가장 많이 발생할 수 있습니다.

### RSS와 Committed, Used

`객체 또한 페이지`입니다.

RSS란, `객체를 페이지로써 물리 메모리에 얼마만큼 차지하고 있는가?`를 뜻합니다.

힙은 지표로써 크게 3가지로 관측할 수 있습니다.

`Used` : JVM 힙 내 객체 점유량(살아있음 + 아직 GC 수거 안됨)으로 논리적으로 나타내어집니다.

`Committed` : JVM이 확보한 OS 메모리의 공간을 나타냅니다.

`RSS` : OS 메모리에서 페이지로서 차지하고 있는 양

Used가 늘어난다고, RSS가 늘지 않습니다. 또한, Committed가 늘어난다고, RSS가 늘지 않습니다.

1. Committed는 그저 JVM이 확보했다고 정해 놓은 룰일 뿐이다.
-  실제, 메모리 점유량이 아닙니다. 그저, 얼마만큼 사용할 수 있고, 이는 오로지 JVM 힙의 영역이다를 표시할 뿐입니다.

2. 페이지는 Used의 객체 여럿을 담고 있기 때문에, 재사용될 수 있다.
- used 200 RSS 800 => used 600 RSS 800 과 같이 used가 늘었지만 RSS내부의 객체라 RSS는 그대로일 수 있습니다.

때문에, `OS OOM 등 메모리 관련 이슈를 확인하기 위해서는 RSS를 확인`해보아야 합니다.

## 메타 스페이스

Method Area의 핵심은 Metaspace입니다.

JAVA 코드를 실행하기 위해 JVM은 클래스의 구조를 알아야 합니다.

이때, 메타 스페이스는 클래스 정보를 저장합니다.

JAVA 파일이 컴파일되고, `.class` 바이트 코드 파일로 바뀔 시 해당 파일을 ClassLoader가 읽습니다.

이후, 클래스 로딩 과정을 거쳐 메타 스페이스에 클래스 메타데이터를 저장하게 됩니다.

### static

static 변수는 `클래스에 속한 멤버`입니다.

즉, 메타 스페이스에 저장됩니다.

```

class User {
    static int count = initCount();

    static {
        System.out.println("static block");
    }

    int age = initAge();

    User() {
        System.out.println("constructor");
    }

    static int initCount() {
        System.out.println("static field init");
        return 10;
    }

    int initAge() {
        System.out.println("instance field init");
        return 20;
    }
}
```

위와 같은 코드가 있을 시

main start -> static field init -> static block -> instance field init -> constructor -> main end

위와 같은 순서로 수행됩니다.

## Code Cache(native)

JAVA 소스 코드는 javac 컴파일 후 .class 바이트코드로 바뀌고 그걸 JVM이 실행합니다.

JVM이 실행할때, 인터프리터, JIT 컴파일러 방식 2가지로 실행될 수 있습니다.

만약, 자주 실행되는 코드가 있다면, JIT은 컴파일 후  네이티브 머신 코드를 생성해 Code Cache에 캐싱해둡니다.

만약, 특정 시점 특정 API의 고트래픽이 예상된다면, 워밍업을 통해 Code Cache에 미리 저장해둘 수 있습니다.

## Dir Buffer(native)

Heap 밖에서 사용하는 메모리입니다.

## Other Native Memory
