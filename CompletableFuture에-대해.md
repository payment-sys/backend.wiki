# Future에 대해

Future는 미래에 완료될 결과를 표현하는 객체로 사용되었습니다.

<img width="700" height="500" alt="image" src="https://github.com/user-attachments/assets/06c0bce7-83c5-44c1-89dc-fbab7c945b3a" />

위처럼 Future는 `1. 작업 제출`과 `4. 결과 조회` 사이 Tomcat의 Worker를 Task를 수행하는 도중 다른 작업을 수행하기 위해 구현되었습니다.

하지만, 이 Future는 체이닝에 대해 유연하지 못한 구조를 갖고 있었습니다.

첫 번째로, Future 수행 이후, 계속해서 또 다른 작업을 이어하려면, Future 내부에서 Future를 호출하는 방식으로 코드를 작성해야 했습니다.

두번쨰로, 위의 복잡한 방식을 이용하지 않는다면, 외부에서 get()을 통한 블로킹 결과 반환 후 해당 결과로 다시 Future 작업을 수행해야 했습니다.

이러한 방식으로 인해 좀 더 체이닝 친화적인 방식의 `CompletableFuture`가 고안되었습니다.

# CompletableFuture

`CompletableFuture`는 아래의 API 구조를 갖고 있습니다.

```
then + 작업 형태 + 실행 방식
```

이름 | 받는 함수 | 이전 결과 사용 | 반환값 생성
-- | -- | -- | --
apply | Function<T, U> | O | O
accept | Consumer<T> | O | X
run | Runnable | X | X
compose | Function<T, CompletionStage<U\>> | O | Future 반환

<img width="700" height="500" alt="image" src="https://github.com/user-attachments/assets/f543c9b3-5ed3-465e-8b43-bf6ba5617444" />

# @Async vs CompletableFuture

