# 기말 대비 쿼리 복습

## 1. SELECT-FROM-WHERE 기본 *(lec24)*

**SQL 질의 블록**: `SELECT 컬럼 FROM 테이블 WHERE 조건` 한 덩어리.

```sql
SELECT S.name, E.cid
FROM Students S, Enrolled E
WHERE S.sid = E.sid AND E.grade = 'A';
```

- `Students S`: 테이블에 별칭(alias) `S`를 붙임 → `S.name`처럼 씀
- `FROM`에 테이블 여러 개 + `WHERE`에 `S.sid = E.sid` → 조인

**논리적 실행 순서** (쓰는 순서와 다름)

1. `FROM` — 테이블들 곱하기(조인)
2. `WHERE` — 행 거르기
3. `GROUP BY` — 그룹 묶기
4. `HAVING` — 그룹 거르기
5. `SELECT` — 컬럼 고르기
6. `DISTINCT` / `ORDER BY` — 중복 제거, 정렬

## 2. 조인 *(lec23, lec24, lec24a)*

```sql
-- 2개 테이블 조인
SELECT *
FROM Reserves R1, Sailors S1
WHERE R1.sid = S1.sid;
```

`Reserves`의 각 행에 대해 `sid`가 같은 `Sailors` 행을 붙임.

| Sailors(sid, sname, rating, age) | Reserves(sid, bid, day, rname) |
|---|---|
| 28, yuppy, 9, 35 | 28, 103, 12/4/96, guppy |

→ 결과: `28, yuppy, 9, 35, 28, 103, 12/4/96, guppy`

```sql
-- 조인 + 선택 조건
SELECT S.name
FROM Reserves R, Sailors S
WHERE R.sid = S.sid      -- 조인 조건
  AND R.bid = 100        -- 선택 조건
  AND S.rating > 5;
```

```sql
-- 3개 테이블 조인
SELECT *
FROM R, S, T
WHERE R.a = S.a
  AND S.a = T.a
  AND R.b = 5;
```

## 3. DISTINCT / ORDER BY *(lec23, lec24a)*

```sql
-- 중복 제거
SELECT DISTINCT R.sid, R.bid
FROM Reserves R;
```

`DISTINCT` 없으면 같은 `(sid, bid)` 쌍이 여러 번 나올 수 있음. 내부적으로 정렬이나 해싱으로 중복을 제거함.

```sql
-- 정렬
SELECT sid, bid, sname, rname
FROM R, S
WHERE R.sid = S.sid
ORDER BY sid;          -- sid 오름차순 (DESC 붙이면 내림차순)
```

## 4. 집계 함수 + GROUP BY / HAVING *(lec13a, lec23, lec24)*

**집계 함수**: 여러 행을 값 하나로 합침 — `SUM`, `COUNT`, `AVG`, `MIN`, `MAX`.

**GROUP BY**: 지정한 컬럼 값이 같은 행끼리 묶고, 묶음마다 집계 함수를 따로 계산.

예시 테이블 `Sales(Market_Id, Product_Id, Sales_Amt)`

| Market_Id | Product_Id | Sales_Amt |
|---|---|---|
| M1 | P1 | 10 |
| M1 | P1 | 5 |
| M1 | P2 | 20 |
| M2 | P1 | 30 |

```sql
SELECT S.Market_Id, S.Product_Id, SUM(S.Sales_Amt)
FROM Sales S
GROUP BY S.Market_Id, S.Product_Id;
```

| Market_Id | Product_Id | SUM |
|---|---|---|
| M1 | P1 | 15 |
| M1 | P2 | 20 |
| M2 | P1 | 30 |

```sql
SELECT S.Market_Id, SUM(S.Sales_Amt)
FROM Sales S
GROUP BY S.Market_Id;
```

| Market_Id | SUM |
|---|---|
| M1 | 35 |
| M2 | 30 |

**규칙**: `GROUP BY`를 쓰면 `SELECT`에는 `GROUP BY`에 있는 컬럼이나 집계 함수만 올 수 있음.

