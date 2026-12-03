# Lecture 17: Disk and Disk Space Management

```dataviewjs
await dv.view("02.Area/archive/coursework/_nav")
```

*Database Systems & its Applications — Disk and Disk Space Management (Part of Chapter 9)*

아래 `p.N`은 슬라이드 우측 하단에 인쇄된 쪽번호(= PDF 페이지 순서) 기준.
구성: **① DBMS 아키텍처(계층 구조) → ② Query Processor와 SimpleDB 실행 구조(Parser~Executor, iterator, Access Methods, Buffer Manager, HeapFile) → ③ 저장 매체와 저장 계층 → ④ 디스크 구조 → ⑤ 디스크 접근 시간 → ⑥ 디스크 용량·LBN·I/O 버스 → ⑦ Flash(SSD) → ⑧ 저장 트렌드 → ⑨ Disk Space Management(블록, 블록 배치, 블록 크기, 빈 블록 관리, 구현) → ⑩ 요약**

## 1. Big Picture: DBMS 아키텍처 *(p.2~11)*

### SQL Client *(p.3)*
- 지난 몇 강의: SQL
- 다음: **SQL 쿼리는 어떻게 실행되는가?**
- 구조: SQL Client → Database Management System → Database

### Query Parsing & Optimization *(p.4)*
- 목적: SQL을 **parse, check, verify** 하고, 효율적인 **관계형 쿼리 플랜(relational query plan)**으로 변환
- 예시 쿼리
```sql
SELECT S.sid, S.sname, R.bid
FROM Sailors R, Reserves R
WHERE S.sid = R.sid and S.age > 30
GROUP BY age
```

### Relational Operators *(p.5)*
- 목적: 레코드와 파일 위에서 동작하며 **dataflow를 실행**
- 예시 플랜: `Heap Scan Reserves`, `Indexed Scan Sailors` → `Indexed Join` → `GroupBy (Age)`

### Files and Index Management *(p.6)*
- 목적: 테이블과 레코드를 **논리적 파일 안의 페이지 묶음**으로 조직
- 예시 테이블 (SSN, Last Name, First Name, Age, Salary)

| SSN | Last Name | First Name | Age | Salary |
|---|---|---|---|---|
| 123 | Adams | Elmo | 31 | $400 |
| 443 | Grouch | Oscar | 32 | $300 |
| 244 | Oz | Bert | 55 | $140 |
| 134 | Sanders | Ernie | 55 | $400 |

### Buffer Management *(p.7)*
- 목적: **메모리에서 동작하는 것 같은 환상(illusion)**을 제공
- 디스크의 페이지(Page 1, 2, 3)를 RAM에 올려 놓고 상위 계층이 사용

### Disk Space Management *(p.8)*
- 목적: **페이지 요청을 하나 이상의 장치 위의 물리적 바이트로 변환**
- 디스크 위의 Block 1, 2, 3

### Architecture of a DBMS *(p.9)*
- 계층(layer)으로 조직됨: SQL Client → Query Parsing & Optimization → Relational Operators → Files and Index Management → Buffer Management → Disk Space Management → Database(디스크)
- **각 계층은 아래 계층을 추상화**한다
  - 복잡도 관리
  - 성능 가정(performance assumptions)
- 좋은 시스템 설계의 예

### Concurrency & Recovery *(p.10)*
- 저장소·메모리 관리와 관련된 **두 가지 횡단(cross-cutting) 이슈**
  - **Concurrency Control**
  - **Recovery**
- 여러 계층(Files and Index Management ~ Disk Space Management)에 걸쳐 있음

### Context *(p.11)*
- SQL Client ~ Query Parsing & Optimization 쪽은 **완료(Completed)**
- 이번에 방문할 곳: 가장 아래의 **Disk Space Management**

## 2. Query Processor와 SimpleDB 실행 구조 *(p.12~47)*

### DBMS Architecture: 구성 요소 채워 넣기 *(p.12~17)*
- **Query Processor** *(p.12~13)*: `Parser` → `Query Rewrite` → `Optimizer` → `Executor`
  - 이 부분의 구현을 앞으로 채워 넣는다("We will fill in implementation")
- **Storage Manager** *(p.14~15)*: `Access Methods`, `Buffer Manager`, `Lock Manager`, `Log Manager`
  - 이 부분의 구현도 채워 넣는다
- **Process Manager** *(p.16)*: `Admission Control`, `Connection Mgr`
- **Shared Utilities** *(p.17)*: `Memory Mgr`, `Disk Space Mgr`, `Replication Services`, `Admin Utilities`
- 출처: [Anatomy of a Db System. J. Hellerstein & M. Stonebraker. Red Book. 4ed.]

```
 Process Manager      Query Processor       Shared Utilities
 ┌───────────────┐   ┌───────────────┐    ┌────────────────────┐
 │Admission Ctrl │   │ Parser        │    │ Memory Mgr         │
 │Connection Mgr │   │ Query Rewrite │    │ Disk Space Mgr     │
 └───────────────┘   │ Optimizer     │    │ Replication Svcs   │
                     │ Executor      │    │ Admin Utilities    │
                     └───────────────┘    └────────────────────┘
                      Storage Manager
                     ┌─────────────────────────────────┐
                     │ Access Methods | Buffer Manager │
                     │ Lock Manager   | Log Manager    │
                     └─────────────────────────────────┘
```

