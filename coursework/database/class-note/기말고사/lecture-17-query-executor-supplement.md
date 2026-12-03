# Lecture 17: Query Executor — 보충 노트

```dataviewjs
await dv.view("02.Area/archive/coursework/_nav")
```

**다른 세션에게**: 이 파일은 따로 분리해둔 보충 노트임. lecture-17 수업노트는 이 파일을 신경 쓰지 말고 만들 것. (수정·병합하지 않음)

## 쿼리 요청부터 결과까지 *(p.2~11)*

```sql
SELECT sno FROM Supplies WHERE pno = 2;
```

### 내려가는 길: 요청이 점점 구체적으로 바뀜

```
SQL Client (사용자 쪽)
   "pno가 2인 sno 줘"
   ▼
① Query Parsing & Optimization
   "Supplies를 처음부터 읽고
    pno=2만 거르자" (계획)
   ▼
② Relational Operators
   Scan: "Supplies의 다음 행 줘"
   ▼
③ Files and Index Management
   "그 행은 Supplies 파일의
    0번 페이지에 있어. 0번 페이지 줘"
   ▼
④ Buffer Management
   "0번 페이지가 RAM에 있나?
    없네. 디스크에서 가져와"
   ▼
⑤ Disk Space Management
   "0번 페이지는 디스크의 여기야"
   ▼
디스크
```

### 올라오는 길: 데이터가 점점 쓸모 있게 바뀜

아래에서 위로 읽음

```
SQL Client: 20
   ▲
② pno≠2라 버리고 다음 행 요청
   (20,2) 통과 → 20
   ▲
③ 페이지에서 행을 꺼냄: (10,1)
   ▲
④ RAM에 올려둠
   ▲
⑤ 읽어서 페이지 하나를 넘김
   ▲
디스크: 바이트 덩어리
```

### 각 계층이 답하는 질문

| 계층 | 질문 |
|---|---|
| ① Parsing & Optimization | 어떤 순서와 방법으로 할까? |
| ② Relational Operators | 이 행을 통과시킬까? |
| ③ Files and Index | 그 행이 어느 페이지에 있지? |
| ④ Buffer | 그 페이지가 RAM에 있나? |
| ⑤ Disk Space | 그 페이지가 디스크 어디에 있지? |

- ①, ②는 Query Processor, ③~⑤는 Storage Manager
- 다음 행이 같은 페이지에 있으면 ④가 디스크에 가지 않고 RAM에서 바로 준다.
- ②는 페이지나 디스크를 모르고 "다음 행 줘"만 한다. (아래 계층의 추상화)

### Concurrency & Recovery *(p.10)*

```
③ Files and Index    ┐
④ Buffer             ├─ Concurrency Control
⑤ Disk Space         ┘  Recovery
```

- 한 층이 아니라 여러 계층에 걸치는(cross-cutting) 기능
- **Concurrency Control**: 여러 요청이 동시에 실행돼도 데이터가 꼬이지 않게 함
- **Recovery**: 장애가 나도 데이터를 올바른 상태로 되돌림

## Query Executor *(p.27~32)*

### SQL이 실행되기까지

```
SQL 문자열
  "SELECT sno FROM Supplies WHERE pno = 2"
  그냥 글자일 뿐

   │ Parser: 읽고 검사
   │ (Supplies 테이블, sno·pno 컬럼이 있나?)
   ▼
파스 트리: 문장을 부분별로 쪼갠 것(문장의 구조를 나타냄)
          query
            │
     ┌──────┼───────┐
  SELECT  FROM    WHERE
     │      │       │
    sno Supplies    =
                  ┌─┴─┐
                 pno  2

   │ Query Rewrite: view 풀어쓰기 등
   │ (이 쿼리는 view가 없어서 그대로)
   ▼
logical plan: 무엇을 할지
  Project(sno)
       │
  Select(pno=2)
       │
  Supplies

   │ Optimizer: 방법 선택
   ▼
physical plan: 어떻게 할지
  Project(sno)     on the fly
       │
  Select(pno=2)    on the fly
       │
  Supplies         file scan

   │ Executor: 객체를 만들어 실행
   ▼
결과
  20
```