```sql
SELECT S.Market_Id, S.Product_Id, SUM(S.Sales_Amt)   -- Product_Id 때문에 에러
FROM Sales S
GROUP BY S.Market_Id;
```

M1 그룹 안에 Product_Id가 P1, P2 두 개라 뭘 출력할지 정할 수 없음.

**HAVING**: 그룹을 만든 뒤 그룹 단위로 거름. `WHERE`는 그룹 만들기 전에 행 단위로 거름.

```sql
SELECT S.Market_Id, SUM(S.Sales_Amt)
FROM Sales S
WHERE S.Sales_Amt > 5             -- 행 거르기: (M1,P1,5) 제거
GROUP BY S.Market_Id
HAVING SUM(S.Sales_Amt) > 30;     -- 그룹 거르기
```

1. WHERE 후: (M1,P1,10), (M1,P2,20), (M2,P1,30)
2. GROUP BY 후: M1 → 30, M2 → 30
3. HAVING 후: 없음 (둘 다 30이라 `> 30` 불만족)

## 5. 서브쿼리 IN과 뷰 *(lec17)*

**뷰(View)**: 쿼리에 이름을 붙여 테이블처럼 쓰는 것.

```sql
CREATE VIEW NearbySupp AS
SELECT sno, sname
FROM Supplier
WHERE scity = 'Seattle' AND sstate = 'WA';
```

**IN 서브쿼리**: 안쪽 쿼리 결과 집합에 값이 들어 있으면 참.

```sql
-- 시애틀 공급자 중 2번 부품을 공급하는 곳의 이름
SELECT sname
FROM NearbySupp
WHERE sno IN (SELECT sno
              FROM Supplies
              WHERE pno = 2);
```

쿼리 처리기는 뷰를 펼치고 서브쿼리를 조인으로 바꿔서 처리함:

```sql
SELECT S.sname
FROM Supplier S, Supplies U
WHERE S.scity = 'Seattle' AND S.sstate = 'WA'
  AND S.sno = U.sno
  AND U.pno = 2;
```

## 6. EXISTS / NOT EXISTS *(lec13b)*

**EXISTS (서브쿼리)**: 서브쿼리 결과가 한 행이라도 있으면 참.
**NOT EXISTS (서브쿼리)**: 서브쿼리 결과가 하나도 없으면 참.

**상관 서브쿼리**: 안쪽 쿼리가 바깥 쿼리의 변수(`e.ssn` 등)를 참조하는 서브쿼리. 바깥 행마다 다시 계산됨.

예시 스키마 *(lec13b p.4)*

- `Employee(ssn, FirstName, LastName, Sido, Sigungu, EupMyeonDong, Detail)`
- `Department(did, DName, budget, manager_ssn, manager_since)`
- `Works_In(ssn, did, since)`

### 6-1. "어떤 부서에서도 일하지 않는 직원" — NOT EXISTS 한 번

```sql
SELECT e.FirstName, e.LastName
FROM Employee e
WHERE NOT EXISTS (
    SELECT 1
    FROM Works_In w
    WHERE w.ssn = e.ssn
);
```

직원 e마다: e의 근무 기록이 없으면 출력. `SELECT 1`은 값 상관없이 행이 있는지만 본다는 뜻.

### 6-2. "모든 부서에서 근무하는 직원" — NOT EXISTS 두 번 *(lec13b Query 3)*

SQL에는 "모든(FOR ALL)"이 없어서 이중 부정으로 바꿈:

- 모든 부서에서 근무한다
- = 근무하지 않는 부서가 **존재하지 않는다**

```sql
SELECT e.FirstName, e.LastName
FROM Employee e
WHERE NOT EXISTS (              -- ② 그런 부서 d가 하나도 없으면 출력
    SELECT 1
    FROM Department d
    WHERE NOT EXISTS (          -- ① e가 d에서 근무한 기록이 없다
        SELECT 1
        FROM Works_In w
        WHERE w.ssn = e.ssn
          AND w.did = d.did
    )
);
```