### Query Processor *(p.18~26)*

#### Example Database Schema *(p.19)*
- `Supplier(sno, sname, scity, sstate)`
- `Part(pno, pname, psize, pcolor)`
- `Supplies(sno, pno, price)`
- **View = Derived Table**: 시애틀의 공급자들
```sql
CREATE VIEW NearbySupp AS
SELECT sno, sname
FROM Supplier
WHERE scity='Seattle' AND sstate='WA'
```

#### Example Query *(p.20)*
- "부품 번호 2를 공급하는 시애틀의 모든 공급자 이름을 찾아라"
```sql
SELECT sname
FROM NearbySupp
WHERE sno IN ( SELECT sno
               FROM Supplies
               WHERE pno = 2 )
```

#### Step 1~2: Parser, Query Rewrite *(p.21)*
- **Step 1: Parser**
  - 쿼리를 **내부 형식(internal format)**으로 파싱
  - **catalog**를 이용해 각종 검사 수행
- **Step 2: Query rewrite**
  - **View rewriting, flattening** 등

#### Rewritten Version of Our Query *(p.22)*
- 원래 쿼리 (p.20과 동일): `NearbySupp` 뷰 + `IN` 서브쿼리
- 재작성된 쿼리 — **`NearbySupp` 뷰를 펼치고(expanding) 서브쿼리를 조인으로 평탄화**
```sql
SELECT S.sname
FROM Supplier S, Supplies U
WHERE S.scity='Seattle' AND S.sstate='WA'
  AND S.sno = U.sno
  AND U.pno = 2;
```

#### Step 3~4: Optimizer, Executor *(p.23)*
- **Step 3: Optimizer**
  - 쿼리를 실행할 **효율적인 쿼리 플랜**을 찾음
  - 쿼리 플랜은
    - **Logical**: 확장된 관계대수 트리(extended relational algebra tree)
    - **Physical**: 각 노드에 추가 주석(annotation)이 달린 것
      - 각 릴레이션에 사용할 **access method**
      - 각 관계 연산자에 사용할 **구현(implementation)**
- **Step 4: Executor**
  - physical plan을 **실제로 실행**

#### Logical Query Plan *(p.24)*
- 재작성된 쿼리(p.22)의 논리 플랜
```
            π sname
               │
   σ scity='Seattle' ∧ sstate='WA' ∧ pno=2
               │
           ⋈ sno = sno
          ╱          ╲
     Supplier      Supplies
```

#### Physical Query Plan *(p.25~26)*
- 논리 플랜 + **추가 주석** *(p.25)*
- 각 연산자에 대한 **구현 선택**
- 각 릴레이션에 대한 **access path 선택**
  - 트리의 맨 아래 = **디스크에서 읽기**
  - **file scan**을 쓸지 **index**를 쓸지
- 예시 *(p.26)*
```
 (On the fly)            π sname
                            │
 (On the fly)   σ scity='Seattle' ∧ sstate='WA' ∧ pno=2
                            │
 (Nested loop)          ⋈ sno = sno
                       ╱          ╲
                 Suppliers       Supplies
                (File scan)     (File scan)
```
- **"on the fly"**: 튜플이 연산자를 통과하면서 **하나씩(one-by-one) 처리**된다는 뜻

### Query Executor *(p.27~32)*

#### Tuples in SimpleDB *(p.28)*
- `Tuple.java`는 SimpleDB에서 **행(row) 객체**를 나타냄
- **행이 데이터베이스를 통과하며 전달되는 객체**
- 관계대수(RA)를 행에 대한 일련의 변환으로 개념화하듯, 데이터베이스도 그렇게 동작한다

#### Push vs Pull based execution *(p.29)*
- **Pull**: (1) "튜플 하나 줄래?" (2) "여기 튜플"
- **Push**: (1) "여기 튜플"
- 많은 현대 DB는 연산자에 **push 기반 인터페이스**를 구현
  - **분산 시스템**에 좋음 — 네트워크 호출 횟수가 적어짐
- SimpleDB는 **pull 기반 연산자**를 구현 — 더 단순하고, 모두 **한 머신에서** 실행되므로

#### Iterator Interface *(p.30)*
- 각 연산자는 `OpIterator.java`를 구현
- `open()`
  - 연산자 상태 초기화
  - selection predicate 같은 파라미터 설정
- `next()`
  - **Tuple을 반환!**
  - 연산자가 자기 입력(input)에 대해 **재귀적으로 `next()` 호출**
  - 처리를 수행하고 출력 튜플을 생성
- `close()`: 상태 정리(clean-up)
- 연산자는 쿼리 플랜에서 **자식 연산자에 대한 참조**도 가짐 → `child.open()`, `child.next()` 등을 호출할 수 있음

