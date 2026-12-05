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

### 보충: 요청은 아래로, 데이터는 위로 *(19강 중 Q&A)*

```sql
SELECT sname FROM Suppliers WHERE sstate = 'WA';
```

**데이터는 아래에서 위로** 가지만, **요청(`next()` 호출)은 위에서 아래로** 간다.

```
결과를 받는 쪽
   │ "이름 하나 줘"              ▲ Kim
   ▼                             │
π (이름만 뽑음)
   │ "WA record 하나 줘"         ▲ (1, Kim, WA)
   ▼                             │
σ (WA인지 거름)
   │ "record 하나 줘"            ▲ (1, Kim, WA)
   ▼                             │
Scan (파일에서 꺼냄)
```

**결과를 받는 쪽**은 연산자가 아니라 **맨 위 연산자 π의 `next()`를 부르는 코드**(SQL을 실행한 프로그램, 화면에 결과를 찍는 부분)다. π만 알고, 한 번에 **한 개씩** 받는다. 각 층은 바로 아래만 믿고 부른다.

결과를 받는 쪽의 코드:

```python
while True:                       # 결과를 받는 쪽
    name = project_next()         # "결과 하나 줘"
    if name is None:
        break
    print(name)
```

| 호출 | 돌아오는 것 |
|---|---|
| 1번째 | Kim |
| 2번째 | Park |
| 3번째 | 더 없음 |

π도 같은 식으로 아래에 맡긴다. σ한테 "하나 줘" 하면 σ가 알아서 걸러서 주니, π는 받은 걸 이름만 남기면 끝이다.

#### 연산자별 코드 (원리만 남긴 의사코드)

각 함수는 **부르면 결과를 하나 돌려준다.**

```python
def scan_next():
    return 파일에서_다음_행()      # 없으면 None

def select_next():                 # σ sstate='WA'
    while True:
        row = scan_next()          # 아래에 "하나 줘"
        if row is None:            # 더 없으면
            return None            # 나도 없다고 알림
        if row.sstate == 'WA':     # WA면
            return row             # 위로 올림
                                   # 아니면 반복해서 다음 행

def project_next():                # π sname
    row = select_next()
    if row is None:
        return None
    return row.sname               # 이름만
```

- σ에 `while`이 있는 이유: 버리는 행이 나오면 빈손으로 돌아가지 말고 다음 걸 가져와야 한다. σ는 π에게 돌아가지 않고 Scan을 다시 부른다.
- π는 거르지 않으니 `while`이 없다.

| 함수 | 아래에서 받는 것 | 위로 주는 것 |
|---|---|---|
| `scan_next` | (파일) | 행 하나 (모든 열) |
| `select_next` | 행 하나 | **WA인** 행 하나 (모든 열) |
| `project_next` | WA인 행 하나 | **이름** |

행이 `(1, Kim, WA)`, `(2, Lee, CA)`, `(3, Park, WA)` 순서일 때:

| 호출 | 일어나는 일 | 결과 |
|---|---|---|
| 1번째 | Scan이 Kim 반환 → σ 통과 → π | Kim |
| 2번째 | Lee는 σ가 버리고 Scan 재호출 → Park 통과 → π | Park |
| 3번째 | Scan이 "더 없음" → σ, π도 "더 없음" | 끝 |

#### 단계별 추적

**첫 번째 요청**

| 순서 | 일어나는 일 |
|---|---|
| 1 | π가 σ에게 `next()` |
| 2 | σ가 Scan에게 `next()` |
| 3 | Scan이 Kim record를 σ에게 반환 |
| 4 | σ: WA 맞음 → π에게 반환 |
| 5 | π: 이름만 뽑아 **Kim** 출력 |

**두 번째 요청**

| 순서 | 일어나는 일 |
|---|---|
| 1 | π가 σ에게 `next()` |
| 2 | σ가 Scan에게 `next()` → Lee를 받음 |
| 3 | σ: CA라서 버림. **π에게 돌아가지 않고** Scan을 다시 부름 |
| 4 | Scan이 Park을 반환 |
| 5 | σ: WA 맞음 → π에게 반환 |
| 6 | π: **Park** 출력 |

**세 번째 요청**: Scan이 "더 없음"을 반환 → σ도 π도 "더 없음" → 끝.

π 입장에서는 Lee가 있었다는 것조차 모른다.

record 3개일 때 `next()` 3번은 record를 받아 오는 호출만 센 것이다. 끝을 `None`으로 알리는 이 의사코드에서는 Scan이 한 번 더 불린다. 실제 SimpleDB는 `hasNext()`로 남았는지 먼저 확인한다.