안쪽에서 바깥쪽으로 읽음:

1. 가장 안쪽: e가 부서 d에서 일한 기록
2. 가운데 `NOT EXISTS`: 그 기록이 없는 부서 d = e가 **안 일하는 부서**
3. 바깥 `NOT EXISTS`: e가 안 일하는 부서가 없음 = e는 **모든 부서**에서 일함

직접 따라가기: 부서 {D1, D2}

| 직원 | 근무 부서 | 안 일하는 부서 | 출력? |
|---|---|---|---|
| 홍길동 | D1, D2 | 없음 | O |
| 김민수 | D1 | D2 | X |

### 6-3. "Research와 Development 둘 다 근무하는 직원" — 같은 테이블 두 번 조인 *(lec13b Query 2)*

```sql
SELECT DISTINCT e.FirstName, e.LastName
FROM Employee e,
     Works_In w1,
     Works_In w2,
     Department d1,
     Department d2
WHERE e.ssn = w1.ssn
  AND e.ssn = w2.ssn
  AND w1.did = d1.did
  AND w2.did = d2.did
  AND d1.DName = 'Research'
  AND d2.DName = 'Development';
```

`Works_In` 한 행에는 부서가 하나뿐이라 `WHERE DName = 'Research' AND DName = 'Development'`는 항상 거짓. 그래서 `w1`, `w2`로 근무 기록을 두 번 가져와 하나는 Research, 하나는 Development에 매칭함.

## 7. OLAP 쿼리 *(lec13a)*

### 7-1. 스타 스키마

**팩트 테이블(Fact table)**: 측정값(매출 등)과 각 차원의 키를 담은 중심 테이블.
**차원 테이블(Dimension table)**: 팩트 테이블의 각 차원을 설명하는 테이블.
**스타 스키마(Star schema)**: 팩트 테이블을 가운데 두고 차원 테이블들이 별 모양으로 연결된 구조.

```
Sales  (Market_Id, Product_Id, Time_Id, Sales_Amt)   -- 팩트 테이블
Market (Market_Id, City, State, Region)              -- 차원 테이블
Product(Product_Id, Name, Category, Price)
Time   (Time_Id, Week, Month, Quarter)
```

**데이터 큐브**: 팩트 테이블을 Market × Product × Time 3차원 큐브로 보고, 각 칸에 Sales_Amt가 들어 있다고 보는 것.

OLAP 쿼리 대부분은 **팩트 테이블 + 차원 테이블 조인 + GROUP BY + SUM** 형태.

### 7-2. 특정 차원으로 집계하기

```sql
-- 시간 전체를 합침 → 마켓 × 제품 2차원 표
SELECT S.Market_Id, S.Product_Id, SUM(S.Sales_Amt)
FROM Sales S
GROUP BY S.Market_Id, S.Product_Id;
```

`GROUP BY`에 없는 차원(Time)은 합쳐져서 사라짐.

### 7-3. Drill-down / Roll-up

집계 계층: `City → State → Region` (작은 단위 → 큰 단위)

**Drill-down**: 큰 단위 집계에서 작은 단위 집계로 내려가는 것 (Region → State).

```sql
-- 1. 지역(Region)별
SELECT S.Product_Id, M.Region, SUM(S.Sales_Amt)
FROM Sales S, Market M
WHERE M.Market_Id = S.Market_Id
GROUP BY S.Product_Id, M.Region;

-- 2. 주(State)별로 drill-down
SELECT S.Product_Id, M.State, SUM(S.Sales_Amt)
FROM Sales S, Market M
WHERE M.Market_Id = S.Market_Id
GROUP BY S.Product_Id, M.State;
```

Drill-down은 더 세밀한 데이터(팩트 테이블)가 필요함.

**Roll-up**: 작은 단위 집계에서 큰 단위 집계로 올라가는 것 (State → Region). 이미 만든 세밀한 집계 결과에서 바로 계산할 수 있음.

