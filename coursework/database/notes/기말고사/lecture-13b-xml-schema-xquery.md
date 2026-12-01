# Lecture 13b: XML Schema와 XQuery

```dataviewjs
await dv.view("02.Area/archive/coursework/_nav")
```

*Database Systems & its Applications — XML Schema with XQuery*

슬라이드 쪽번호가 인쇄되어 있지 않아서, 아래 `p.N`은 PDF 파일의 페이지 순서(1부터 시작)를 가리킨다.
구성: **① 학습 목표 → ② 예제 DB(ER/Relational) → ③ Employee XML Instance와 XSD → ④ Department XML·XLink → ⑤ WorksIn XML → ⑥ SQL vs XQuery 질의 3개(Selection, AND, FOR ALL)**

## 1. 학습 목표 *(p.2)*
- **XML 데이터 구조 이해**: Element, Attribute, 계층 구조
- **XML Schema 정의**: 데이터 타입, 반복, 선택, Key
- **XML 문서 간 관계 표현**: `xml:id`, XLink
- **XQuery를 이용한 질의**: Selection, Join, Aggregation, Quantification

## 2. Example Database: Employee-Department *(p.3~4)*

### ER 모델 *(p.3)*
- **Employee** entity
  - `ssn` (key, 밑줄)
  - `Name` (composite): `FirstName`, `LastName`
  - `Address` (composite): `Sido`, `Sigungu`, `EupMyeonDong`, `Detail`
  - `Phone` (**multivalued**, 이중 타원, composite): `CountryCode`, `AreaCode`, `Number`, `Type`
- **Department** entity: `did` (key), `DName`, `Budget`
- **WorksIn** relationship: Employee **N** : Department **M**, attribute `Since`
- **Manages** relationship: Employee **1** : Department **N**, attribute `ManagerSince`

### Relational 모델 *(p.4)*
- **Employees**

| Key/Constraint | Attribute | Data Type |
|---|---|---|
| PK | <u>ssn</u> | CHAR(13) |
| | first_name | VARCHAR(50) |
| | last_name | VARCHAR(50) |
| | sido | VARCHAR(50) |
| | sigundu | VARCHAR(50) |
| | EupMyeo.. | VARCHAR(50) |
| | Detail | VARCHAR(100) |

- **Departments** — `manager_ssn`이 Employees를 참조 (Manages 관계를 FK로 흡수)

| Key/Constraint | Attribute | Data Type |
|---|---|---|
| PK | <u>did</u> | INT |
| | dname | VARCHAR(100) |
| | budget | DECIMAL(15,2) |
| FK, NOT NULL | manager_ssn | CHAR(13) |
| | manager_since | DATE |

- **Employee_Phone** — multivalued attribute Phone을 별도 테이블로, `ssn`이 Employees 참조

| Key/Constraint | Attribute | Data Type |
|---|---|---|
| PK, FK | <u>ssn</u> | CHAR(13) |
| PK | country_code | VARCHAR(5) |
| PK | area_code | VARCHAR(10) |
| PK | number | VARCHAR(20) |
| PK | type | VARCHAR(20) |

- **Works_In** — N:M 관계 테이블, `ssn`→Employees, `did`→Departments

| Key/Constraint | Attribute | Data Type |
|---|---|---|
| PK, FK | <u>ssn</u> | CHAR(13) |
| PK, FK | <u>did</u> | INT |
| PK | <u>since</u> | DATE |

## 3. Employee XML Instance와 XML Schema (XSD) *(p.5~9)*

### Employee XML Instance *(p.5)*
- `xsi:noNamespaceSchemaLocation`: **검증에 사용할 XSD 문서를 지정**
```xml
<Employees
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xsi:noNamespaceSchemaLocation="employees.xsd">

    <Employee xml:id="E001" ssn="E001">
        <Name>
            <FirstName>GilDong</FirstName>
            <LastName>Hong</LastName>
        </Name>

        <Address>
            <Sido>서울특별시</Sido>
            <Sigungu>강남구</Sigungu>
            <EupMyeonDong>역삼동</EupMyeonDong>
            <Detail>123-4</Detail>
        </Address>

        <Phones>
            <Phone>
                <CountryCode>82</CountryCode>
                <AreaCode>010</AreaCode>
                <Number>11111111</Number>
                <Type>Mobile</Type>
            </Phone>
        </Phones>
    </Employee>
```

### XML Schema (XSD) 기본 구성요소 *(p.6)*
- `xs:element`: **XML Element 정의**
- `xs:complexType`: **내부에 다른 Element를 가지는 구조**
- `xs:sequence`: **자식 Element의 순서 정의**
- `type="xs:string"`: **값의 데이터 타입**
- **XML Instance** = 실제 데이터
- **XML Schema (XSD)** = 구조 + 타입 + 제약조건