#### Query Execution: open() / next() 흐름 *(p.31~32)*
- **open()** *(p.31)*: 쿼리 실행기(query executor)가 최상단 `π`의 `open()` 호출 → 각 연산자가 아래 연산자의 `open()`을 차례로 호출(called by above operator) → 맨 아래 `Suppliers`, `Supplies`(File scan)까지 `open()`
- **next()** *(p.32)*: 위에서부터 `next()`를 호출하면 아래로 `next()`가 전파되고, 튜플이 아래에서 위로 올라옴 → **pull-based execution**

### Access Methods와 Buffer Manager *(p.33~37)*

#### 계층별 역할 *(p.33)*
- 계층: Query Processor(연산자: Sequential Scan 등) → Access Methods(HeapFile 등) → Buffer Manager → Disk Space Mgr → Data on disk (Buffer Manager·Disk Space Mgr는 Storage Manager)
- **Operators**: 데이터를 처리
- **Access methods**: 원하는 레코드 부분집합에 빠르게 접근할 수 있도록 데이터를 조직
- **Buffer manager**: 데이터를 메모리에 캐시. 필요할 때 디스크에서 읽고/디스크에 씀
- **Disk-space manager**: 파일/access method를 위해 디스크 공간을 할당

#### Disk Storage *(p.34)*
- **read 연산 한 번에 1 블록만** 읽을 수 있음
  - 보통 **512B ~ 4kB**
- 한 블록에는 몇 개의 튜플이 들어 있음 (예: `444 Ryan G20`, `344 Ryan 134`, `544 Dan 134`)
- (Cool Youtube visualization 링크)
- **순차 디스크 읽기가 랜덤 읽기보다 빠름**
  - 비용: **~1-2% 랜덤 스캔 = 전체 순차 스캔**

#### Access Methods *(p.35)*
- DBMS는 데이터를 **pages**로 쪼개서 디스크에 저장
  - **page 크기 = 디스크 블록 크기**
  - **page = 디스크 I/O의 단위**
- Buffer manager가 이 페이지들을 메모리에 캐시
- Access methods가 하는 일
  - 페이지들을 **DB files**라는 묶음(collection)으로 조직
  - **페이지 안의 데이터**를 조직
  - 연산자가 이 파일들의 데이터에 접근할 수 있는 **API 제공**
- Discussion
  - OS 파일 vs DBMS 파일
  - OS buffer manager vs DBMS buffer manager

#### Buffer Manager (SimpleDB의 BufferPool) *(p.36~37)*
- 구조 *(p.36)*
  - 상위 코드(Access methods)로부터 **페이지 요청**을 받음
  - Main memory의 **Buffer pool**은 frame들로 구성: 디스크 페이지가 올라간 frame / **Free frame**
  - 디스크는 **블록들의 모음**, **1 page = 1 disk block**
- 역할 *(p.37)*
  - 페이지를 가져와(bring in) **캐시**
  - **Eviction policies**
    - Random page (SimpleDB에선 괜찮음)
    - **Least-recently used (LRU)**
    - **"clock" 알고리즘** (교재 참고)
  - 어떤 페이지가 **dirty**인지 추적
    - **dirty page**: 디스크에 반영되지 않은 변경이 있는 페이지
    - 구현: 각 페이지에 **dirty bit**

### Query Execution In SimpleDB *(p.38~46)*

#### 플랜 맨 아래의 SeqScan *(p.38~39)*
- 다시 physical plan *(p.38)*: 최상단부터 `next()`가 내려가 맨 아래 File scan까지 전파
- 맨 아래 연산자 **SeqScan** *(p.39)*
  - SeqScan도 `open()`/`next()` 제공
  - SimpleDB에서 SeqScan은 **Catalog에서 HeapFile을 찾을 수 있음**
- **Heap File Access Method**
  - iterator 인터페이스 제공: `open()`, `next()`, `close()`
  - **디스크에서 페이지를 read/write하는 법을 앎**
  - 하지만 **Heap File이 디스크에서 직접 데이터를 읽으면, Buffer Pool에 캐시되지 않는다!**

#### SeqScan → HeapFile 반복 *(p.40~43)*
- SeqScan이 `hf.next()` 호출 → HeapFile for R가 iterator(`open()`, `next()`, `close()`)로 **Page 1 안의 튜플을 하나씩** 넘겨줌 (p.40~42: 커서가 Page 1의 튜플을 따라 내려감)
- HeapFile 아래에는 **Data on disk: OS Files**
- Page 1 끝에 도달하면("End?") *(p.43)* → 다음 페이지를 **디스크에서 read**해야 함 (Read/write pages from disk)

#### Buffer Pool을 통한 페이지 읽기 *(p.44~45)*
- 페이지 끝에 도달하면 HeapFile이 **`bp.getPage()`**로 Buffer Pool Manager에 페이지 요청 *(p.44)*
- 캐시에 없으면 Buffer Pool Manager가 **`hf.readPage()`**를 호출해 HeapFile이 디스크(OS Files)에서 실제로 페이지를 읽음
- **데이터베이스 전체가 Buffer Pool의 단일 캐시를 공유** — HeapFile for S, HeapFile for T, …, HeapFile for N (다른 릴레이션들의 heap file)도 같은 Buffer Pool 사용
- 그 결과 **Page 2**가 올라와 다시 튜플 반복 *(p.45)*