```sql
-- 1. 주별 집계를 State_Sales 테이블로 저장해 뒀다면
SELECT S.Product_Id, M.State, SUM(S.Sales_Amt)
FROM Sales S, Market M
WHERE M.Market_Id = S.Market_Id
GROUP BY S.Product_Id, M.State;

-- 2. 팩트 테이블 없이 State_Sales에서 바로 Region으로 roll-up
SELECT T.Product_Id, M.Region, SUM(T.Sales_Amt)
FROM State_Sales T, Market M
WHERE M.State = T.State
GROUP BY T.Product_Id, M.Region;
```

### 7-4. Pivot

**Pivot**: 큐브의 일부 차원 D1…Dk만 골라 `GROUP BY`하고 나머지 차원은 합쳐버리는 것.

```sql
-- 제품 × 분기로 pivot, Market은 합침
SELECT S.Product_Id, T.Quarter, SUM(S.Sales_Amt)
FROM Sales S, Time T
WHERE T.Time_Id = S.Time_Id
GROUP BY S.Product_Id, T.Quarter;
```

### 7-5. Slice / Dice

**Slice**: 한 차원의 값을 고정해서 큐브를 잘라냄 → `WHERE` 조건.
**Slicing-and-dicing**: 여러 차원을 slice하고 pivot하는 쿼리 여러 개를 이어서 쓰는 것.

```sql
-- Time을 12주차로 slice → Product로 pivot
SELECT S.Product_Id, SUM(S.Sales_Amt)
FROM Sales S, Time T
WHERE T.Time_Id = S.Time_Id
  AND T.Week = 'Wk-12'          -- slice
GROUP BY S.Product_Id;          -- pivot
```

```sql
-- Time(4분기), Market(12345번)으로 slice → Product × Week로 pivot
SELECT S.Product_Id, T.Week, SUM(S.Sales_Amt)
FROM Sales S, Time T
WHERE T.Time_Id = S.Time_Id
  AND T.Quarter = 4
  AND S.Market_Id = 12345
GROUP BY S.Product_Id, T.Week;
```

(슬라이드엔 `SELECT`에 `T.Quarter`로 적혀 있는데 `GROUP BY`는 `T.Week`라서 4절 규칙상 맞지 않음. `T.Week`로 고쳐 적음.)

### 7-6. CUBE

합계가 들어간 표(크로스탭)를 만들려면 원래 쿼리 3개가 필요함:

```sql
-- 표 본문: 마켓 × 제품
SELECT S.Market_Id, S.Product_Id, SUM(S.Sales_Amt)
FROM Sales S
GROUP BY S.Market_Id, S.Product_Id;

-- 행 합계: 제품별
SELECT S.Product_Id, SUM(S.Sales_Amt)
FROM Sales S
GROUP BY S.Product_Id;

-- 열 합계: 마켓별
SELECT S.Market_Id, SUM(S.Sales_Amt)
FROM Sales S
GROUP BY S.Market_Id;
```

첫 번째 결과로 나머지 둘을 계산할 수 있으니 3번 따로 돌리는 건 낭비 → `CUBE`.

**CUBE(v1, …, vn)**: 인자의 **모든 부분집합**(2^n개) 각각으로 `GROUP BY`한 결과를 한 번에 냄. 빠진 컬럼 자리는 `NULL`. SQL:1999 표준.

```sql
SELECT S.Market_Id, S.Product_Id, SUM(S.Sales_Amt)
FROM Sales S
GROUP BY CUBE (S.Market_Id, S.Product_Id);
```

4절 예시 테이블로 돌리면 (2^2 = 4가지 그룹핑):

| Market_Id | Product_Id | SUM | 그룹핑 |
|---|---|---|---|
| M1 | P1 | 15 | (Market, Product) |
| M1 | P2 | 20 | (Market, Product) |
| M2 | P1 | 30 | (Market, Product) |
| M1 | NULL | 35 | (Market) |
| M2 | NULL | 30 | (Market) |
| NULL | P1 | 45 | (Product) |
| NULL | P2 | 20 | (Product) |
| NULL | NULL | 65 | () 전체 합계 |