```xml
<!-- Instance -->
<Name>
    <FirstName>MinSu</FirstName>
    <LastName>Kim</LastName>
</Name>
```
```xml
<!-- Schema -->
<xs:element name="Name">
    <xs:complexType>
        <xs:sequence>
            <xs:element name="FirstName"
                        type="xs:string"/>
            <xs:element name="LastName"
                        type="xs:string"/>
        </xs:sequence>
    </xs:complexType>
</xs:element>
```

### complexType, Sequence *(p.7)*
- XML에서 **Element가 중첩되어 있는 구조**를 표현
```xml
<!-- Instance -->
<Address>
    <Sido>서울특별시</Sido>
    <Sigungu>마포구</Sigungu>
    <EupMyeonDong>서교동</EupMyeonDong>
    <Detail>200-1</Detail>
</Address>
```
```xml
<!-- Schema -->
<xs:element name="Address">
    <xs:complexType>
        <xs:sequence>
            <xs:element name="Sido"
                        type="xs:string"/>
            <xs:element name="Sigungu"
                        type="xs:string"/>
            <xs:element name="EupMyeonDong"
                        type="xs:string"/>
            <xs:element name="Detail"
                        type="xs:string"/>
        </xs:sequence>
    </xs:complexType>
</xs:element>
```

### minOccurs, maxOccurs *(p.8)*
- `minOccurs="0"`: 해당 Element가 **없어도 됨** (선택) — E003처럼 `<Phones>`가 아예 없는 Employee 허용
- `maxOccurs="unbounded"`: **개수 제한 없이 반복 가능** — E002처럼 `<Phone>`이 여러 개 (multivalued attribute 표현)
```xml
<Employees
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xsi:noNamespaceSchemaLocation="employees.xsd">

<Employee xml:id="E002" ssn="E002">
    <Name>
        <FirstName>MinSu</FirstName>
        <LastName>Kim</LastName>
    </Name>

    <Address>
        <Sido>서울특별시</Sido>
        <Sigungu>마포구</Sigungu>
        <EupMyeonDong>서교동</EupMyeonDong>
        <Detail>200-1</Detail>
    </Address>

    <Phones>
        <Phone>
            <CountryCode>82</CountryCode>
            <AreaCode>010</AreaCode>
            <Number>22222222</Number>
            <Type>Mobile</Type>
        </Phone>

        <Phone>
            <CountryCode>82</CountryCode>
            <AreaCode>02</AreaCode>
            <Number>33333333</Number>
            <Type>Office</Type>
        </Phone>
    </Phones>
</Employee>

<Employee xml:id="E003" ssn="E003">
    <Name>
        <FirstName>JiSu</FirstName>
        <LastName>Lee</LastName>
    </Name>

    <Address>
        <Sido>부산광역시</Sido>
        <Sigungu>해운대구</Sigungu>
        <EupMyeonDong>중동</EupMyeonDong>
        <Detail>50-2</Detail>
    </Address>
</Employee>
```
```xml
<xs:element name="Phones"
            minOccurs="0">
    <xs:complexType>
        <xs:sequence>

            <xs:element name="Phone"
                        maxOccurs="unbounded">

                <xs:complexType>
                    <xs:sequence>
                        <xs:element
                            name="CountryCode"
                            type="xs:string"/>
                        <xs:element
                            name="AreaCode"
                            type="xs:string"/>
                        <xs:element
                            name="Number"
                            type="xs:string"/>
                        <xs:element
                            name="Type"
                            type="xs:string"/>
                    </xs:sequence>
                </xs:complexType>

            </xs:element>

        </xs:sequence>
    </xs:complexType>
</xs:element>
```

### Attribute와 Key Constraint *(p.9)*
- `xml:id` = **XML 문서 내 식별자**
- `ssn` = **Employee를 식별하기 위한 데이터 속성**
- `use="required"`: **Not null**
- `xs:selector`: **어떤 Element에 key를 적용할지**
- `xs:field`: **어떤 값을 key로 사용할지**
```xml
<Employee xml:id="E002" ssn="E002">
    ...
</Employee>
```
```xml
<xs:attribute ref="xml:id"
              use="required"/>

<xs:attribute name="ssn"
              type="xs:string"
              use="required"/>
```
```xml
<xs:key name="EmployeeKey">
    <xs:selector xpath="Employee"/>
    <xs:field xpath="@ssn"/>
</xs:key>
```

## 4. Department XML과 XLink *(p.10~12)*