#### HeapFile In SimpleDB *(p.46)*
- 데이터는 디스크의 **OS 파일**에 저장됨. `HeapFile` 클래스는 그 내용을 **"decode"하는 법**을 앎
- Control flow
  1. SeqScan이 HeapFile access method의 `iterate` 같은 메서드 호출
  2. 반복 중 HeapFile 객체가 **`BufferManager.getPage()`**를 호출해 필요한 페이지가 메모리에 로드되도록 보장
  3. BufferManager가 **`HeapFile.readPage()`/`writePage()`**를 호출해 실제로 페이지를 read/write

```
SeqScan ──iterate/next()──▶ HeapFile ──getPage()──▶ BufferManager
                               ▲                         │
                               └──readPage()/writePage()─┘
                               │
                          OS File (disk)
```

## 3. Storage Media *(p.48~52)*

### Disks *(p.49)*
- 대부분의 DB 시스템은 원래 **자기 디스크(magnetic disk)**용으로 설계됨
  - 디스크는 **기계적 시대착오물(mechanical anachronism)**!
  - 이때 생긴 설계 아이디어들이 SSD를 쓸 때도 그대로 적용됨
- 큰 함의(Major implications)
  - **"pointer deref"가 없다**. 대신 API를 쓴다:
    - **READ**: 데이터 "page"를 디스크 → RAM으로 전송
    - **WRITE**: 데이터 "page"를 RAM → 디스크로 전송
  - 두 API 호출 모두 **매우 매우 느리다!** → 신중하게 계획해야 함
  - 명시적 API는 좋은 점도 있다: C에서 보는 종류의 **포인터 오류를 최소화**

### Economics *(p.50)*
- 2018년 NewEgg에서 $1000으로 살 수 있는 양
  - Mag Disk: **~40TB**
  - SSD: **~2.3TB**
  - RAM: **80GB**
- 그래프: TB/$1000 — Hard Drive ≫ SSD ≫ RAM

### Storage Hierarchy *(p.51)*
- 위(작고 빠름) → 아래(크고 느림)
  - Registers
  - L1 Cache
  - L2 Cache
  - **RAM**: 현재 사용 중인 데이터
  - **SSD**: 배치(deployment)에 따라 다름
  - **Disk**: 데이터베이스와 백업/로그, 2차·3차 저장소(secondary & tertiary storage)

### Storage Latencies *(p.52)*
| 계층 | 지연 |
|---|---|
| L1 cache reference | 0.5 ns |
| L2 cache reference | 7.0 ns |
| Main memory reference | 100.0 ns |
| SSD: 1MB 순차 읽기 | 1,000,000.0 ns (= 1 ms) |
| Disk: 1MB 순차 읽기 | 20,000,000.0 ns (= 20 ms) |

## 4. 디스크 구조 *(p.53~67)*

### Components of a Disk *(p.53~58)*
- **Platter**가 회전한다 (예: 15000 rpm) — 중심축은 **Spindle**
- **Arm assembly**가 안팎으로 움직여 **disk head**를 원하는 **track** 위에 위치시킴 *(p.53~55)*
  - head들 아래에 있는 track들이 모여 **"cylinder"**를 이룸
- **한 번에 하나의 head만** 읽기/쓰기 수행 *(p.57)*
- **Block/page 크기는 (고정된) sector 크기의 배수** *(p.58)*

### What's Inside A Disk Drive? *(p.59)*
- 구성품: Spindle, Arm, Platters, Actuator, Electronics, SCSI connector (Seagate 이미지)

### Disk Electronics *(p.60)*
- **작은 컴퓨터와 같다** — 프로세서, 메모리, 네트워크 인터페이스
  - 디스크 연결부
  - 제어 프로세서(Control processor)
  - 캐시 메모리
  - Control ASIC
  - 모터 연결부

### Seagate Barracuda XT 3TB Specs (ST33000651AS) *(p.61)*
- Interface: SATA 6Gb/s
- Max Sustained Data Rate: 149MB/s
- Cache: 64MB
- Average Latency: 4.16 ms
- Spindle Speed: 7200 RPM
- Heads/Disks: 10/5
- Bytes per Sector: 512
- Load/Unload Cycles: 300K
- Nonrecoverable Read Errors per Bits Read, Max: 1 per 10^14
- Annualized Failure Rate (AFR): 0.34%
- Mean Time Between Failures: 750,000 시간
- Limited Warranty: 5년
- 전력: Startup Current +12 Peak (A, ±10%) 2.0W, Standby 0.55W, Operating Average 9.23W, Idle 7.37W
- 3.5" form factor

### Disk "Geometry" *(p.62)*
- 디스크는 **platter**들로 구성되고, 각 platter는 **두 개의 surface**를 가짐
- 각 surface는 **track**이라는 동심원(concentric rings)으로 조직
- 각 track은 **gap**으로 구분된 **sector**들로 구성

### Multiple-Platter View *(p.63)*
- **정렬된(aligned) track들이 cylinder를 이룬다** (cylinder k)
- 예: platter 0~2 → surface 0~5

