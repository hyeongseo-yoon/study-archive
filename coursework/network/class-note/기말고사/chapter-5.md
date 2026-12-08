# Chapter 5 수업노트: Network Layer — Control Plane

```dataviewjs
await dv.view("02.Area/archive/coursework/_nav")
```

## 시험 범위 : 기말 (Chapter 4 Network Layer: Data Plane, Chapter 5)

**이번 수업 목표**: router의 forwarding table이 어떻게 채워지는지(경로 계산 알고리즘, OSPF/BGP, SDN)를 설명할 수 있게 되는 것.

진행 순서
1. Control plane 개요 *(p.2~7)*
2. Routing protocols *(p.8~11)*
3. Link State: Dijkstra *(p.12~30)*
4. Distance Vector *(p.31~52)*
5. Intra-ISP routing: OSPF *(p.53~60)*
6. ISP 간 routing: BGP *(p.61~76)*
7. SDN control plane *(p.77~100)*
8. ICMP *(p.101~103)*
9. Network management *(p.104~116)*
10. Summary *(p.117~118)*

---

## 0. 선수지식 점검

1. **forwarding**: 한 router 안에서 input port → output port로 옮기는 일 / **routing**: source → destination 경로를 정하는 일. table은 routing(router의 routing algorithm 또는 SDN controller)이 채우고 router가 씀
2. **SDN**: 경로를 계산하는 두뇌를 router에서 떼어내 중앙 controller에 모으고, switch는 받은 규칙대로 packet만 처리하게 하는 구조
    - controller: network 전체를 보고 규칙을 계산해 각 switch의 **flow table**에 설치
    - switch: packet header를 table과 비교(**match**)해서 규칙의 일(**action**: 전달, drop, header 수정, controller로 보내기)을 함
    - 예: "TCP 목적지 port = 22면 drop" 설치 → port 22 packet 도착 → match → drop
    - controller와 switch를 이어주는 것은 flow table(match + action 규칙)
3. **route aggregation**: 앞부분이 같은 주소 블록들을 prefix 하나로 묶어 광고하는 것. 바깥 router의 table과 주고받는 routing 정보가 줄어듦. 외부 IP 구분용이 아니라 규모를 감당하기 위한 것
    ```
    200.23.16.0/23  ┐
    200.23.18.0/23  ├─ 밖에는 "200.23.16.0/20은 나한테" 한 줄만 광고
    200.23.20.0/23  ┘
       (...)
    ```
4. Dijkstra는 가장 가까운 node부터 하나씩 확정, Bellman-Ford는 모든 간선 갱신을 반복
5. TCP는 연결·순서·도착 보장, UDP는 그냥 던짐. port는 host 안에서 어느 프로세스에게 줄지 찾는 번호

---

## 1. Control Plane 개요 *(p.2~7)*

**Control plane**: packet이 source에서 destination까지 어떤 경로로 갈지 network 전체 차원에서 정하는 부분.

목표 *(p.2~3)*: traditional routing algorithm, SDN controller, network management의 원리를 이해하고, 인터넷 구현(OSPF, BGP / OpenFlow, ODL·ONOS / ICMP / SNMP, NETCONF·YANG)을 안다.

### 1-1. 두 기능 *(p.4)*

| 기능 | 하는 일 | 속한 곳 |
|---|---|---|
| forwarding | router의 input → 적절한 output으로 옮김 | data plane (Ch4) |
| routing | source → destination 경로 결정 | control plane (Ch5) |

### 1-2. Per-router control (전통 방식) *(p.5)*

router마다 routing algorithm이 있고, 서로 정보를 주고받아 각자 자기 forwarding table을 만든다. data plane은 도착한 packet의 header 값(예: 0111)을 보고 output port로 보낸다.

```
[Router A]                    [Router B]
 routing algorithm  <------>  routing algorithm    control plane
 forwarding table             forwarding table     data plane
```

### 1-3. Logically centralized control (SDN) *(p.6~7)*

**remote controller**가 table을 계산해 router에 설치한다. router에는 controller와 통신하는 **CA(control agent)**가 있다.

```
             [Remote Controller]                   control plane
              /               \
[Router A: CA, table]   [Router B: CA, table]      data plane
```

차이는 **table을 어디서 계산하느냐**. packet을 보고 내보내는 data plane의 일은 양쪽 다 router가 한다.

---

## 2. Routing protocols *(p.8~11)*

**Routing protocol**: router 네트워크를 지나 송신 host에서 수신 host까지 가는 "좋은" path를 결정하는 규약.

- **path**: packet이 출발지에서 목적지까지 지나가는 router들의 순서 *(p.9)*
- **좋다**: cost가 가장 작거나, 가장 빠르거나, 가장 덜 혼잡한 것
- routing은 네트워킹의 "top-10" challenge

### 2-1. Graph abstraction *(p.10)*

network를 graph `G = (N, E)`로 본다.

- N = router, E = link
- `c(a,b)`: a와 b를 **직접** 잇는 link의 cost. 직접 연결이 없으면 ∞
- cost는 운영자가 정함. 전부 1(hop 수 최소), bandwidth에 반비례, 혼잡할수록 크게 등

예제 graph
```
u-v 2    u-x 1    u-w 5
v-x 2    v-w 3
x-w 3    x-y 1
w-y 1    w-z 5
y-z 2
```

### 2-2. Algorithm 분류 *(p.11)*

**기준 1: 정보를 얼마나 아는가**

| | global | decentralized |
|---|---|---|
| 아는 것 | 모든 router가 전체 topology와 모든 link cost를 앎 | 처음엔 자기 이웃까지의 cost만 앎 |
| 계산 | 각자 전체 지도로 계산 | 이웃과 정보를 주고받으며 반복 계산 |
| 이름 | **link state** | **distance vector** |