### Department XML Instance *(p.10)*
- `xmlns:xlink` 네임스페이스 선언, 검증용 XSD는 `departments.xsd`
- 관리자(Manages 관계)를 `<ManagerRef>`의 XLink로 Employee 문서의 `E001`을 참조
```xml
<Departments
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xmlns:xlink="http://www.w3.org/1999/xlink"
    xsi:noNamespaceSchemaLocation="departments.xsd">

    <Department xml:id="D10" did="10">

        <DName>Research</DName>
        <Budget>50000000</Budget>

        <ManagerRef
            xlink:type="simple"
            xlink:href="employees.xml#E001"/>

        <ManagerSince>2025-03-01</ManagerSince>

    </Department>
```

### Department XML Schema *(p.11)*
```xml
<xs:element name="Departments">

    <xs:complexType>
        <xs:sequence>

            <xs:element name="Department"
                        maxOccurs="unbounded">

            <xs:complexType>
                <xs:sequence>

                    <xs:element name="DName"
                                type="xs:string"/>

                    <xs:element name="Budget"
                                type="xs:decimal"/>

                    <!-- Manager relationship -->
                    <xs:element name="ManagerRef">

                        <xs:complexType>

                            <xs:attribute
                                ref="xlink:type"
                                use="required"
                                fixed="simple"/>

                            <xs:attribute
                                ref="xlink:href"
                                use="required"/>

                        </xs:complexType>

                    </xs:element>


                    <xs:element name="ManagerSince"
                                type="xs:date"/>

                </xs:sequence>


                <xs:attribute
                    ref="xml:id"
                    use="required"/>

                <xs:attribute
                    name="did"
                    type="xs:integer"
                    use="required"/>

            </xs:complexType>

            </xs:element>
```

### XLink Attribute 정의 *(p.12)*
- `xlink:type` → **링크 방식 지정** (여기선 `"simple"`, 스키마에서 `fixed="simple"`로 고정)
- `xlink:href` → **참조할 XML Resource 지정** (`문서#xml:id` 형태, 예: `employees.xml#E001`)
```xml
<Department xml:id="D10" did="10">

    <DName>Research</DName>
    <Budget>50000000</Budget>

    <ManagerRef
        xlink:type="simple"
        xlink:href="employees.xml#E001"/>

    <ManagerSince>2025-03-01</ManagerSince>

</Department>
```
```xml
<!-- Manager relationship -->
<xs:element name="ManagerRef">

    <xs:complexType>

        <xs:attribute
            ref="xlink:type"
            use="required"
            fixed="simple"/>

        <xs:attribute
            ref="xlink:href"
            use="required"/>

    </xs:complexType>

</xs:element>
```

## 5. WorksIn XML *(p.13~14)*

### WorksIn XML Instance *(p.13)*
- WorksIn 관계를 **`<Work>` Element 하나로 표현**
- Employee와 Department는 **각각 XLink로 참조**
```xml
<WorksIn
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xmlns:xlink="http://www.w3.org/1999/xlink"
    xsi:noNamespaceSchemaLocation="works_in.xsd">

    <Work>
        <EmployeeRef
            xlink:type="simple"
            xlink:href="employees.xml#E001"/>

        <DepartmentRef
            xlink:type="simple"
            xlink:href="departments.xml#D10"/>

        <Since>2025-03-01</Since>
    </Work>
```

### WorksIn XML Schema *(p.14)*
```xml
<xs:element name="WorksIn">

    <xs:complexType>
        <xs:sequence>

            <xs:element name="Work"
                        minOccurs="0"
                        maxOccurs="unbounded">

                <xs:complexType>
                    <xs:sequence>


                        <!-- Employee relationship -->
                        <xs:element name="EmployeeRef">

                            <xs:complexType>

                                <xs:attribute
                                    ref="xlink:type"
                                    use="required"
                                    fixed="simple"/>

                                <xs:attribute
                                    ref="xlink:href"
                                    use="required"/>

                            </xs:complexType>

                        </xs:element>

                        <!-- Department relationship -->
                        <xs:element name="DepartmentRef">

                            <xs:complexType>

                                <xs:attribute
                                    ref="xlink:type"
                                    use="required"
                                    fixed="simple"/>

                                <xs:attribute
                                    ref="xlink:href"
                                    use="required"/>

                            </xs:complexType>

                        </xs:element>


                        <!-- Relationship attribute -->
                        <xs:element name="Since"
                                    type="xs:date"/>


                    </xs:sequence>
                </xs:complexType>

            </xs:element>

        </xs:sequence>
    </xs:complexType>
```

## 6. Natural Language Queries in SQL and XQuery *(p.15~19)*