### Disk Structure *(p.64)*
- Read/Write Head, Arm, Platter(Upper/Lower Surface), Cylinder, Track, Sector, Actuator

### Disk Operation *(p.65~66)*
- Single-Platter View *(p.65)*
  - 디스크 surface는 **고정된 회전 속도**로 돈다
  - read/write head는 arm 끝에 붙어 있고, **얇은 공기 쿠션** 위로 surface 위를 떠서 날아다님
  - arm이 **반지름 방향(radially)**으로 움직여 head를 어떤 track 위에든 위치시킬 수 있음
- Multi-Platter View *(p.66)*
  - read/write head들은 **함께(in unison)** cylinder에서 cylinder로 이동

### Top view of single platter *(p.67)*
- Surface는 track으로 조직되고, track은 sector로 나뉨

## 5. 디스크 접근 과정과 접근 시간 *(p.68~79)*

### Disk Access 애니메이션 *(p.68~76)*
1. head가 어떤 track 위에 위치 *(p.68)*
2. 회전은 반시계 방향 *(p.69)*
3. 파란(blue) sector를 읽으려는 참 *(p.70)*
4. blue sector 읽기 완료 *(p.71)*
5. 다음으로 빨간(red) 요청이 스케줄됨 *(p.72)*
6. **Seek**: red의 track으로 이동 *(p.73)*
7. **Rotational latency**: red sector가 돌아올 때까지 대기 *(p.74)*
8. red 읽기 완료 *(p.75)*
- **Service Time 구성요소** *(p.76)*: **Seek + Rotational Latency + Data Transfer**

### Accessing a Disk Page *(p.77)*
- 디스크 블록 하나 접근(read/write) 시간:
  - **seek time** (arm을 움직여 head를 track에 위치): 평균 **~2-3 ms**
  - **rotational delay** (블록이 head 아래로 회전해 올 때까지 대기): **~0-4 ms** (15000 RPM)
  - **transfer time** (실제 surface와 데이터 주고받기): 64KB 페이지당 **~0.25 ms**
- **I/O 비용을 낮추는 핵심: seek/rotational delay를 줄이는 것**

### Disk Access Time *(p.78)*
- 특정 sector 접근 평균 시간 근사:
  - **T_access = T_avg seek + T_avg rotation + T_avg transfer**
- **Seek time (T_avg seek)**
  - 목표 sector를 포함하는 cylinder 위로 head를 위치시키는 시간
  - 일반적으로 3-5 ms
- **Rotational latency (T_avg rotation)**
  - 목표 sector의 첫 비트가 r/w head 아래를 지나갈 때까지 기다리는 시간
  - T_avg rotation = 1/2 × 1/RPM × 60 sec/1 min
  - 예: 10,000 RPM 디스크 → 3 ms
- **Transfer time (T_avg transfer)**
  - 목표 sector의 비트를 읽는 시간
  - T_avg transfer = 1/RPM × 1/(track당 평균 sector 수) × 60 sec/1 min
  - 예: 10,000 RPM, track당 1,000 sector → 0.006 ms
  - 512-byte sector 기준 약 85 MB/s 전송률

### Disk Access Time Example *(p.79)*
- 주어진 값
  - 회전 속도 = 7,200 RPM
  - 평균 seek time = 5 ms
  - track당 평균 sector 수 = 1000
- 임의 sector 접근 평균 시간 유도
  - T_avg rotation = 1/2 × (60 secs / 7200 RPM) × 1000 ms/sec = **4 ms**
  - T_avg transfer = 60/7200 RPM × 1/400 secs/track × 1000 ms/sec = **0.008 ms**
    - (슬라이드 표기는 `1/400`이지만 주어진 값 1000 sectors/track으로 계산하면 60/7200 × 1/1000 × 1000 ≈ 0.008 ms로 결과가 맞음)
  - T_access = 5 ms + 4 ms + 0.008 ms = **9.008 ms**
    - 두 번째 sector까지의 시간: 0.008 ms
- 중요 포인트
  - **접근 시간은 seek time과 rotational latency가 지배**한다
  - **sector의 첫 비트가 가장 비싸고, 나머지는 공짜**
  - SRAM 접근 시간은 doubleword당 약 4 ns, DRAM은 약 60 ns
    - 디스크의 word 하나 접근은 DRAM보다 **~100,000배** 오래 걸림

## 6. 블록 배열·용량·I/O 버스 *(p.80~89)*

### Disk storage as array of blocks *(p.80)*
- OS가 보는 저장 장치: **블록들의 배열** (SCSI나 IDE/ATA 프로토콜이 노출하는 방식)
- 일반적인 **"logical block" 크기: 512 bytes**
- 블록 수 = 장치 용량 / 블록 크기
- 일반적인 OS → 저장장치 요청은 몇 개 필드로 정의됨
  - **R/W, block #, block 개수, 메모리 source/dest**

### Physical sectors of a single-surface disk *(p.81)*
- 그림: 한 surface를 동심원 track과 방사형 sector로 나눈 모습

### Disk Capacity *(p.82)*
- **Capacity**: 저장할 수 있는 최대 비트 수
  - 제조사는 GB 단위로 표기, **1 GB = 10^9 Bytes** (기만 광고라며 소송 진행 중!)