비유: link state는 전체 지도를 들고 길 찾기, distance vector는 옆 사람이 "나는 거기까지 10분"이라고 알려주는 걸 모아 판단하기.

**기준 2: route가 얼마나 빨리 바뀌는가**
- **static**: 천천히 바뀜
- **dynamic**: 빨리 바뀜. 주기적으로, 또는 link cost 변화에 반응해 갱신

### 2-3. 무엇을 누구에게 주고받나 *(p.13)*

link state의 "전체를 아는 상태"는 거저 생기지 않는다. 처음엔 자기 link cost만 알고, **link state broadcast**로 모두에게 뿌려야 같은 전체 지도를 갖게 된다.

| | 누구에게 | 무엇을 |
|---|---|---|
| link state | **모든** router에게 | **내 link** 정보 |
| distance vector | **이웃**에게만 | **모든 목적지**까지의 내 추정 최소 cost |

---

## 3. Link State: Dijkstra *(p.12~30)*

**Dijkstra's algorithm**: 전체 topology를 아는 상태에서, 한 source로부터 모든 node까지의 최소 cost 경로를 가까운 node부터 하나씩 확정해 구하는 알고리즘.

### 3-1. 표기 *(p.13)*
- `D(v)`: source에서 v까지 최소 cost의 현재 추정값
- `p(v)`: 그 경로에서 v 바로 앞 node
- `N'`: 최소 cost가 확정된 node 집합
- centralized, iterative: k번 반복하면 k개 목적지까지의 최소 경로를 앎

### 3-2. 알고리즘 *(p.14)*

```
N' = {u},  이웃은 D = direct cost, 나머지는 ∞
반복:
    N' 밖에서 D(w)가 가장 작은 w를 N'에 추가
    w의 이웃 v(N' 밖)를 갱신:  D(v) = min( D(v), D(w) + c(w,v) )
모든 node가 N'에 들어가면 종료
```

갱신식의 뜻: **기존에 알던 길**과 **w를 거쳐 가는 길** 중 싼 것.

### 3-3. 예제 1, source = u *(p.15~26)*

| Step | N' | D(v),p(v) | D(w),p(w) | D(x),p(x) | D(y),p(y) | D(z),p(z) |
|---|---|---|---|---|---|---|
| 0 | u | 2,u | 5,u | 1,u | ∞ | ∞ |
| 1 | ux | 2,u | 4,x | | 2,x | ∞ |
| 2 | uxy | 2,u | 3,y | | | 4,y |
| 3 | uxyv | | 3,y | | | 4,y |
| 4 | uxyvw | | | | | 4,y |
| 5 | uxyvwz | | | | | |

- 빈칸은 이미 `N'`에 들어가 확정된 값
- v와 y는 2로 동률이라 어느 쪽을 먼저 넣어도 됨
- 최종 cost: u 0, v 2, w 3, x 1, y 2, z 4

### 3-4. Forwarding table *(p.27)*

`p(v)`를 u까지 거슬러 올라가서 **처음 밟는 이웃**이 답이다.

```
u ─ v
u ─ x ─ y ─ w
        └─ z
```

| 목적지 | outgoing link |
|---|---|
| v | (u,v) |
| w, x, y, z | (u,x) |

router는 전체 경로를 저장하지 않고 **다음에 어디로 보낼지**만 table에 적는다.

### 3-5. 예제 2 *(p.28)*

link cost: u-v 7, u-w 3, u-x 5, v-w 3, v-y 4, w-x 4, w-y 8, x-y 7, x-z 9, y-z 2

| Step | N' | D(v),p(v) | D(w),p(w) | D(x),p(x) | D(y),p(y) | D(z),p(z) |
|---|---|---|---|---|---|---|
| 0 | u | 7,u | 3,u | 5,u | ∞ | ∞ |
| 1 | uw | 6,w | | 5,u | 11,w | ∞ |
| 2 | uwx | 6,w | | | 11,w | 14,x |
| 3 | uwxv | | | | 10,v | 14,x |
| 4 | uwxvy | | | | | 12,y |
| 5 | uwxvyz | | | | | |

predecessor를 역추적하면 least-cost-path tree가 나온다. 동률은 임의로 깨도 된다.

### 3-6. 복잡도 *(p.29)*, node n개

- **계산**: 매 반복마다 `N'` 밖의 node를 전부 훑음. 비교 `n(n+1)/2`번 → **O(n²)**. 효율적 구현은 **O(n log n)** 가능
- **message**: router 하나의 message를 모두에게 퍼뜨리는 데 link를 O(n)번 지남. n개가 각자 하므로 **O(n²)**

### 3-7. Oscillation *(p.30)*

**route oscillation**: link cost가 traffic 양에 따라 변할 때, 모두가 한꺼번에 싼 길로 옮겨 타면서 경로가 계속 뒤집히는 현상.

```
        ┌── 위쪽 길 ──┐
출발 ───┤             ├─── 목적지
        └── 아래쪽 길 ─┘

1. 위쪽에 traffic이 많음  → 위 cost 비쌈, 아래 쌈
2. 다시 계산: 전부 아래로  → 아래 cost 비쌈, 위 쌈
3. 다시 계산: 전부 위로    → 1로 돌아감 (반복)
```

- 핵심: **내 선택이 cost를 바꾸는데, 계산은 바뀌기 전 cost로 한다**
- 슬라이드 시나리오: 목적지 a, d·c·e에서 들어오는 traffic rate가 1, e(<1), 1. link cost는 방향성이 있고 traffic 양에 따라 변해서, 다시 계산할 때마다 반대 방향으로 몰림
- cost를 항상 1로 고정하면 cost가 안 변하므로 oscillation이 없음. 대신 혼잡한 길을 피할 수도 없음

---

## 4. Distance Vector *(p.31~52)*

