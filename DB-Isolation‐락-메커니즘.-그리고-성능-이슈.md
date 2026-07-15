# Isolation이란?

Isolation이란 트랜잭션의 4대 속성 ACID 중 I에 해당합니다. 이는 2개 이상의 트랜잭션 수행 시 각각을 침범할 수 없다는 것을 나타냅니다.

MySQL에서는 이 Isolation을 보장하기 위해, MVCC 등의 메커니즘을 사용합니다.

그리고 이러한 메커니즘을 사용하여 동시 실행 시 특정 결과 수준을 보장하기 위해 격리 수준을 정의합니다.

핵심은, "나의 트랜잭션 수행 과정/결과를 다른 트랜잭션이 어떻게 볼 수 있게 할까?" 입니다.

# 트랜잭션 기본 구조

트랜잭션은 기본적으로 `begin -> 쿼리 수행 -> commit/rollback` 의 순서를 갖습니다.

1. begin: 트랜잭션을 엽니다. DB 작업 수행의 기본 단위입니다.

2. 쿼리 수행: buffer pool에 페이지의 내용을 수정하거나 조회합니다. 이때, Buffer Pool의 페이지는 Dirty Page가 됩니다.

3. commit: 변경된 buffer pool 페이지의 변경 사항을 디스크로 영속화 합니다.

> 영속화란?
> - 기본적으로 영속화란 Redo Log와 Bin Log의 기록을 통해 파일에 데이터가 반영되는 상태를 표현합니다.
> - 장애 시 Redo Log와 Bin Log를 통해 Dirty Page로 만든 후 디스크 파일에 flush 합니다.
> - 기본 flush는 이미 수정된 Dirty Page를 디스크 파일에 flush 합니다.

# 격리 수준

격리 수준은 하나의 트랜잭션의 수행을 다른 트랜잭션에서 어디까지 보게 할 것인지를 정의하는 명세입니다.

격리 수준 | Dirty Read | Non-Repeatable Read | Phantom Read | 직렬화 이상·Write Skew | 특징
-- | -- | -- | -- | -- | --
READ UNCOMMITTED | 가능 | 가능 | 가능 | 가능 | 다른 트랜잭션의 미커밋 변경까지 볼 수 있음
READ COMMITTED | 방지 | 가능 | 가능 | 가능 | SQL 문장마다 새로 커밋된 데이터를 조회
REPEATABLE READ | 방지 | 방지 | 표준상 가능 | 가능 | 트랜잭션 동안 반복 조회 결과를 유지
SERIALIZABLE | 방지 | 방지 | 방지 | 방지 | 직렬 실행과 동일한 결과를 보장