- 용량을 결정하는 기술 요소
  - **Recording density (bits/in)**: track의 1인치 선형 구간에 넣을 수 있는 비트 수
  - **Track density (tracks/in)**: 1인치 반지름 구간에 넣을 수 있는 track 수
  - **Areal density (bits/in²)**: recording density × track density

### Computing Disk Capacity *(p.83)*
- **Capacity = (bytes/sector) × (평균 sectors/track) × (tracks/surface) × (surfaces/platter) × (platters/disk)**
- 예시
  - 512 bytes/sector
  - 1000 sectors/track (평균)
  - 20,000 tracks/surface
  - 2 surfaces/platter
  - 5 platters/disk
- Capacity = 512 × 1000 × 80000 × 2 × 5 = 409,600,000,000 = **409.6 GB**
  - (슬라이드 계산식에는 tracks 값이 80000으로 들어가 있음. 주어진 20,000으로 계산하면 512 × 1000 × 20000 × 2 × 5 = 102.4 GB)

### LBN-to-physical for a single-surface disk *(p.84)*
- **LBN(Logical Block Number)**을 물리 sector에 매핑하는 그림
- 가장 바깥 track부터 0~11, 그 안쪽 track 12~23, 24~35, 36~47 순으로 번호가 매겨짐 → **연속된 LBN은 같은 track 위에서 이어지고, track이 끝나면 인접 track으로 넘어감**

### Looking back at the hardware / I/O Bus *(p.85~86)*
- CPU chip(register file, ALU, bus interface) ↔ main memory *(p.85)*
- **system bus** → **I/O bridge** → **memory bus** → main memory *(p.86)*
- I/O bridge 아래 **I/O bus**에 연결된 장치
  - USB controller (mouse, keyboard)
  - graphics adapter (monitor)
  - disk controller (disk)
  - 다른 장치(예: network adapter)용 expansion slot

### Reading from disk *(p.87~89)*
1. CPU가 disk controller와 연결된 **port(주소)**에 **READ 명령, logical block number, 블록 수, 목적지 메모리 주소**를 써서 디스크 읽기를 시작 *(p.87)*
2. Disk controller가 sector를 읽고 main memory로 **DMA(direct memory access)** 전송 수행 *(p.88)*
3. DMA 전송이 끝나면 disk controller가 **interrupt**로 CPU에 알림 (CPU의 특수 "interrupt" 핀을 assert) *(p.89)*

## 7. Flash (SSD) *(p.90~94)*

### Notes on Flash (SSD) *(p.90)*
- 현 세대(NAND)의 이슈
  - **읽기는 세밀한 단위(4-8K), 쓰기는 굵은 단위(1-2 MB)**
  - **2k-3k번 erase 후 고장** → 자주 쓰이는 write 단위를 계속 옮겨 다녀야 함 (**"wear leveling"**)
  - **Write amplification**: 큰 단위로 쓰기 때문에 wear 관리와 garbage collection을 위한 재조직이 필요

### 읽기 성능 *(p.91)*
- **읽기는 빠르고 예측 가능**
  - 단일 읽기 접근 시간: 0.03 ms
  - 4KB random read: ~500MB/sec
  - Sequential read: ~525MB/sec
  - 64K: 0.48 ms

### 쓰기 성능 *(p.92)*
- **쓰기는 그렇지 않다! random에서 더 느림**
  - 단일 쓰기 접근 시간: 0.03 ms
  - 4KB random write: ~120 MB/sec
  - Sequential write: ~480 MB/sec

### Is Flash Faster than Disk? *(p.93~94)*
- 물론이다… 이름부터 "flash"! *(p.93)*
  - 이상적인 HDD 수치 대비 **1-10배 대역폭(bytes/sec)**
    - 참고: 이상적인 HDD 수치는 달성하기 어려움
    - **비순차(non-sequential) 읽기에서는 10-100배** 대역폭 기대
- **"Locality"는 둘 다에서 중요** *(p.94)*
  - 디스크: "멀리 떨어진" 블록 읽기/쓰기는 느린 seek/rotation 지연 필요
  - SSD: "멀리 떨어진" 블록 2개를 쓰면 훨씬 큰 단위 여러 개를 써야 할 수 있음
  - 고급 flash 드라이브는 이 부분이 점점 좋아지는 중
- 잊지 말 것: **디스크는 $당 용량이 약 10배**

## 8. Storage Pragmatics & Trends *(p.95~98)*

### 많은 중요한 DB는 크지 않다 *(p.95)*
- 그래프(크기 GB): Daily weather (1929-2009), US Census, 2009 English Wikipedia — 모두 수백 GB 이하

### 데이터 크기는 무어의 법칙보다 빠르게 증가 *(p.96)*
- **"Big Data"는 실재한다**
  - Boeing 787은 비행당 ½ TB 데이터 생성
  - Walmart는 시간당 1M 트랜잭션 처리, 2.5 PetaByte data warehouse 유지
- 그럼 disk, flash, RAM의 역할은? → **논쟁 중인 주제!**