**Distance vector algorithm**: 각 router가 이웃에게서 받은 "목적지까지의 cost 목록"만으로 자기 최소 cost를 반복 갱신하는 분산 알고리즘.

### 4-1. 예제 *(p.33)*

u가 z까지 가려고 한다.

| u의 이웃 | u에서 그 이웃까지 cost | 그 이웃이 알려준 z까지 cost |
|---|---|---|
| v | 2 | 5 |
| x | 1 | 3 |
| w | 5 | 3 |

`min{2+5, 1+3, 5+3} = 4`, next hop은 **x**.

### 4-2. Bellman-Ford equation *(p.32)*

```
D_x(y) = min_v { c(x,v) + D_v(y) }
```

- `D_x(y)`: x에서 y까지의 최소 cost
- `c(x,v)`: x에서 이웃 v까지의 direct link cost
- `D_v(y)`: 이웃 v가 알려준 y까지의 cost
- `min_v`: 모든 이웃에 대해 최소
- **최소를 만든 이웃이 next hop**이고 forwarding table에 들어감

### 4-3. 동작 방식 *(p.34~35)*

```
각 node:
    대기 (내 link cost 변화 또는 이웃의 DV 도착)
    B-F 식으로 내 DV 재계산
    내 DV가 바뀌었으면 이웃에게 알림   (안 바뀌면 조용)
```

- **iterative, asynchronous**: 박자를 맞추지 않고 사건이 생길 때 계산
- **distributed**: 각자 자기 몫만 계산
- **self-stopping**: 바뀐 게 없으면 알림이 없어 저절로 멈춤
- 자연스러운 조건에서 추정값은 실제 최소 cost로 **수렴**

### 4-4. 정보는 한 번에 한 hop씩 퍼진다 *(p.36~49)*

```
a ─8─ b ─1─ c
│     │
d ─── e ─── f
│     │     │
g ─── h ─── i
표시 없는 link는 cost 1, c-f는 link 없음
```

- **t=0**: 각 node는 직접 이웃까지의 거리만 알고 그 DV를 이웃에게 보냄. 예: a의 DV는 a=0, b=8, d=1, 나머지 ∞ *(p.36)*
- **t=1, t=2, …**: DV를 받고 → 다시 계산하고 → 이웃에게 보내기를 반복 *(p.37~43)*
- c의 처음 정보는 t=1에 b, t=2에 a·e, t=3에 d·f·h, t=4에 g·i까지 영향 *(p.49)*

**t=1에서 b의 계산** *(p.44~45, 보충)*: 이웃 a, c, e의 DV를 사용

| 목적지 | min{a 경유, c 경유, e 경유} | 결과 |
|---|---|---|
| a | min{8, ∞, ∞} | 8 |
| c | min{∞, 1, ∞} | 1 |
| d | min{9, ∞, 2} | 2 |
| e | min{∞, ∞, 1} | 1 |
| f | min{∞, ∞, 2} | 2 |
| g | min{∞, ∞, ∞} | ∞ |
| h | min{∞, ∞, 2} | 2 |
| i | min{∞, ∞, ∞} | ∞ |

**t=1에서 c의 계산** *(p.46~47, 보충)*: 이웃이 b뿐이라 `1 + D_b(목적지)`

- a=9, b=1, c=0, e=2, 나머지(d, f, g, h, i) ∞
- 슬라이드 결과 박스에는 d=2, e=∞로 찍혀 있지만 계산식 기준으로는 d=∞, e=2

**t=1에서 e** *(p.48, 보충)*: e는 b, d, f, h의 DV를 받는다. 슬라이드는 e의 새 DV 계산을 연습 문제로 남김.
- b: a=8, c=1, e=1 / d: a=1, d=0, e=1, g=1 / f: e=1, f=0, i=1 / h: e=1, g=1, h=0, i=1 (나머지 ∞)
- 온라인 연습: http://gaia.cs.umass.edu/kurose_ross/interactive/

### 4-5. link cost가 내려갈 때 *(p.50)*

```
x ─4→1─ y ─1─ z
x ───────50───── z
```

1. y가 변화를 감지하고 cost를 1로 갱신해서 알림
2. z가 받아 x까지를 `1+1=2`로 갱신해서 알림
3. y는 자기 값이 안 바뀌니 조용. 끝

**"good news travels fast"**

### 4-6. link cost가 올라갈 때 *(p.51)*

```
        60 (원래 4)
   x ─────────────── y
   │                 │
   │ 50              │ 1
   │                 │
   └──────── z ──────┘
```

변하기 직전: `D_y(x) = 4` (직접), `D_z(x) = 5` (y 경유)

- y가 아는 것은 자기 link cost(x까지 60, z까지 1)와 z가 알려준 `D_z(x) = 5`뿐. z가 어떤 길로 5인지 모르고, z-x의 cost 50도 모름
- y는 `min(60, 1+5) = 6`, next hop z
- 그런데 z의 5는 **y를 거치는 길**이었음

```
y의 table:  x는 z에게 넘김  (cost 6)
z의 table:  x는 y에게 넘김  (cost 5)
```

x로 가는 packet이 `y → z → y → z → ...`로 돈다. **routing loop**.

두 router가 매번 하는 계산
```
D_z(x) = min( 50 (직접),  1 + D_y(x) )
D_y(x) = min( 60 (직접),  1 + D_z(x) )
```

| 누가 | 비교 | 결과 |
|---|---|---|
| y | min(60, 1+5) | 6 (z 경유) |
| z | min(50, 1+6) | 7 (y 경유) |
| y | min(60, 1+7) | 8 (z 경유) |
| z | min(50, 1+8) | 9 (y 경유) |
| ... | 번갈아 1씩 증가 | ... |
| z | min(50, 1+48) | 49 (y 경유) |
| y | min(60, 1+49) | 50 (z 경유) |
| z | min(50, 1+50) | **50 (직접)** |
| y | min(60, 1+50) | **51 (z 경유)** |
| z | min(50, 1+51) | 50, 변화 없음 → 종료 |