- **on the fly**: 튜플이 지나갈 때 하나씩 바로 처리함
- **file scan**: 테이블 파일을 처음부터 읽음 (index를 쓰는 방법도 있음)
- Query Rewrite 예: view `NearbySupp`를 쓴 쿼리는 `Supplier` 테이블과 `WHERE scity='Seattle' AND sstate='WA'` 조건으로 풀어씀

- 연산자 class는 DBMS 안에 미리 짜여 있다. (SimpleDB는 Java)
- plan 트리의 노드 하나가 연산자 객체 하나가 된다.

### 연산자와 트리 연결

```sql
SELECT sno FROM Supplies WHERE pno = 2;
```

| SQL | 연산자 | 하는 일 |
|---|---|---|
| `FROM Supplies` | Scan | 행을 하나씩 꺼냄 |
| `WHERE pno = 2` | Select | 조건에 맞는 행만 통과 |
| `SELECT sno` | Project | 필요한 컬럼만 남김 |

- SQL의 `SELECT`는 Project, Select 연산자는 `WHERE`에 해당한다.
- 연결 = 객체를 만들 때 아래 객체를 넘겨 `child`에 저장하는 것

```python
scan = Scan(supplies)
select = Select(scan)        # select.child = scan
project = Project(select)    # project.child = select
```

### 트리 → 객체 → 연결 → 실행

```
① plan 트리를 만든다 (데이터일 뿐)

    Project(sno)
         │
    Select(pno=2)
         │
    Scan(Supplies)

         ▼

② 노드마다 객체를 만든다 (아래부터)

    scan    = Scan(supplies)
    select  = Select(scan)
    project = Project(select)

         ▼

③ 객체가 child로 연결된다

    [project]
        │ .child
        ▼
    [select]
        │ .child
        ▼
    [scan] ──▶ supplies = (10,1), (20,2)

         ▼

④ 맨 위에서 실행한다 (pull)

    executor
      │ next()          ▲ 20
      ▼                 │
    [project]  sno만 남김
      │ next()          ▲ (20,2)
      ▼                 │
    [select]   pno=2만 통과
      │ next()          ▲ (10,1) 버림 → 다시 next() → (20,2)
      ▼                 │
    [scan]     한 행씩 읽음
```

- ②는 위 객체가 아래 객체를 받아야 해서 아래부터 만든다.
- ④에서 `open()`을 먼저 한 번 부르고, `next()`를 `None`이 나올 때까지 반복한 뒤 `close()`한다.

### Iterator 인터페이스 (pull)

| 메서드 | 하는 일 | 반환값 |
|---|---|---|
| `open()` | 상태 초기화 (자식도 open) | 없음 |
| `next()` | 튜플 하나를 내줌 | 튜플, 더 없으면 `None` |
| `close()` | 상태 정리 | 없음 |

```python
class Select:
    def __init__(self, child):
        self.child = child

    def open(self):
        self.child.open()

    def next(self):
        while True:
            row = self.child.next()
            if row is None or row[1] == 2:    # pno == 2
                return row

    def close(self):
        self.child.close()
```

- 모든 연산자의 모양이 같아서, 위 연산자는 아래가 무엇인지 몰라도 된다.

### Pull vs Push

```
 Pull               Push

 Project  ← 시작    Project
   │ next()           ▲ consume()
   ▼                  │
 Select             Select
   │ next()           ▲ consume()
   ▼                  │
 Scan               Scan  ← 시작
```

- 화살표는 호출 방향이다. 데이터는 둘 다 아래에서 위로 흐른다.
- **Pull**: 위가 `next()`로 요청해서 받는다. 단순하며 SimpleDB가 쓰는 방식
- **Push**: 아래가 `consume()`으로 밀어 올린다. 많은 현대 DB가 쓰며, 분산 시스템에서 네트워크 호출이 줄어든다.