### Bottom Line (최근 몇 년) *(p.97)*
- **매우 큰 DB: 비교적 전통적**
  - 디스크가 여전히 **cost/MB에서 압도적으로 최고**
  - SSD는 성능과 성능 편차(variance)를 개선
- **작은 DB 쪽 상황은 빠르게 변하는 중**
  - 디스크의 진입 비용이 싸지 않아서 **저가 영역에선 flash가 승리**
  - 흥미로운 DB 중 다수가 **RAM에 들어감**

### Bottom Line Pt. 2 *(p.98)*
- HW 저장 기술 쪽에서 변화가 일어나는 중
- SW/사용 쪽에서는 답이 엇갈림
  - Big Data: 데이터를 싸고 쉽게 생성·보관 가능
  - Small Data: 많은 풍부한 데이터셋은 (작은) 고정 크기
- 사람들은 당분간 계속 자기 디스크를 고민할 것 — 보통 대규모에서

## 9. Disk Space Management *(p.99~115)*

### Disks and Files *(p.100)*
- 대부분의 DBMS는 정보를 Disk와 SSD에 저장
  - 디스크는 기계적 시대착오물 (느림!)
  - SSD는 더 빠르지만 메모리에 비하면 느리고, **쓰기가 비쌈**

### Block Level Storage *(p.101)*
- **크고 연속된 바이트 덩어리 단위로 읽고 쓴다**
- 순차성: **"다음(Next)" 디스크 블록이 가장 빠르다**
- Read/Write 한 번당 데이터 사용량을 최대화
  - seek 지연(HDD)과 쓰기(SSD)를 **"amortize(분할 상환)"**: 명왕성(Pluto)까지 갈 거면 우주선을 꽉 채워 가라!
- 미래 동작 예측
  - 인기 블록 **캐싱(cache)**
  - 접근될 것 같은 블록 **pre-fetch**
  - 순차 블록에 대한 **쓰기 버퍼링**
  - 자세한 건 이후 진행하며

### A Note on Terminology *(p.102)*
- **Block**: 디스크 read/write의 **전송 단위**
  - 요즘은 64KB – 128KB가 적당
  - 교재는 4KB
- **Page**: "block"의 흔한 동의어
  - 어떤 교재에서는 "page" = RAM의 block 크기 덩어리
- 이 강의에서는 **block과 page를 동의어**로 취급

### Arranging Blocks on Disk *(p.103)*
- **'Next' block 개념** (가까운 순서):
  1. 같은 track 위의 순차 블록
  2. 같은 cylinder 위의 블록
  3. 인접 cylinder 위의 블록
- 파일 페이지를 디스크 위에 'next' 순서로 순차 배치 → **seek와 rotational delay 최소화**
- 순차 스캔이면 **여러 블록을 한 번에 pre-fetch!**
- 큰 연속 블록 단위로 읽기

### Disk Space Management의 역할 *(p.104)*
- **DBMS의 최하위 계층**, 디스크 공간을 관리
- 목적
  - 페이지를 디스크 위치에 **매핑**
  - 디스크 → 메모리로 페이지 **로드**
  - 페이지를 디스크에 다시 **저장** & 쓰기 보장
- 상위 계층이 이 계층을 호출하는 용도
  - 페이지 read/write
  - 논리 페이지 allocate/de-allocate

### Requesting Pages *(p.105)*
- 연속된 페이지 요청은 **디스크에 순차 저장된 페이지**로 처리하는 게 가장 좋다
  - 물리적 세부사항은 상위 계층에 숨겨짐
  - 상위 계층은 **"Next Page는 빠르다"고 "안전하게" 가정**할 수 있으므로, 순차적인 페이지 run은 빨리 스캔된다고 기대함

### Disk space management: 파일 저장 전략 *(p.106)*
- n 바이트 파일을 저장하는 전략
  - **연속된 n 바이트** 디스크 공간 할당 — **segment**
  - 크기 k 바이트 블록 **⌈n/k⌉개** 할당 — **paging**
- 문제: (연속 할당 시) 파일이 커지면 디스크 위에서 옮겨야 함 → **비싼 연산이고 external fragmentation 유발** ⇒
  - **모든 파일 시스템은 파일을 고정 크기 블록으로 자르고, 블록들이 인접할 필요는 없다**

### Block size *(p.107)*
- **블록 크기 증가** → 디스크 공간 활용도 감소 (**공간 효율 감소, internal fragmentation**)
- **블록 크기 감소** → 데이터 전송률 감소 (**시간 효율 감소**)
- 일반적 크기 k = 512 bytes, 1k (UNIX), 4k (linux 3.x-5.x)

### 블록 크기 vs 전송률·공간 효율 그래프 *(p.108)*
- 실선(왼쪽 축): 디스크 **data rate** (KB/sec) — 블록 크기가 커질수록 증가 (128 → 16K에서 거의 0 → 1000 근처)
- 점선(오른쪽 축): **disk space utilization** (%) — 2K까지는 ~100%, 그 이후 급감 (4K ≈ 50%, 8K ≈ 25%, 16K ≈ 12%)
- 가정: **모든 파일이 2KB**
- → 시간 효율과 공간 효율은 **trade-off**