- z는 `1 + D_y(x)`가 50을 넘는 순간 직접 길로 갈아탐
- 최종값: `D_y(x) = 51`, `D_z(x) = 50`. 도달하기까지 수십 번 주고받아야 함

**count-to-infinity problem**: link cost가 올라갔을 때, router들이 서로를 거치는 낡은 경로 정보를 믿고 cost를 조금씩 올려 가며 아주 느리게 수렴하는 문제.

- 원인: 이웃이 알려준 건 **cost뿐**이라 그 길이 자기를 지나는지 모름
- **"bad news travels slow"**
- 우회로가 훨씬 비쌌다면 더 오래 올라감
- 슬라이드는 해결책을 교재로 넘기고 "분산 알고리즘은 까다롭다"로 끝냄

### 4-7. LS와 DV 비교 *(p.52)*

| | LS | DV |
|---|---|---|
| message | router n개, O(n²) | 이웃끼리만 교환 |
| 수렴 속도 | O(n²) 계산. oscillation 가능 | 제각각. routing loop, count-to-infinity 가능 |
| 오작동 router | 틀린 **link** cost를 광고. 각자 **자기 table만** 계산 | 틀린 **path** cost를 광고. 남들이 그 값으로 계산해서 error가 **전체로 전파** |

**black-holing**: DV에서 어떤 router가 "나는 어디든 아주 싸게 갈 수 있어"라고 거짓말하면 traffic이 거기로 빨려 들어가 버려지는 것.

---

## 5. Intra-ISP routing: OSPF *(p.53~60)*

### 5-1. 왜 지금까지의 방식으로는 안 되나 *(p.54)*

지금까지는 "모든 router가 동일하고 network가 flat하다"고 가정함.

- **scale**: 목적지가 수십억 개라 table에 다 못 담고, table 교환만으로 link가 마비됨
- **administrative autonomy**: 관리자마다 자기 network의 routing을 직접 통제하고 싶어 함

### 5-2. AS *(p.55~57)*

**AS (Autonomous System)**: 하나의 관리 주체가 같은 방식으로 routing하는 router들의 묶음. domain이라고도 함.

| | intra-AS (intra-domain) | inter-AS (inter-domain) |
|---|---|---|
| 범위 | 한 AS 안 | AS와 AS 사이 |
| protocol | AS 안에서는 모두 같은 것. AS마다 달라도 됨 | AS들이 공통으로 써야 함 |
| 담당 | 모든 router | **gateway router** (AS 경계에서 다른 AS와 연결, intra도 함께 돌림) |

```
   [ AS1 ]               [ AS2 ]
 r ── r ── gateway ───── gateway ── r ── r
 \_ intra-AS _/   inter-AS   \_ intra-AS _/
```

- forwarding table은 둘이 함께 채움. 내부 목적지는 intra-AS, 외부 목적지는 inter-AS와 intra-AS가 같이 정함
- AS1 router가 밖으로 가는 datagram을 받으면 **어느 gateway로 보낼지** 알아야 함. 그래서 inter-AS routing은
    1. 어떤 목적지가 어느 이웃 AS를 통해 닿는지 배우고
    2. 그 정보를 AS 안의 모든 router에 퍼뜨림
- OSPF만으로 부족한 이유: AS **안의** 지도만 알아서 X가 어느 gateway 너머에 있는지 모름
- OSPF의 역할: 나갈 gateway가 정해지면 **그 gateway까지 가는 길**을 알려줌

### 5-3. Intra-AS protocol 종류 *(p.58)*

| protocol | 방식 | 특징 |
|---|---|---|
| **RIP** (Routing Information Protocol) | DV | 30초마다 DV 교환. 이제 거의 안 씀 |
| **EIGRP** (Enhanced Interior Gateway Routing Protocol) | DV 기반 | Cisco 독점이었다가 2013년 공개 |
| **OSPF** | link state | IS-IS(ISO 표준)도 본질적으로 같음 |

### 5-4. OSPF *(p.59)*

**OSPF (Open Shortest Path First)**: AS 내부에서 쓰는 공개 표준 link-state routing protocol.

- Open = 공개됨, Shortest Path First = Dijkstra
- 각 router가 link-state 광고를 AS 전체에 **flood**. TCP/UDP를 거치지 않고 **IP 위에 바로** 실음
- 모두가 전체 topology를 갖고 Dijkstra로 forwarding table 계산
- cost 기준은 bandwidth, delay 등 여러 가지 가능
- 모든 OSPF message는 **인증**해서 악의적인 끼어들기를 막음

### 5-5. Hierarchical OSPF *(p.60)*

AS 하나도 크면 flood가 부담이라 **2단계(area + backbone)**로 나눔.

```
                 boundary router ── 다른 AS
                       │
             ====== backbone ======
             │          │          │
      area border   area border   area border
             │          │          │
          area 1      area 2      area 3
        (internal)  (internal)  (internal)
```

| router | 하는 일 |
|---|---|
| internal (local) | 자기 area 안에서만 flood, 밖으로는 area border에게 넘김 |
| area border | 자기 area 목적지까지의 거리를 **요약**해서 backbone에 광고 |
| backbone | backbone 안에서 OSPF 실행 |
| boundary | 다른 AS와 연결 |

각 router는 **자기 area는 자세히, 바깥은 방향만** 앎.

---

## 6. ISP 간 routing: BGP *(p.61~76)*

### 6-1. BGP란 *(p.62~63)*

**BGP (Border Gateway Protocol)**: AS들끼리 "어떤 목적지에 어떤 경로로 갈 수 있는지"를 주고받는 사실상 표준 inter-AS routing protocol.