### 질의 목록 *(p.15)*
- **Query 1 – Selection**: "서울특별시에 거주하는 Employee의 이름을 출력하시오."
- **Query 2 – AND Query**: "Research와 Development Department에서 모두 근무하는 Employee의 이름을 출력하시오."
- **Query 3 – Universal Query**: "모든 Department에서 근무하는 Employee의 이름을 출력하시오."

### Relational 모델 vs XML의 관계 표현 *(p.16)*
- **Relational DB**에서는 **Key**를 이용해 테이블 간 관계를 표현
- **XML**에서는 **XLink**를 이용하여 서로 다른 XML 문서의 Entity를 참조
- 그림: 4개 테이블(Employees, Departments, Employee_Phone, Works_In)의 FK 화살표 ↔ `<Work>`의 `EmployeeRef`/`DepartmentRef` XLink
```xml
<Work>
    <EmployeeRef
        xlink:type="simple"
        xlink:href="employees.xml#E001"/>

    <DepartmentRef
        xlink:type="simple"
        xlink:href="departments.xml#D10"/>

    <Since>2025-03-01</Since>
</Work>
```

### Query 1. Simple Selection Query *(p.17)*
- "서울특별시에 거주하는 Employee의 이름을 출력하시오."
- **SQL은 Attribute 기반 조건 검색, XQuery는 XML Path 기반 조건 검색**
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
- 결과 (2 Results):
```xml
<Employee><Name>GilDong Hong</Name><Address>강남구 역삼동</Address></Employee>
<Employee><Name>MinSu Kim</Name><Address>마포구 서교동</Address></Employee>
```

### Query 2. Existential / And Query *(p.18)*
- "Research와 Development Department에서 모두 근무하는 Employee의 이름을 출력하시오."
- **두 관계가 모두 존재해야 함** → SQL에서는 **AND** 사용, XQuery는 **`some … satisfies`**를 통해 관계 존재 확인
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
```xquery
declare namespace xlink =
    "http://www.w3.org/1999/xlink";

for $e in doc("employees.xml")/Employees/Employee

where
(
    some $w1 in doc("works_in.xml")/WorksIn/Work
    satisfies
    (
        substring-after(
            string($w1/EmployeeRef/@xlink:href),
            "#"
        ) = string($e/@xml:id)

        and

        substring-after(
            string($w1/DepartmentRef/@xlink:href),
            "#"
        )
        =
        doc("departments.xml")/Departments/Department[
            DName = "Research"
        ]/@xml:id
    )
)

and

(
    some $w2 in doc("works_in.xml")/WorksIn/Work
    satisfies
    (
        substring-after(
            string($w2/EmployeeRef/@xlink:href),
            "#"
        ) = string($e/@xml:id)

        and

        substring-after(
            string($w2/DepartmentRef/@xlink:href),
            "#"
        )
        =
        doc("departments.xml")/Departments/Department[
            DName = "Development"
        ]/@xml:id
    )
)

return
<Employee>
    {data($e/Name/FirstName)}
    {" "}
    {data($e/Name/LastName)}
</Employee>
```
- `substring-after(href, "#")`: `"employees.xml#E001"`에서 `#` 뒤의 `E001`(= 참조 대상의 `xml:id`)만 꺼내 비교 → SQL의 join 조건 역할

### Query 3. Universal Quantification — FOR ALL *(p.19)*
- "모든 Department에서 근무하는 Employee의 이름을 출력하시오."
- SQL에서는 **NOT EXISTS**를 이용해 **간접적으로** FOR ALL을 표현 ("근무하지 않는 Department가 하나도 없다")
- XQuery에서는 **`every … satisfies`**를 이용해 Universal Quantification을 **직접** 표현 가능
```sql
SELECT e.FirstName, e.LastName
FROM Employee e
WHERE NOT EXISTS (
    SELECT 1
    FROM Department d
    WHERE NOT EXISTS (
        SELECT 1
        FROM Works_In w
        WHERE w.ssn = e.ssn
          AND w.did = d.did
    )
);
```
```xquery
declare namespace xlink =
    "http://www.w3.org/1999/xlink";

for $e in doc("employees.xml")/Employees/Employee

where every $d in
    doc("departments.xml")/Departments/Department

satisfies
    some $w in doc("works_in.xml")/WorksIn/Work
    satisfies
        substring-after(
            string($w/EmployeeRef/@xlink:href), "#"
        ) = string($e/@xml:id)

        and

        substring-after(
            string($w/DepartmentRef/@xlink:href), "#"
        ) = string($d/@xml:id)

return
<Employee>
    {data($e/Name/FirstName)}
    {" "}
    {data($e/Name/LastName)}
</Employee>
```