### 7-7. ROLLUP

**ROLLUP(A1, A2, …, An)**: 모든 부분집합이 아니라 **뒤에서부터 하나씩 뺀** 그룹핑만 계산 (n+1개). SQL:1999 표준.

```sql
SELECT S.Market_Id, S.Product_Id, SUM(S.Sales_Amt)
FROM Sales S
GROUP BY ROLLUP (S.Market_Id, S.Product_Id);
```

다음 순서로 집계한 것과 같음:

1. `GROUP BY S.Market_Id, S.Product_Id` — 가장 세밀
2. `GROUP BY S.Market_Id`
3. `GROUP BY` 없음 — 전체 합계

| Market_Id | Product_Id | SUM |
|---|---|---|
| M1 | P1 | 15 |
| M1 | P2 | 20 |
| M2 | P1 | 30 |
| M1 | NULL | 35 |
| M2 | NULL | 30 |
| NULL | NULL | 65 |

CUBE와 차이: `(NULL, P1)`, `(NULL, P2)` 같은 **제품별 합계가 없음**. ROLLUP은 인자 순서가 결과를 바꿈.

| | 그룹핑 개수 | 인자 순서 |
|---|---|---|
| CUBE(n개) | 2^n | 상관없음 |
| ROLLUP(n개) | n+1 | 중요함 |

## 8. XQuery *(lec13b)*

**XQuery**: XML 문서를 대상으로 하는 질의 언어. SQL이 속성(컬럼) 값으로 조건을 거는 반면, XQuery는 XML 경로(Path)로 원하는 요소를 찾아 조건을 검.

**FLWOR 식**: XQuery의 기본 구조 — `for`, `let`, `where`, `order by`, `return`.

| XQuery | SQL 대응 |
|---|---|
| `for $e in 경로` | `FROM Employee e` |
| `where 조건` | `WHERE 조건` |
| `return <태그>…</태그>` | `SELECT 컬럼` |
| `$e/Address/Sido` | `e.Sido` |
| `data(…)` | 요소 안의 값만 꺼냄 |

### 8-1. Query 1 — 단순 선택

"서울특별시에 거주하는 Employee의 이름을 출력하시오."

```sql
SELECT FirstName, LastName
FROM Employee
WHERE Sido = '서울특별시';
```

```xquery
for $e in doc("employees.xml")/Employees/Employee
where $e/Address/Sido = "서울특별시"
return
<Employee>
    <Name>
        {data($e/Name/FirstName)}
        {" "}
        {data($e/Name/LastName)}
    </Name>
    <Address>
        {data($e/Address/Sigungu)}
        {" "}
        {data($e/Address/EupMyeonDong)}
    </Address>
</Employee>
```

- `doc("employees.xml")/Employees/Employee`: 문서 루트에서 경로를 따라 `Employee` 요소들을 하나씩 `$e`에 넣음
- `{ }`: 태그 안에서 식을 계산해 값을 끼워 넣음

결과:

```xml
<Employee><Name>GilDong Hong</Name><Address>강남구 역삼동</Address></Employee>
<Employee><Name>MinSu Kim</Name><Address>마포구 서교동</Address></Employee>
```

### 8-2. Query 2 — 존재 한정 `some … satisfies`

"Research와 Development Department에서 모두 근무하는 Employee의 이름을 출력하시오."

**some $x in 집합 satisfies 조건**: 집합 안에 조건을 만족하는 원소가 **하나라도** 있으면 참 (SQL `EXISTS`).

SQL은 6-3절 쿼리. XQuery:

```xquery
declare namespace xlink = "http://www.w3.org/1999/xlink";

for $e in doc("employees.xml")/Employees/Employee
where
(
    some $w1 in doc("works_in.xml")/WorksIn/Work
    satisfies
    (
        substring-after(string($w1/EmployeeRef/@xlink:href), "#")
            = string($e/@xml:id)
        and
        substring-after(string($w1/DepartmentRef/@xlink:href), "#")
            = doc("departments.xml")/Departments/Department[DName = "Research"]/@xml:id
    )
)
and
(
    some $w2 in doc("works_in.xml")/WorksIn/Work
    satisfies
    (
        substring-after(string($w2/EmployeeRef/@xlink:href), "#")
            = string($e/@xml:id)
        and
        substring-after(string($w2/DepartmentRef/@xlink:href), "#")
            = doc("departments.xml")/Departments/Department[DName = "Development"]/@xml:id
    )
)
return
<Employee>
    {data($e/Name/FirstName)}
    {" "}
    {data($e/Name/LastName)}
</Employee>
```

- `@xlink:href`: `@`는 속성 접근. 근무 기록이 XLink로 직원·부서를 참조함 (예: `"employees.xml#e1"`)
- `substring-after(…, "#")`: `#` 뒤의 id(`e1`)만 잘라 직원의 `xml:id`와 비교 → SQL의 `e.ssn = w1.ssn` 조인 역할
- `Department[DName = "Research"]`: `[ ]`는 조건에 맞는 요소만 거르는 필터(predicate)
- 근무 기록 중 Research인 게 하나라도 있고(`some $w1`) Development인 게 하나라도 있으면(`some $w2`) 출력

### 8-3. Query 3 — 전칭 한정 `every … satisfies`

"모든 Department에서 근무하는 Employee의 이름을 출력하시오."

**every $x in 집합 satisfies 조건**: 집합의 **모든** 원소가 조건을 만족하면 참. SQL은 `NOT EXISTS` 두 번으로 간접 표현(6-2절)하지만 XQuery는 바로 쓸 수 있음.

```xquery
declare namespace xlink = "http://www.w3.org/1999/xlink";

for $e in doc("employees.xml")/Employees/Employee
where every $d in doc("departments.xml")/Departments/Department
satisfies
    some $w in doc("works_in.xml")/WorksIn/Work
    satisfies
        substring-after(string($w/EmployeeRef/@xlink:href), "#")
            = string($e/@xml:id)
        and
        substring-after(string($w/DepartmentRef/@xlink:href), "#")
            = string($d/@xml:id)
return
<Employee>
    {data($e/Name/FirstName)}
    {" "}
    {data($e/Name/LastName)}
</Employee>
```

그대로 읽으면: 모든 부서 `$d`에 대해(`every`), `$e`가 `$d`에서 일한 근무 기록 `$w`가 하나라도 있다(`some`).

| 의미 | SQL | XQuery |
|---|---|---|
| 하나라도 있다 (∃) | `EXISTS` | `some … satisfies` |
| 모두 만족한다 (∀) | `NOT EXISTS (… NOT EXISTS …)` | `every … satisfies` |

## 9. SQL ↔ 관계 대수 *(lec23, lec24)*

| SQL | 관계 대수 |
|---|---|
| `WHERE 조건` | σ (selection) |
| `SELECT 컬럼` | π (projection) |
| `FROM R, S WHERE R.a = S.a` | R ⋈ S (join) |
| `UNION` | ∪ |

```sql
SELECT S.name
FROM Reserves R, Sailors S
WHERE R.sid = S.sid
  AND R.bid = 100
  AND S.rating > 5;
```

→ π_{S.name}( σ_{bid=100 ∧ rating>5}( Reserves ⋈_{R.sid=S.sid} Sailors ) )

읽는 법: 안쪽부터 — 조인(⋈) → 조건으로 거르기(σ) → 컬럼 고르기(π).

| SQL 절 | 쓰이는 연산 알고리즘 |
|---|---|
| `DISTINCT` | 정렬 또는 해싱으로 중복 제거 |
| `GROUP BY` | 정렬 또는 해싱으로 같은 값끼리 모음 |
| `ORDER BY` | 외부 정렬(External sorting) |