- "인터넷을 하나로 묶는 접착제"
- subnet이 "나 여기 있고, 나를 통해 여기까지 갈 수 있어"라고 알리게 해줌
- 각 AS에 제공하는 것: 이웃 AS에게서 도달 정보 획득(eBGP), 정보와 policy로 route 결정, AS 내부에 전파(iBGP), 이웃에게 광고

### 6-2. eBGP와 iBGP *(p.64)*

| | 누구끼리 | 하는 일 |
|---|---|---|
| **eBGP** | 서로 다른 AS의 gateway끼리 | 이웃 AS에게서 도달 정보를 받고 알림 |
| **iBGP** | 같은 AS 안의 router끼리 | 받은 정보를 내부에 전파 |

gateway router는 둘 다 돌림.

### 6-3. Session과 message *(p.65~66)*

**BGP session**: 두 BGP router(peer)가 **TCP 연결** 위에서 BGP message를 주고받는 관계.

| message | 용도 |
|---|---|
| OPEN | TCP 연결을 열고 상대를 인증 |
| UPDATE | 새 path 광고, 또는 기존 path 철회 |
| KEEPALIVE | UPDATE가 없을 때 연결 유지. OPEN에 대한 ACK 역할도 |
| NOTIFICATION | error 보고, 연결 종료 |

OSPF는 IP 위에 바로, BGP는 TCP 위.

### 6-4. Path vector와 attribute *(p.65, 67)*

BGP는 **path vector** protocol. cost 숫자가 아니라 **거쳐 가는 AS의 목록**을 알려줌.

AS3가 AS2에게 `AS3, X`를 광고하면 **"X 쪽 datagram은 내가 전달해 줄게"라는 약속**.

광고되는 route = **prefix + attributes**
- **prefix**: 광고되는 목적지
- **AS-PATH**: 광고가 거쳐온 AS 목록
- **NEXT-HOP**: 다음 AS로 가는 특정 router

**policy-based routing**
- **import policy**: 받은 광고를 수락할지 거절할지 (예: "AS Y는 절대 안 거친다")
- 이웃에게 광고할지 말지도 policy가 정함

### 6-5. 광고가 퍼지는 과정 *(p.68~69)*

```
        eBGP                          eBGP
  AS3 ─────────> AS2 (2c → iBGP → 2a) ─────────> AS1 (1c)
      "AS3, X"                         "AS2, AS3, X"
```

1. 2c가 3a에게서 `AS3,X`를 받음 (eBGP)
2. AS2 policy로 수락하고 AS2 내부에 전파 (iBGP)
3. 2a가 1c에게 자기 AS를 앞에 붙여 `AS2,AS3,X`를 광고 (eBGP)

1c는 3a에게서 직접 `AS3,X`도 받을 수 있음. path가 여러 개면 policy에 따라 하나를 골라(예: `AS3,X`) iBGP로 AS1에 알림.

### 6-6. AS-PATH와 loop 방지

count-to-infinity의 원인은 "이웃의 길이 나를 지나는지 모름"이었음. BGP는 지나온 AS 이름이 전부 적혀 있어서, router는 AS-PATH에 **자기 AS가 이미 있으면 그 광고를 버려** loop를 막음. (교재 내용이고 슬라이드에는 따로 없음)

### 6-7. Forwarding table 채우기 *(p.70~71)*

```
iBGP가 알려줌:   X로 가려면 gateway 1c를 지나라
OSPF가 알려줌:   1c로 가려면 interface 1로 나가라
────────────────────────────────────────────
forwarding table:   X → interface 1
```

router마다 위치에 따라 값이 다름. 1d는 interface 1, 1a는 interface 2.

### 6-8. Hot potato routing *(p.72)*

**hot potato routing**: 나갈 gateway가 여러 개면, 바깥 경로가 얼마나 긴지는 따지지 않고 **내 AS 안에서 가장 싸게 갈 수 있는 gateway**를 고르는 방식.

```
                AS1 ·····················  AS3 ──── X
                 │                          │
      광고: "AS1, AS3, X"            광고: "AS3, X"
                 │                          │
   ┌── AS2 ──────┼──────────────────────────┼──────┐
   │            2a                         2c      │
   │             \                         /       │
   │        201   \                       / 263    │
   │               ────────── 2d ─────────         │
   └───────────────────────────────────────────────┘
        201, 263 = 2d에서 그 gateway까지의 OSPF cost
```

2d는 AS hop이 더 많은데도 **2a**를 고름. 뜨거운 감자는 최대한 빨리 내 손에서 넘긴다는 뜻.

### 6-9. 광고로 policy 구현하기 *(p.73~74)*

핵심 원리: **광고하지 않으면 그 길은 없는 것**.

전형적인 policy: ISP는 자기 customer가 관련된 traffic만 나름. 남의 ISP끼리의 traffic(**transit**)은 돈이 안 됨.

```
        A ───────── C          A, B, C: provider
        │ \       / │          w, x, y: customer
        w   ─ B ─   y
              │
              x  (B와 C 둘 다에 연결)
```

- **p.73**: A가 `A,w`를 B와 C에게 광고. B는 `B,A,w`를 C에게 광고하지 않음. C, A, w 누구도 B의 customer가 아니라 수익이 없음. C는 `C,A,w`로 감
- **p.74**: x는 두 provider에 붙은 **dual-homed** customer. B와 C 사이의 통로가 되기 싫어서 **B에게 C로 가는 route를 광고하지 않음**

### 6-10. Route 선택 순서 *(p.75)*

1. **local preference** (policy 결정)
2. **shortest AS-PATH**
3. **closest NEXT-HOP** (hot potato)
4. 추가 기준

2d의 예에 적용 (local preference 동일 가정)