### Block size 계산 예시 *(p.109)*
- track당 131072 bytes, rotation time = 8.33 msec, 평균 seek time = 10 msec인 디스크
- k 바이트 블록 하나 읽는 시간
  - = 10 + 8.33/2 + (k/131072) × 8.33
  - = 10 + 4.165 + k/131072 × 8.33
  - k = 1 KB = 1024 bytes이면
    - = 14.165 + 1024/131072 × 8.33
    - = 14.165 + 0.065
    - = **14.23 msec**
- **Disk space efficiency** = 블록 중 데이터가 사용하는 비율(%)
  - 관찰: 모든 파일이 1 kbyte라고 가정하면, **평균적으로 마지막 블록의 1/2이 빈다**

### Keeping Track of Free Blocks *(p.110)*
- **Linked list of disk blocks**: 각 블록에 들어갈 수 있는 만큼 빈 디스크 블록 번호를 담음
  - 1 KB 블록, 32-bit 블록 번호 → 1024 × 8/32 = **256개 블록 번호** → **빈 블록 255개 + next 블록 포인터 1개**
- **Bit-map**: n개 블록 디스크는 **n 비트**의 bit map 필요
  - 빈 블록 = **1**
  - 할당된 블록 = **0**
  - 16GB 디스크는 1-KB 블록 2^24개 → 2^24 비트 필요 → **2048 블록**
  - linked list로는 2^24/255 = **65793 블록**. 단, 이 블록들은 디스크가 차면서 해제될 수 있음 (빈 블록이 줄면 리스트도 줄어듦)
- **bit map이 메모리에 전부 올라갈 수 있다면 일반적으로 bit map이 더 낫다**

### Free list 그림 *(p.111)*
- (a) **linked list에 free list 저장**: 1 KB 디스크 블록 하나가 32-bit 블록 번호 256개를 담음 (예: Free disk blocks 16, 17, 18이 리스트 블록으로 쓰이며 서로 연결)
- (b) **bit map**: 블록마다 1비트

### File System Implementation *(p.112)*
- 가능한 파일 시스템 레이아웃
  - 디스크 전체: **MBR** | **Partition table** | Disk partition들
  - 한 파티션 내부: **Boot block** | **Super block** | **Free space mgmt** | **I-nodes** | **Root dir** | **Files and directories**

### Implementation 방안 1: 장치와 직접 통신 *(p.113)*
- 장치를 잘 안다면 매우 빠를 수 있음
- 하지만 **장치가 바뀌면 어떻게 되나?**

### Implementation 방안 2: 파일 시스템 위에서 실행 *(p.114)*
- 깨끗하게 빈 디스크에 **하나의 큰 "연속" 파일**을 할당하고, 순차적/근접 바이트 접근이 빠르다고 가정
- 대부분의 FS는 순차 접근에 맞게 디스크 레이아웃을 최적화
  - 빈 디스크에서 시작하면 대체로 원하는 것을 얻을 수 있음
- DBMS의 "파일"은 **여러 디스크/머신의 여러 FS 파일에 걸칠 수 있음**

### Using Local Filesystem *(p.115)*
- Disk Space Management가 `Get Page 4`, `Get Page 5` 요청을 받음
- Big File 1 (Page 1~3), Big File 2 (Page 4~6), Big File 3 (Page 7~9) — 각 Big File은 서로 다른 File System 위에 있음
- → 상위에서는 연속된 페이지로 보이지만, 실제로는 여러 FS 파일에 나뉘어 저장

## 10. Summary *(p.116~118)*

### Summary: Disk Space Management *(p.116)*
- 장치에 페이지를 read/write하는 **API 제공**
- **Pages**: 디스크 위 바이트의 블록 수준 조직
- **"next" locality 제공**, FS/장치 세부사항 **추상화**

### Disks and Files: Summary *(p.117)*
- 자기(하드) 디스크와 SSD
  - 기본 HDD 메커니즘
  - SSD write amplification
  - **"가까운(near)" 페이지** 개념과 접근 비용의 관계
  - 상대적 비용
    - **Random vs. sequential 디스크 접근 (10배)**
    - Disk(명왕성) vs RAM(새크라멘토) vs registers(네 머릿속)
      - 엄청난 차이!

### Files: Summary Pt 2 *(p.118)*
- DB 파일 저장
  - 보통 **FS 파일(들) 위에** 저장
- Disk space manager가 페이지를 로드·저장
  - 블록 수준 추론
  - 장치와 파일 시스템을 추상화; **빠른 "next"** 제공

---

## 수업에서 다룬 섹션

1. DBMS 계층 구조
2. Query Processor (Parser, Query Rewrite, Optimizer, Executor)
3. Query Executor (Tuple, Push vs Pull, Iterator 인터페이스)
4. Access Methods와 Buffer Manager (SeqScan, HeapFile, BufferPool)
5. 저장 매체와 저장 계층
6. 디스크 구조
7. 디스크 접근 시간
8. 블록 배열, 용량, I/O 버스와 DMA
9. Flash(SSD)와 저장 트렌드
10. Disk Space Management (블록 배치, 블록 크기, 빈 블록 관리, 구현)
11. 요약