- **iterator 방식**: 위 연산자가 `next()`를 부를 때마다 아래에서 tuple이 **하나씩** 올라오는 실행 방식
- **on the fly**: 받은 tuple을 디스크에 모아 두지 않고 바로 처리해서 위로 넘기는 것. table이 100만 행이어도 연산자들 사이에 100만 행짜리 중간 결과를 만들지 않는다.

#### "WA인 행 전체"의 뜻, WHERE 유무

"행 전체"는 모든 행이 아니라 **행 하나의 모든 열**이다.

```
WA인 행 전체  =  (1, Kim, WA)      ← WA인 행 하나, 열은 안 자른 상태
π가 뗀 결과   =  Kim
```

| `project_next` 안에서 부르는 것 | 출력 | 해당하는 SQL |
|---|---|---|
| `select_next()` | Kim, Park | `SELECT sname FROM Suppliers WHERE sstate='WA'` |
| `scan_next()` | Kim, **Lee**, Park | `SELECT sname FROM Suppliers` |

```
WHERE 있음          WHERE 없음

π                   π
│                   │
σ                   Scan
│
Scan
```

π 코드는 행에서 이름을 떼는 일만 하니 어느 쪽이든 똑같고, **누구한테 "하나 줘"라고 하느냐**만 query plan에 따라 달라진다.

#### query마다 함수를 다시 짜야 하나

Q. `WHERE`가 없는 query라면 `project_next` 안의 `select_next()`를 `scan_next()`로 고쳐야 하나? 그러면 query마다 함수를 다르게 짜야 하나?
A. `WHERE`가 없으면 π가 Scan을 바로 부르는 게 맞다. 하지만 함수를 다시 짜지는 않는다. 위 코드는 아래 함수 이름을 박아 넣은 단순화이고, 실제로는 **누구한테 달라고 할지를 밖에서 넣어 준다.**

```python
def project_next(child, column):     # child: 아래 연산자, column: 남길 열
    row = child.next()
    if row is None:
        return None
    return row[column]

def select_next(child, condition):
    while True:
        row = child.next()
        if row is None:
            return None
        if condition(row):
            return row
```

```python
# SELECT sname FROM Suppliers WHERE sstate = 'WA'
plan = Project(Select(Scan(Suppliers), sstate == 'WA'), sname)

# SELECT sname FROM Suppliers
plan = Project(Scan(Suppliers), sname)
```

연산자는 미리 만들어진 블록이고, query가 오면 DBMS가 **어떻게 끼울지(query plan)**를 정한다.

레고 블록과 같다. query마다 하는 일은 함수 작성이 아니라 **조립**이다. 이게 가능한 이유는 모든 연산자가 **똑같은 모양**(`open()`, `next()`, `close()`, 즉 **iterator interface**)을 갖고 있기 때문이다. π는 아래가 σ든 Scan이든 `next()`를 부르면 행 하나가 나오니 구분할 필요가 없다.

Q. 쿼리 실행 전에는 operator의 부모자식 관계만 정하면 되는 건가?
A. 연결 관계에 더해 **각 연산자에 뭘 넣을지**까지 정한다.

| 정하는 것 | 예 |
|---|---|
| 부모-자식 관계 | π → σ → Scan |
| 각 연산자의 설정값 | Scan은 `Suppliers`, σ는 `sstate='WA'`, π는 `sname` |
| 같은 일을 하는 방법 중 선택 | join을 nested loop로 할지, hash join으로 할지 |

```
① plan 만들기: 트리 조립 + 설정값 + 방법 선택    (실행 전, 싼 트리를 고르는 건 optimizer)
② 실행: 맨 위 next()를 "더 없음"까지 반복        (실행)
```

#### 연산자 기호 (관계대수, 10~11강)

SQL이 "뭘 원하는지"라면, 이 기호들은 "**어떤 작업을 어떤 순서로 할지**"를 적는 표기다. `SELECT` 절은 π이고, `WHERE`가 σ다.

| 기호 | 이름 | 하는 일 | SQL |
|---|---|---|---|
| σ | selection | 조건에 맞는 **행**만 남김 | `WHERE` |
| π | projection | 원하는 **열**만 남김 | `SELECT` |
| ⋈ | join | 두 table에서 짝이 맞는 행을 붙임 | `JOIN` |
| × | cartesian product | 모든 행 조합 | `CROSS JOIN` |
| ∪ | union | 합집합 | `UNION` |
| ∩ | intersection | 교집합 | `INTERSECT` |
| − | difference | 차집합 | `EXCEPT` |
| γ | grouping, aggregation | 묶어서 집계 | `GROUP BY`, `SUM` 등 |
| τ | sort | 정렬 | `ORDER BY` |
| δ | duplicate elimination | 중복 제거 | `DISTINCT` |
| ρ | rename | 이름 바꾸기 | `AS` |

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