| route | AS-PATH | NEXT-HOP | OSPF cost |
|---|---|---|---|
| ① | AS1, AS3, X | 2a | 201 |
| ② | AS3, X | 2c | 263 |

→ **②가 2단계(shortest AS-PATH)에서 선택**. OSPF cost까지 안 감.

| 상황 | 2d의 선택 | 이유 |
|---|---|---|
| p.72: hot potato만 보여주는 예 | 2a | OSPF cost만 비교 |
| p.75: 전체 선택 순서 적용 | 2c | AS-PATH 길이에서 먼저 갈림 |

hot potato는 선택 기준의 3번째라서 local preference와 AS-PATH 길이가 동률일 때 작동함. 시험에서 "hot potato routing이면?"과 "BGP route selection에 따르면?"은 답이 다를 수 있음.

### 6-11. Intra와 inter를 왜 다르게 하나 *(p.76)*

| 기준 | intra-AS | inter-AS |
|---|---|---|
| policy | 관리자가 하나라 덜 중요 | 누가 내 network를 지나는지 통제해야 함 |
| scale | 계층 routing이 table 크기와 update traffic을 줄임 (공통) | |
| performance | **성능**에 집중 | **policy가 성능보다 우선** |

---

## 7. SDN control plane *(p.77~100)*

### 7-1. 배경 *(p.78~80)*

**SDN**: control plane을 router에서 분리해 중앙 controller의 software로 구현하는 방식.

- 전통 router는 한 덩어리(**monolithic**): switching hardware + 업체 전용 OS(예: Cisco IOS) + 전용 protocol 구현(IP, RIP, IS-IS, OSPF, BGP)
- firewall, load balancer, NAT 같은 기능은 각각 다른 middlebox
- 2005년 무렵부터 control plane을 다시 설계하자는 움직임
- per-router vs SDN 구조 비교는 1절과 같음

### 7-2. 왜 중앙에 모으나 *(p.81)*

- **관리가 쉬움**: 설정 실수를 줄이고 traffic 흐름을 유연하게 조정
- **programming 가능**: table 기반 forwarding(OpenFlow)이라 중앙에서 계산해 배포하면 됨. 분산 알고리즘의 결과로 원하는 table을 만드는 건 어려움
- **개방형 구현**: 특정 업체에 안 묶여 혁신이 쉬움

### 7-3. Mainframe → PC 비유 *(p.82)*

```
mainframe (수직 통합, 폐쇄)        PC (수평 분리, 개방 interface)

  전용 application                 수많은 app
  전용 OS                          ── open interface ──
  전용 hardware                    Windows / Linux / macOS
                                   ── open interface ──
                                   microprocessor
```

### 7-4. Traffic engineering *(p.83~85)*

**traffic engineering**: 운영자가 원하는 대로 traffic의 경로를 조절하는 일.

전통 방식(destination 기반 forwarding + LS/DV)에서 u → z는 `u-x-y-z`(cost 4).

| 하고 싶은 것 | 가능 여부 |
|---|---|
| u→z를 `u-v-w-z`로 보내기 | 건드릴 수 있는 건 **link weight(cost)**뿐. 원하는 경로가 계산되도록 거꾸로 맞춰야 함 |
| u→z를 두 경로에 나눠 보내기 | 불가. 목적지마다 table 한 줄 |
| w에서 z로 가는 파랑/빨강 traffic을 다른 길로 | 불가. 목적지만 보고 forwarding |

```
[ link cost ] ──> [ routing algorithm ] ──> forwarding table
```

- link weight가 **유일한 control knob**이고, 바꾸면 다른 traffic 경로까지 흔들림
- SDN의 generalized forwarding(match + action)이면 전부 가능

### 7-5. 4가지 핵심 특징 *(p.86)*

1. **flow 기반** generalized forwarding (예: OpenFlow)
2. **control plane과 data plane 분리**
3. control 기능이 switch **바깥**에 있음
4. control application이 **programmable** (routing, access control, load balancing 등)

### 7-6. 3층 구조 *(p.87~89)*

```
   network-control apps      routing, access control, load balancing   "두뇌"
          │  northbound API
   SDN controller            network OS, 전체 상태 유지
          │  southbound API (OpenFlow 등)
   SDN switches              빠르고 단순한 hardware
```

| 층 | 핵심 |
|---|---|
| **data-plane switch** | 단순한 범용 switch. match+action을 hardware로 처리. table은 controller 감독하에 설치. API가 무엇을 제어할 수 있는지 정의 |
| **controller** | network 상태 유지. 위로 northbound, 아래로 southbound. 성능·확장성·fault tolerance·robustness를 위해 **분산 system**으로 구현 |
| **control app** | 실제 판단을 하는 두뇌. controller의 API로 구현. **unbundled**: router 업체나 controller와 별개인 제3자가 제공 가능 |

**controller는 정보 수집 + 명령 전달, app은 판단.** app은 controller 안이 아니라 그 위에 있고, 둘을 합친 것이 control plane.

```
switch → controller : "link 끊겼어"          (수집)
controller → app    : "상태 바뀌었어, 봐줘"
app → controller    : "그럼 이 길로 돌려"     (판단)
controller → switch : flow table 수정        (전달)
```

### 7-7. Controller 내부 *(p.90)*

```
interface layer        app에게 주는 abstraction: network graph, RESTful API, intent
network-wide state     link/switch/host 정보, flow table, 통계 → 분산 database
communication          switch와 통신: OpenFlow, SNMP 등
```

### 7-8. OpenFlow protocol *(p.91~93)*

**OpenFlow protocol**: controller와 switch 사이에서 message를 주고받는 protocol.

- **TCP** 사용, 암호화는 선택
- table의 action을 지정하는 **OpenFlow API와는 별개**
- message 세 부류: controller→switch, switch→controller(asynchronous), symmetric(기타)

| 방향 | message | 하는 일 |
|---|---|---|
| controller → switch | features | switch 기능을 물어봄 |
| | configure | 설정 조회/변경 |
| | **modify-state** | flow table entry 추가·삭제·수정 |
| | **packet-out** | 이 packet을 특정 port로 내보내라 |
| switch → controller | **packet-in** | packet을 controller에게 넘김 |
| | flow-removed | table entry가 삭제됨 |
| | port status | port 상태가 변함 |

- **flow-removed**: flow table의 규칙 한 줄이 없어졌다는 알림
- **port status**: port(link가 꽂힌 자리) 상태가 변했다는 알림. link가 끊긴 순간 table 규칙은 아직 그대로
- 운영자가 이 message를 직접 만들지 않고 controller의 상위 abstraction을 사용

### 7-9. control/data plane 상호작용 예: link 고장 *(p.94~95)*

| 순서 | 일어나는 일 |
|---|---|
| 1 | s1이 **port status** message로 link 고장을 알림 |
| 2 | controller가 link 상태 정보를 갱신 |
| 3 | Dijkstra app이 호출됨 (link 상태가 바뀌면 불러 달라고 미리 등록) |
| 4 | app이 controller의 network graph, link-state 정보를 읽어 새 route 계산 |
| 5 | controller의 flow table 계산 구성요소와 함께 새 table 생성 |
| 6 | 바뀌어야 하는 switch들에 OpenFlow로 설치 (**modify-state**) |

per-router 방식과 달리 switch는 계산하지 않고, 알리고 받아서 적용할 뿐.

### 7-10. 실제 controller들 *(p.96~98)*

| controller | 알아둘 점 |
|---|---|
| **Google ORION** | Google의 datacenter(Jupiter)와 WAN(B4)용. routing(intradomain, iBGP)과 traffic engineering을 core 위의 app으로 구현. 관리는 pub-sub 분산 microservice, switch 통신은 OpenFlow |
| **OpenDaylight (ODL)** | **SAL(Service Abstraction Layer)**이 내부·외부 app과 service를 연결. southbound에 OpenFlow, NETCONF, SNMP, OVSDB |
| **ONOS** | **intent framework**: "어떻게"가 아니라 "**무엇**"을 원하는지만 명세. app이 controller와 분리. **분산 core** 강조(신뢰성, 복제, 성능 확장) |

### 7-11. 남은 과제 *(p.99)*

- control plane을 믿을 만하고, 확장 가능하고, 안전한 분산 system으로 만들기
- real-time, 초고신뢰, 초보안 같은 특수 목적 요구 맞추기
- 인터넷 규모로 확장 (단일 AS를 넘어서)
- 5G cellular network에서 SDN이 핵심

### 7-12. 전통 protocol의 미래 *(p.100)*

- SDN은 "중앙에서 계산"의 한 예일 뿐
- **congestion control**도 router가 혼잡도를 보고하면 controller가 sender 속도를 정해 주는 식을 상상할 수 있음
- 기능을 SDN으로 할지 protocol로 할지가 어떻게 바뀔지는 열린 질문

---

## 8. ICMP *(p.101~103)*

### 8-1. ICMP *(p.102)*

**ICMP (Internet Control Message Protocol)**: host와 router가 network 계층의 상태·오류 정보를 서로 알려주는 protocol.

- 용도: error 보고(도달 불가 등), echo request/reply(ping)
- IP **"위"**에 있음. ICMP message는 IP datagram에 실려 감
- 구성: **type, code** + 오류를 낸 IP datagram의 **처음 8 bytes**

| type | code | 뜻 |
|---|---|---|
| **0** | 0 | echo reply (ping 응답) |
| **3** | 0 / 1 | network / host unreachable |
| **3** | 2 / **3** | protocol / **port** unreachable |
| **3** | 6 / 7 | network / host unknown |
| 4 | 0 | source quench (혼잡 제어용, 안 씀) |
| **8** | 0 | echo request (ping) |
| 9 | 0 | route advertisement |
| 10 | 0 | router discovery |
| **11** | 0 | **TTL expired** |
| 12 | 0 | bad IP header |

### 8-2. Traceroute *(p.103)*

**traceroute**: TTL을 1부터 하나씩 늘려 보내서 경로 위의 router를 차례로 알아내는 도구.

TTL은 router를 지날 때마다 1씩 줄고, 0이 되면 버려지는 IP header field.

```
source        R1          R2          R3        destination
  │ TTL=1 ───> ✗ 버림
  │ <──── ICMP type 11
  │ TTL=2 ─────────────> ✗ 버림
  │ <──────────────── ICMP type 11
  │ ...
```

- **UDP segment**를 TTL 값마다 **3개씩**(probe) 보냄
- n번째 묶음은 n번째 router에서 버려지고, router가 type 11, code 0을 돌려줌
- router의 이름·IP를 알 수 있고 source는 **RTT**를 기록
- destination에 도착하면: 아무도 안 쓸 법한 port라서 **port unreachable (type 3, code 3)**을 돌려줌

| 받은 ICMP | 뜻 |
|---|---|
| type 11, code 0 | 중간 router, 계속 |
| type 3, code 3 | 목적지 도착, 멈춤 |

Windows의 `tracert`처럼 echo request를 쓰는 구현은 echo reply(0/0)로 도착을 알지만, 수업 범위는 UDP 방식.

---

## 9. Network management *(p.104~116)*

### 9-1. 정의와 구성 *(p.105~106)*

**network management**: network와 그 자원을 감시·설정·제어해서, 합리적인 비용으로 성능과 QoS 요구를 맞추도록 hardware, software, 사람을 배치하고 조율하는 일.

AS 하나에 수천 개의 구성요소가 맞물려 있어서 비행기나 원자력 발전소처럼 감시와 제어가 필요함.

```
 managing server/controller (+ 사람인 network manager)
        │  network management protocol
   ┌────┴─────────┐
 managed device   managed device
 (agent + data)   (agent + data)
```

data = device의 상태: configuration data, operational data, 통계

### 9-2. 운영자의 접근 방식 3가지 *(p.107)*

- 아래로 갈수록 최신방법

| 방식 | 설명 |
|---|---|
| **CLI** | ssh 등으로 접속해 장비 하나씩 직접 명령 |
| **SNMP / MIB** | SNMP로 장비의 MIB 데이터를 조회·설정 |
| **NETCONF / YANG** | 더 추상적. network 전체, 여러 장비의 설정 관리 |

### 9-3. SNMP *(p.108~110)*

**SNMP (Simple Network Management Protocol)**: managing server와 device의 agent가 관리 정보를 주고받는 protocol.

- **request/response**: server가 묻고 agent가 답함
- **trap**: agent가 먼저 server에게 알림 (예외 상황)

| message | 방향 | 기능 |
|---|---|---|
| GetRequest | manager → agent | 데이터 하나 |
| GetNextRequest | manager → agent | 목록의 다음 것 |
| GetBulkRequest | manager → agent | 덩어리로 |
| SetRequest | manager → agent | MIB 값 설정 |
| Response | agent → manager | 요청에 대한 응답 |
| Trap | agent → manager | 예외 사건 알림 |

message 형식 *(p.110)*
```
Get/Set (type 0~3): PDU type | Request ID | Error Status(0~5) | Error Index | Name,Value ...
Trap    (type 4):   PDU type | Enterprise | Agent Addr | Trap Type(0~7) | Specific code | Time stamp | Name,Value ...
```

### 9-4. MIB *(p.111)*

**MIB (Management Information Base)**: managed device의 operational data(일부 configuration)를 모아 둔 것.

- MIB module 단위. RFC 정의 400개, 업체 전용은 훨씬 많음
- 정의 언어는 **SMI (Structure of Management Information)**

| Object ID | Name | 뜻 |
|---|---|---|
| 1.3.6.1.2.1.7.1 | UDPInDatagrams | 전달된 datagram 수 (32-bit counter) |
| 1.3.6.1.2.1.7.2 | UDPNoPorts | 해당 port에 app이 없어 못 전달한 수 |
| 1.3.6.1.2.1.7.3 | UDInErrors | 그 밖의 이유로 못 전달한 수 |
| 1.3.6.1.2.1.7.4 | UDPOutDatagrams | 보낸 datagram 수 |
| 1.3.6.1.2.1.7.5 | udpTable | 사용 중인 port마다 entry 하나 (SEQUENCE) |

### 9-5. NETCONF *(p.112~115)*

**NETCONF**: managing server가 원격 장비의 설정을 능동적으로 조회·변경·활성화하는 protocol.

- **RPC** 방식, message는 **XML**, **TLS** 같은 안전하고 신뢰성 있는 transport 위
- 여러 장비에 걸친 **atomic commit** (전부 적용되거나 전부 안 되거나)
- operational data·통계 조회, notification 구독

흐름 *(p.113)*
```
<hello> (capability 교환) → <rpc> / <rpc-reply> 반복
→ <notification> (agent → server) → <close-session>
```

| operation | 하는 일 |
|---|---|
| `<get-config>` | configuration 조회 |
| `<get>` | configuration + operational state 둘 다 조회 |
| `<edit-config>` | 설정 변경. 응답은 `<ok>` 또는 error와 rollback |
| `<lock>`, `<unlock>` | 설정 저장소를 잠가 다른 NETCONF/SNMP/CLI 변경을 막음 |
| `<create-subscription>`, `<notification>` | 사건 알림 구독 |

예시 *(p.115)*
```xml
<rpc message-id="101" xmlns="urn:ietf:params:xml:ns:netconf:base:1.0">
    <edit-config>
        <target><running/></target>
        <config>
            <top xmlns="http://example.com/schema/1.2/config">
                <interface>
                    <name>Ethernet0/0</name>
                    <mtu>1500</mtu>
                </interface>
            </top>
        </config>
    </edit-config>
</rpc>
```
실행 중인(running) 설정에서 Ethernet0/0의 MTU를 1500으로 바꾸라는 뜻.

### 9-6. YANG *(p.116)*

**YANG**: NETCONF가 다루는 데이터의 구조·문법·의미를 정의하는 data modeling language.

- SMI처럼 내장 data type이 있음
- YANG 정의로부터 XML 문서를 생성할 수 있음
- data 사이의 **제약조건**을 표현해 설정의 correctness·consistency를 보장

SNMP ↔ MIB ↔ SMI, NETCONF ↔ YANG으로 짝지어 기억.

---

## 10. Summary *(p.117~118)*

- control plane 방식: per-router(전통) / logically centralized(SDN)
- routing algorithm: LS, DV → 인터넷 구현은 OSPF, BGP
- SDN controller: ODL, ONOS
- ICMP, network management
- 다음은 link layer

---

## Self-study

- y가 새로 계산한 x까지의 cost 6에서 시작해 y와 z가 번갈아 다시 계산하면 값이 어떻게 변하고, 언제 멈춰? 멈췄을 때 y와 z의 최종 cost는?
- AS1 안의 router가 AS1 바깥 목적지 X로 packet을 보내야 해. intra-AS routing(OSPF)만으로는 부족한 이유와, OSPF가 그래도 맡는 역할은 뭐야?
- Chapter 5를 네 말로 요약해봐. 1) forwarding table을 채우는 두 가지 방식 2) AS 안과 AS 사이에서 쓰는 routing protocol과 각각 뭘 중요하게 보는지 3) ICMP는 어디에 쓰는지
