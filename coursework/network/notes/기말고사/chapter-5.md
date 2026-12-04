# Chapter 5: Network Layer: Control Plane

```dataviewjs
await dv.view("02.Area/archive/coursework/_nav")
```

*Computer Networking: A Top-Down Approach, 8th ed. (Kurose & Ross)*

이 자료는 슬라이드 우측 하단에 "Network Layer: 5-N" 형식의 쪽번호가 있어, 아래 `p.N`은 그 N을 그대로 가리킨다. (쪽번호가 인쇄되지 않은 슬라이드는 앞뒤 슬라이드에서 이어 센 값이고, 일부 SDN·ICMP 슬라이드는 "4-N"으로 잘못 인쇄돼 있지만 N은 그대로 따른다. Dijkstra 예제 애니메이션은 p.15~26 범위로 표시한다.)

## 1. Control Plane 개요 *(p.2~6)*

### 목표와 로드맵 *(p.2~3)*
- 원리 이해: traditional routing algorithm, SDN controller, network management·configuration
- 인터넷에서의 구현: OSPF, BGP / OpenFlow, ODL·ONOS controller / ICMP(Internet Control Message Protocol) / SNMP, YANG/NETCONF
- 로드맵: introduction → routing protocols(link state, distance vector) → intra-ISP routing: OSPF → routing among ISPs: BGP → SDN control plane → ICMP → network management·configuration(SNMP, NETCONF/YANG)

### Network-layer functions *(p.4)*
- **forwarding**: packet을 router input에서 적절한 router output으로 옮기는 것 → **data plane**
- **routing**: packet이 source에서 destination까지 가는 경로를 결정하는 것 → **control plane**
- control plane을 구성하는 두 가지 방식
  - **per-router control** (traditional)
  - **logically centralized control** (SDN, software defined networking)

### Per-router control plane *(p.5)*
- 모든 router 각각에 들어 있는 개별 routing algorithm 구성요소들이 control plane에서 서로 상호작용
- 각 router의 routing algorithm이 자기 forwarding table을 만들고, data plane은 도착한 packet header 값(예: 0111)을 보고 output port(1, 2, 3)로 보냄

### SDN control plane *(p.6~7)*
- **Remote controller**가 forwarding table을 계산해서 router에 설치
- 각 router에는 **CA(control agent)**가 있어서 remote controller와 통신
- p.7: per-router control plane vs SDN control plane 비교 그림

## 2. Routing protocols *(p.8~11)*

### Routing protocol의 목표 *(p.9)*
- **Routing protocol goal**: router 네트워크를 통해 송신 host에서 수신 host까지의 "좋은" path(= route)를 결정하는 것
- **path**: packet이 처음 source host에서 최종 destination host까지 지나가는 router들의 순서열
- **"good"**: least "cost", "fastest", "least congested"
- routing은 네트워킹의 "top-10" challenge!

### Graph abstraction: link costs *(p.10)*
- **c_a,b**: a와 b를 직접 잇는 link의 cost
  - 예: c_w,z = 5, c_u,z = ∞ (직접 연결 안 됨)
- cost는 network operator가 정의: 항상 1일 수도, bandwidth에 반비례할 수도, congestion에 반비례할 수도 있음
- graph **G = (N, E)**
  - N: router 집합 = { u, v, w, x, y, z }
  - E: link 집합 = { (u,v), (u,x), (v,x), (v,w), (x,w), (x,y), (w,y), (w,z), (y,z) }
- 예제 그래프 link cost: u-v 2, u-x 1, u-w 5, v-x 2, v-w 3, x-w 3, x-y 1, w-y 1, w-z 5, y-z 2

### Routing algorithm classification *(p.11)*
- **global or decentralized information?**
  - **global**: 모든 router가 전체 topology와 link cost 정보를 가짐 → **"link state"** algorithm
  - **decentralized**: 반복적인 계산 + 이웃과의 정보 교환. router는 처음에 자기에 붙은 이웃까지의 link cost만 앎 → **"distance vector"** algorithm
- **How fast do routes change?**
  - **static**: route가 시간이 지나며 천천히 바뀜
  - **dynamic**: route가 더 빨리 바뀜. 주기적 update 또는 link cost 변화에 반응해서 update

## 3. Link State: Dijkstra's algorithm *(p.12~30)*

### Dijkstra's link-state routing algorithm 개요 *(p.13)*
- **centralized**: network topology와 link cost를 모든 node가 앎
  - "link state broadcast"로 달성
  - 모든 node가 같은 정보를 가짐
- 한 node("source")에서 다른 모든 node까지의 least cost path를 계산 → 그 node의 forwarding table이 나옴
- **iterative**: k번 반복하면 k개 destination까지의 least cost path를 앎
- notation
  - **c_x,y**: node x에서 y로 가는 direct link cost. 직접 이웃이 아니면 ∞
  - **D(v)**: source에서 destination v까지 least-cost-path cost의 현재 추정값
  - **p(v)**: source에서 v까지 경로상의 predecessor node(직전 node)
  - **N'**: least-cost-path가 확정된 node 집합

### 알고리즘 *(p.14)*
```
1  Initialization:
2    N' = {u}                    /* compute least cost path from u to all other nodes */
3    for all nodes v
4      if v adjacent to u        /* u initially knows direct-path-cost only to direct neighbors */
5        then D(v) = cu,v        /* but may not be minimum cost! */
6      else D(v) = ∞
7
8  Loop
9    find w not in N' such that D(w) is a minimum
10   add w to N'
11   update D(v) for all v adjacent to w and not in N' :
12     D(v) = min ( D(v), D(w) + cw,v )
13   /* new least-path-cost to v is either old least-cost-path to v or known
14      least-cost-path to w plus direct-cost from w to v */
15 until all nodes in N'
```

### 예제 1 *(p.15~27)*
그래프: p.10의 u, v, w, x, y, z 그래프, source = u

| Step | N' | D(v),p(v) | D(w),p(w) | D(x),p(x) | D(y),p(y) | D(z),p(z) |
|---|---|---|---|---|---|---|
| 0 | u | 2,u | 5,u | 1,u | ∞ | ∞ |
| 1 | ux | 2,u | 4,x | | 2,x | ∞ |
| 2 | uxy | 2,u | 3,y | | | 4,y |
| 3 | uxyv | | 3,y | | | 4,y |
| 4 | uxyvw | | | | | 4,y |
| 5 | uxyvwz | | | | | |

- Step 0 (Initialization): u에 인접한 모든 a에 대해 D(a) = c_u,a
- Step 1: D가 최소인 x(1)를 N'에 추가하고 x의 이웃 갱신
  - D(v) = min(D(v), D(x) + c_x,v) = min(2, 1+2) = 2
  - D(w) = min(D(w), D(x) + c_x,w) = min(5, 1+3) = 4
  - D(y) = min(D(y), D(x) + c_x,y) = min(∞, 1+1) = 2
- Step 2: y 추가 (v와 동률 2 → 임의 선택)
  - D(w) = min(D(w), D(y) + c_y,w) = min(4, 2+1) = 3
  - D(z) = min(D(z), D(y) + c_y,z) = min(∞, 2+2) = 4
- Step 3: v 추가
  - D(w) = min(D(w), D(v) + c_v,w) = min(3, 2+3) = 3
- Step 4: w 추가
  - D(z) = min(D(z), D(w) + c_w,z) = min(4, 3+5) = 4
- Step 5: z 추가 → 모든 node가 N'에 들어가서 종료

**결과** *(p.27)*
- least-cost-path tree (u 기준): u→v, u→x→y→w, y→z
- u의 forwarding table

| destination | outgoing link |
|---|---|
| v | (u,v) |
| x | (u,x) |
| y | (u,x) |
| w | (u,x) |
| z | (u,x) |

- v는 u에서 직접 가고, 나머지 모든 destination은 x를 경유

### 예제 2 *(p.28)*
그래프 link cost: u-v 7, u-w 3, u-x 5, v-w 3, v-y 4, w-x 4, w-y 8, x-y 7, x-z 9, y-z 2

| Step | N' | D(v),p(v) | D(w),p(w) | D(x),p(x) | D(y),p(y) | D(z),p(z) |
|---|---|---|---|---|---|---|
| 0 | u | 7,u | 3,u | 5,u | ∞ | ∞ |
| 1 | uw | 6,w | | 5,u | 11,w | ∞ |
| 2 | uwx | 6,w | | | 11,w | 14,x |
| 3 | uwxv | | | | 10,v | 14,x |
| 4 | uwxvy | | | | | 12,y |
| 5 | uwxvyz | | | | | |

- notes
  - predecessor node를 역추적해서 least-cost-path tree를 만든다
  - 동률(tie)이 있을 수 있고, 임의로 깨도 된다

### Dijkstra's algorithm: discussion *(p.29)*
- **algorithm complexity** (n nodes)
  - n번의 각 iteration마다 N'에 없는 모든 node w를 확인해야 함
  - n(n+1)/2번 비교: **O(n²)** complexity
  - 더 효율적인 구현이면 O(n log n) 가능
- **message complexity**
  - 각 router는 자기 link state 정보를 다른 n개 router에 broadcast해야 함
  - 효율적인 broadcast algorithm: 한 source의 broadcast message를 퍼뜨리는 데 O(n) link crossing
  - 각 router의 message가 O(n)개 link를 지나므로 전체 message complexity: **O(n²)**

### Dijkstra's algorithm: oscillations possible *(p.30)*
- link cost가 traffic volume에 따라 달라지면 **route oscillation**(경로 진동) 발생 가능
- 예시 시나리오
  - destination a로 routing, d, c, e로 들어오는 traffic rate가 각각 1, e(<1), 1
  - link cost는 방향성이 있고(directional) volume에 따라 달라짐
- 진행
  - initially: d→a, c→b→a 등으로 traffic이 몰리며 cost가 결정됨 (예: d→a 1, b→a 1+e)
  - 그 cost로 새 routing을 찾으면 → 덜 붐비는 반대 방향으로 전부 몰림 → 새 cost 발생(2+e 등)
  - 다시 새 routing을 찾으면 → 또 반대로 몰림 → ... 계속 반복(진동)

## 4. Distance Vector algorithm *(p.31~52)*

### Bellman-Ford equation *(p.32)*
- Bellman-Ford(BF) equation(dynamic programming)에 기반
- **D_x(y)**: x에서 y까지의 least-cost path cost
- **D_x(y) = min_v { c_x,v + D_v(y) }**
  - min은 x의 모든 이웃 v에 대해 취함
  - c_x,v: x에서 v로 가는 direct link cost
  - D_v(y): v가 추정한 y까지의 least-cost-path cost

### Bellman-Ford Example *(p.33)*
- u의 이웃 x, v, w가 destination z에 대해 D_v(z) = 5, D_x(z) = 3, D_w(z) = 3을 알고 있다고 하자
- D_u(z) = min { c_u,v + D_v(z), c_u,x + D_x(z), c_u,w + D_w(z) } = min {2 + 5, 1 + 3, 5 + 3} = 4
- 최솟값을 만든 node(x)가 destination(z)까지의 추정 least-cost path에서 **next hop**

### Distance vector algorithm: key idea *(p.34)*
- 때때로 각 node가 자신의 distance vector 추정값을 이웃에게 보냄
- x가 어떤 이웃으로부터 새 DV 추정값을 받으면, B-F equation으로 자기 DV를 갱신
  - D_x(y) ← min_v { c_x,v + D_v(y) } for each node y ∊ N
- 약간의 자연스러운 조건 하에서, 추정값 D_x(y)는 실제 least cost d_x(y)로 수렴(converge)

### Distance vector algorithm: 각 node의 동작 *(p.35)*
- 각 node:
  1. wait for (local link cost 변화 또는 이웃의 message)
  2. 이웃으로부터 받은 DV로 DV 추정값 재계산
  3. 어떤 destination으로의 DV라도 바뀌었으면 이웃에게 notify
- **iterative, asynchronous**: 각 local iteration은 다음에 의해 발생
  - local link cost 변화
  - 이웃의 DV update message
- **distributed, self-stopping**: 각 node는 자기 DV가 바뀔 때만 이웃에게 알림
  - 이웃들은 필요할 때만 그들의 이웃에게 알림
  - notification을 받지 않으면 아무 동작도 하지 않음!

### Distance vector: example *(p.36~43)*
- 그래프 (3×3 grid, a~i): a-b 8, b-c 1, a-d 1, b-e 1, d-e 1, e-f 1, d-g 1, e-h 1, f-i 1, g-h 1, h-i 1
  - 몇 가지 비대칭: c-f 사이 link 없음(missing link), a-b는 cost가 큼(larger cost, 8)
- **t=0** *(p.36)*
  - 모든 node는 가장 가까운 이웃까지의 거리 추정값만 가짐
  - 모든 node가 자기 local distance vector를 이웃에게 보냄
  - 예: DV in a: D_a(a)=0, D_a(b)=8, D_a(c)=∞, D_a(d)=1, D_a(e)~D_a(i)=∞
- **t=1** *(p.37~39)*, **t=2** *(p.40~42)*: 모든 node가
  - 이웃으로부터 distance vector를 받고
  - 새 local distance vector를 계산하고
  - 새 local distance vector를 이웃에게 보냄
- … 이런 식으로 계속 반복 *(p.43)*

### Distance vector example: computation *(p.44~48)*
- t=1 시점의 DV들
  - DV in a: D_a(a)=0, D_a(b)=8, D_a(d)=1, 나머지 ∞
  - DV in b: D_b(a)=8, D_b(c)=1, D_b(e)=1, D_b(d)=D_b(f)=D_b(g)=D_b(h)=D_b(i)=∞
  - DV in c: D_c(b)=1, D_c(c)=0, 나머지 ∞
  - DV in e: D_e(b)=1, D_e(d)=1, D_e(e)=0, D_e(f)=1, D_e(h)=1, 나머지 ∞
- **b가 a, c, e로부터 DV를 받아 계산** *(p.44~45)*
  - D_b(a) = min{c_b,a+D_a(a), c_b,c+D_c(a), c_b,e+D_e(a)} = min{8, ∞, ∞} = 8
  - D_b(c) = min{c_b,a+D_a(c), c_b,c+D_c(c), c_b,e+D_e(c)} = min{∞, 1, ∞} = 1
  - D_b(d) = min{c_b,a+D_a(d), c_b,c+D_c(d), c_b,e+D_e(d)} = min{9, ∞, 2} = 2
  - D_b(e) = min{c_b,a+D_a(e), c_b,c+D_c(e), c_b,e+D_e(e)} = min{∞, ∞, 1} = 1
  - D_b(f) = min{c_b,a+D_a(f), c_b,c+D_c(f), c_b,e+D_e(f)} = min{∞, ∞, 2} = 2
  - D_b(g) = min{c_b,a+D_a(g), c_b,c+D_c(g), c_b,e+D_e(g)} = min{∞, ∞, ∞} = ∞
  - D_b(h) = min{c_b,a+D_a(h), c_b,c+D_c(h), c_b,e+D_e(h)} = min{∞, ∞, 2} = 2
  - D_b(i) = min{c_b,a+D_a(i), c_b,c+D_c(i), c_b,e+D_e(i)} = min{∞, ∞, ∞} = ∞
  - → 새 DV in b: D_b(a)=8, D_b(c)=1, D_b(d)=2, D_b(e)=1, D_b(f)=2, D_b(g)=∞, D_b(h)=2, D_b(i)=∞
- **c가 b로부터 DV를 받아 계산** *(p.46~47)*
  - D_c(a) = min{c_c,b+D_b(a)} = 1 + 8 = 9
  - D_c(b) = min{c_c,b+D_b(b)} = 1 + 0 = 1
  - D_c(d) = min{c_c,b+D_b(d)} = 1 + ∞ = ∞
  - D_c(e) = min{c_c,b+D_b(e)} = 1 + 1 = 2
  - D_c(f) = D_c(g) = D_c(h) = D_c(i) = 1 + ∞ = ∞
  - → 새 DV in c: D_c(a)=9, D_c(b)=1, D_c(c)=0, D_c(e)=2, 나머지 ∞ (슬라이드 결과 박스에는 D_c(d)=2, D_c(e)=∞로 찍혀 있으나 위 계산식 기준으로는 D_c(d)=∞, D_c(e)=2)
  - 온라인 interactive exercise: http://gaia.cs.umass.edu/kurose_ross/interactive/
- **e가 b, d, f, h로부터 DV를 받아 계산** *(p.48)*
  - DV in d: D_d(a)=1, D_d(d)=0, D_d(e)=1, D_d(g)=1, 나머지 ∞
  - DV in f: D_f(e)=1, D_f(f)=0, D_f(i)=1, 나머지 ∞
  - DV in h: D_h(e)=1, D_h(g)=1, D_h(h)=0, D_h(i)=1, 나머지 ∞
  - DV in b: (t=0 값) D_b(a)=8, D_b(c)=1, D_b(e)=1, 나머지 ∞
  - Q: t=1에서 e가 새로 계산하는 DV는?

### Distance vector: state information diffusion *(p.49)*
- 반복적인 통신·계산 단계가 정보를 네트워크 전체로 퍼뜨림(diffuse)
  - t=0: c의 상태는 c에만 있음
  - t=1: c의 t=0 상태가 b로 전파되어, 1 hop 거리(b)까지의 DV 계산에 영향을 줄 수 있음
  - t=2: 2 hop 거리, 즉 b에 더해 a, e까지 영향
  - t=3: 3 hop 거리, 즉 d, f, h까지 영향
  - t=4: 4 hop 거리, 즉 g, i까지 영향

### Distance vector: link cost changes — good news *(p.50)*
- 그래프: x-y 4, y-z 1, x-z 50 → x-y가 **4에서 1로** 감소
- link cost 변화 시:
  - node가 local link cost 변화를 감지
  - routing 정보 갱신, local DV 재계산
  - DV가 바뀌면 이웃에게 notify
- **"good news travels fast"**
  - t0: y가 link cost 변화를 감지, 자기 DV를 갱신하고 이웃에게 알림
  - t1: z가 y로부터 update를 받아 자기 DV 갱신, x까지의 새 least cost를 계산하고 이웃에게 DV 전송
  - t2: y가 z의 update를 받아 DV 갱신. y의 least cost는 바뀌지 않으므로 y는 z에게 message를 보내지 않음

### Distance vector: link cost changes — bad news *(p.51)*
- 그래프: x-y가 **4에서 60으로** 증가 (y-z 1, x-z 50)
- **"bad news travels slow"** – **count-to-infinity problem**
  - y는 x로의 direct link가 새 cost 60인 걸 봤지만, z가 cost 5짜리 path가 있다고 말했었음. 그래서 y는 "x까지 새 cost는 z 경유 6"이라고 계산하고, z에게 x까지 cost 6이라고 알림
  - z는 y 경유 x까지의 path가 새 cost 6이 된 걸 알고, "x까지 새 cost는 y 경유 7"이라고 계산, y에게 7이라고 알림
  - y는 z 경유 x까지의 path가 7이 된 걸 알고, "x까지 새 cost는 8"이라고 계산, z에게 8이라고 알림
  - z는 y 경유 path가 8이 된 걸 알고, "x까지 새 cost는 y 경유 9"라고 계산, y에게 9라고 알림
  - … (계속)
- 해결책은 교재 참고. 분산 알고리즘은 까다롭다(tricky)!

### Comparison of LS and DV algorithms *(p.52)*
- **message complexity**
  - LS: n개 router, O(n²) message 전송
  - DV: 이웃끼리만 교환, 수렴 시간은 상황에 따라 다름
- **speed of convergence**
  - LS: O(n²) algorithm, O(n²) message. oscillation 가능
  - DV: 수렴 시간 다양. routing loop 가능, count-to-infinity problem
- **robustness**: router가 오작동하거나 장악(compromised)되면?
  - LS: router가 잘못된 **link** cost를 광고할 수 있음. 하지만 각 router는 **자기 table만** 계산
  - DV: router가 잘못된 **path** cost를 광고할 수 있음("나는 모든 곳으로 가는 아주 싼 path가 있어"): **black-holing**. 각 router의 DV가 다른 router들에 의해 사용되므로 **error가 네트워크 전체로 전파**

## 5. Intra-ISP routing: OSPF *(p.53~60)*

### Making routing scalable *(p.54)*
- 지금까지의 routing 공부는 이상화(idealized)된 것
  - 모든 router가 동일
  - 네트워크가 "flat"
  - … 실제로는 사실이 아님
- **scale**: destination이 수십억 개
  - 모든 destination을 routing table에 저장할 수 없음!
  - routing table 교환만으로 link가 마비(swamp)될 것!
- **administrative autonomy**
  - Internet: network of networks
  - 각 네트워크 관리자는 자기 네트워크의 routing을 직접 통제하고 싶어할 수 있음

### Internet approach to scalable routing *(p.55)*
- router들을 **"autonomous systems"(AS)** (a.k.a. "domains")라는 region으로 묶음(aggregate)
- **intra-AS** (aka "intra-domain"): 같은 AS("network") 안 router들 간의 routing
  - AS 안의 모든 router는 같은 intra-domain protocol을 돌려야 함
  - 서로 다른 AS의 router는 서로 다른 intra-domain routing protocol을 돌릴 수 있음
  - **gateway router**: 자기 AS의 "edge"에 위치, 다른 AS의 router로 가는 link를 가짐
- **inter-AS** (aka "inter-domain"): AS들 사이의 routing
  - gateway가 inter-domain routing을 수행 (intra-domain routing도 함께 수행)

### Interconnected ASes *(p.56)*
- forwarding table은 intra-AS와 inter-AS routing algorithm이 함께 구성
  - intra-AS routing: AS 내부 destination에 대한 entry 결정
  - inter-AS & intra-AS: 외부 destination에 대한 entry 결정
- 그림: AS1(1a, 1b, 1c, 1d), AS2(2a, 2b, 2c), AS3(3a, 3b, 3c), 각 AS 내부는 intra-AS routing, AS 사이(1c-3a, 1b-2a 등)는 inter-AS routing

### Inter-AS routing: a role in intradomain forwarding *(p.57)*
- AS1의 router가 AS1 밖으로 가는 datagram을 받았다면:
  - router는 packet을 AS1의 gateway router로 forward해야 하는데, 어느 gateway로?
- AS1의 inter-domain routing이 해야 할 일:
  1. 어떤 destination이 AS2를 통해, 어떤 destination이 AS3를 통해 도달 가능한지 학습
  2. 이 reachability 정보를 AS1의 모든 router에 전파

### Intra-AS routing: routing within an AS *(p.58)*
- 가장 흔한 intra-AS routing protocol
  - **RIP**: Routing Information Protocol [RFC 1723]
    - classic DV: 30초마다 DV 교환
    - 더 이상 널리 쓰이지 않음
  - **EIGRP**: Enhanced Interior Gateway Routing Protocol
    - DV 기반
    - 수십 년간 Cisco 독점이었다가 2013년에 공개됨 [RFC 7868]
  - **OSPF**: Open Shortest Path First [RFC 2328]
    - link-state routing
    - IS-IS protocol(ISO 표준, RFC 표준 아님)은 OSPF와 본질적으로 같음

### OSPF (Open Shortest Path First) routing *(p.59)*
- **"open"**: 공개적으로 이용 가능(publicly available)
- **classic link-state**
  - 각 router가 OSPF link-state advertisement를 AS 전체의 다른 모든 router에게 flood (TCP/UDP가 아니라 **IP 위에서 직접**)
  - 여러 link cost metric 가능: bandwidth, delay
  - 각 router가 전체 topology를 가지고, Dijkstra's algorithm으로 forwarding table 계산
- **security**: 모든 OSPF message는 인증됨(authenticated) — 악의적 침입 방지

### Hierarchical OSPF *(p.60)*
- **two-level hierarchy**: local area, backbone
  - link-state advertisement는 area 안에서만, 또는 backbone 안에서만 flood
  - 각 node는 자기 area의 topology는 자세히 알고, 다른 destination으로는 방향만 앎
- **area border routers**: 자기 area 안 destination까지의 거리를 "요약(summarize)"해서 backbone에 광고
- **local routers (internal routers)**:
  - area 안에서만 LS flood
  - area 내부 routing 계산
  - 바깥으로 가는 packet은 area border router를 통해 forward
- **backbone router**: backbone으로 제한된 OSPF를 돌림
- **boundary router**: 다른 AS와 연결

## 6. Routing among ISPs: BGP *(p.61~76)*

### Interconnected ASes *(p.62)*
- intra-AS (aka "intra-domain"): 같은 AS("network") 안 router들 간의 routing
- inter-AS (aka "inter-domain"): AS들 사이의 routing

### Internet inter-AS routing: BGP *(p.63)*
- **BGP (Border Gateway Protocol)**: 사실상(de facto) 표준 inter-domain routing protocol
  - "인터넷을 하나로 묶는 접착제(glue that holds the Internet together)"
- subnet이 자기 존재와 도달 가능한 destination을 인터넷 나머지에 광고할 수 있게 함: "I am here, here is who I can reach, and how"
- BGP가 각 AS에 제공하는 수단
  - 이웃 AS로부터 destination network reachability 정보 획득 (**eBGP**)
  - reachability 정보와 **policy**를 바탕으로 다른 네트워크로 가는 route 결정
  - reachability 정보를 AS 내부의 모든 router에 전파 (**iBGP**)
  - (이웃 네트워크에) destination reachability 정보 광고

### eBGP, iBGP connections *(p.64)*
- AS1(1a~1d), AS2(2a~2d), AS3(3a~3d)
- eBGP connectivity: AS 사이 gateway끼리(예: 1c-2a, 2c-3a)
- logical iBGP connectivity: AS 내부 router끼리
- **gateway router(예: 1c)는 eBGP와 iBGP protocol을 둘 다 돌림**

### BGP basics *(p.65)*
- **BGP session**: 두 BGP router("peers")가 semi-permanent **TCP connection** 위에서 BGP message를 교환
  - 서로 다른 destination network prefix로 가는 path를 광고 (BGP는 **"path vector" protocol**)
- AS3 gateway 3a가 AS2 gateway 2c에게 path **AS3, X**를 광고하면:
  - AS3가 AS2에게 datagram을 X 쪽으로 forward해 주겠다고 **약속(promise)**하는 것

### BGP protocol messages *(p.66)*
- BGP message는 peer 간 TCP connection 위에서 교환
- BGP messages [RFC 4371]:
  - **OPEN**: 원격 BGP peer로 TCP connection을 열고, 보내는 BGP peer를 인증
  - **UPDATE**: 새 path를 광고 (또는 옛 path를 철회(withdraw))
  - **KEEPALIVE**: UPDATE가 없을 때 connection을 유지. OPEN request에 대한 ACK 역할도 함
  - **NOTIFICATION**: 이전 msg의 error를 보고. connection을 닫는 데도 사용

### Path attributes and BGP routes *(p.67)*
- **BGP advertised route**: prefix + attributes
  - prefix: 광고되는 destination
  - 중요한 attribute 두 가지
    - **AS-PATH**: prefix 광고가 거쳐온 AS들의 리스트
    - **NEXT-HOP**: next-hop AS로 가는 특정 내부 AS router를 가리킴
- **policy-based routing**
  - route 광고를 받은 gateway는 **import policy**로 path를 수락/거절 (예: AS Y는 절대 경유하지 않음)
  - AS policy가 다른 이웃 AS에게 path를 광고할지 여부도 결정

### BGP path advertisement *(p.68)*
- AS2 router 2c가 AS3 router 3a로부터 path **AS3,X**를 받음 (eBGP)
- AS2 policy에 따라 2c가 path AS3,X를 수락하고, 모든 AS2 router에 전파 (iBGP)
- AS2 policy에 따라 AS2 router 2a가 AS1 router 1c에게 path **AS2,AS3,X**를 광고 (eBGP)

### BGP path advertisement: multiple paths *(p.69)*
- gateway router는 destination까지 여러 path를 학습할 수 있음
  - AS1 gateway router 1c가 2a로부터 path AS2,AS3,X를 학습
  - AS1 gateway router 1c가 3a로부터 path AS3,X를 학습
  - policy에 따라 1c는 path AS3,X를 선택하고, AS1 내부에 iBGP로 광고

### BGP: populating forwarding tables *(p.70~71)*
- 1a, 1b, 1d는 1c로부터 iBGP로 "X로 가는 path는 1c를 지난다"를 학습
- 1d에서: OSPF intra-domain routing상 1c로 가려면 interface 1 사용 → X로 가려면 interface 1 사용
  - 1d forwarding table: 1c → 1, X → 1
- 1a에서: OSPF intra-domain routing상 1c로 가려면 interface 2 사용 → X로 가려면 interface 2 사용 *(p.71)*
  - 1a forwarding table: 1c → 2, X → 2

### Hot potato routing *(p.72)*
- 2d가 iBGP로 X에 2a 경유 또는 2c 경유로 갈 수 있다고 학습
  - 2a 쪽 광고(1c로부터): AS1,AS3,X / 2c 쪽 광고(3a로부터): AS3,X
  - OSPF link weights: 2d-2a 201, 2d-2c 263, 2b-2c 112
- **hot potato routing**: intra-domain cost가 가장 작은 local gateway를 선택 (예: 2d는 X까지 AS hop이 더 많은데도 2a를 선택): inter-domain cost는 신경 쓰지 않음!

### BGP: achieving policy via advertisements *(p.73)*
- ISP는 자기 customer network로 오가는 traffic만 routing하고 싶음 (다른 ISP 간 transit traffic은 실어 나르고 싶지 않음 — 전형적인 "real world" policy)
- 구성: A, B, C는 provider network, w, x, y는 customer network
  - A가 path Aw를 B와 C에게 광고
  - B는 BAw를 C에게 광고하지 않기로 선택!
    - B는 CBAw로 routing해도 "수익"이 없음. C, A, w 중 누구도 B의 customer가 아니기 때문
    - C는 CBAw path를 알지 못함
  - C는 (B를 쓰지 않고) CAw로 w에 감

### BGP: achieving policy via advertisements (more) *(p.74)*
- 같은 policy (transit traffic 거부)
  - A, B, C는 provider network
  - x, w, y는 (provider network의) customer
  - x는 **dual-homed**: 두 네트워크(B, C)에 붙어 있음
  - 강제할 policy: x는 B에서 C로 가는 traffic이 자기를 경유하길 원하지 않음
    - … 그래서 x는 B에게 C로 가는 route를 광고하지 않음

### BGP route selection *(p.75)*
- router가 destination AS까지 여러 route를 학습하면 다음 기준으로 선택
  1. **local preference** value attribute: policy decision
  2. **shortest AS-PATH**
  3. **closest NEXT-HOP router**: hot potato routing
  4. 추가 기준(additional criteria)

### Why different Intra-, Inter-AS routing? *(p.76)*
- **policy**
  - inter-AS: 관리자가 자기 traffic이 어떻게 route되는지, 누가 자기 네트워크를 경유하는지 통제하고 싶어 함
  - intra-AS: 관리자가 하나이므로 policy가 덜 중요
- **scale**
  - hierarchical routing이 table 크기를 줄이고 update traffic을 줄임
- **performance**
  - intra-AS: performance에 집중할 수 있음
  - inter-AS: performance보다 policy가 우선

## 7. SDN control plane *(p.77~100)*

### Software defined networking (SDN) 배경 *(p.78)*
- Internet network layer는 역사적으로 분산된 per-router control 방식으로 구현됨
  - monolithic router가 switching hardware를 포함하고, 독점(proprietary) router OS(예: Cisco IOS)에서 인터넷 표준 protocol(IP, RIP, IS-IS, OSPF, BGP)의 독점 구현을 돌림
  - network layer 기능마다 다른 "middlebox": firewall, load balancer, NAT box, ..
- ~2005: network control plane을 다시 생각하자는 관심이 새로 일어남

### Per-router control plane vs SDN control plane *(p.79~80)*
- per-router: 모든 router 각각의 개별 routing algorithm 구성요소가 control plane에서 상호작용하며 forwarding table을 계산
- SDN: remote controller가 forwarding table을 계산해서 router에 설치 (각 router에 CA)

### Why a logically centralized control plane? *(p.81)*
- 네트워크 관리가 쉬움: router misconfiguration 방지, traffic flow 유연성 증가
- table 기반 forwarding(OpenFlow API 복습)이 router를 "programming"할 수 있게 함
  - centralized "programming"은 쉬움: table을 중앙에서 계산해서 배포
  - distributed "programming"은 어려움: 모든 router 각각에 구현된 분산 알고리즘(protocol)의 결과로 table을 계산
- control plane의 open(비독점) 구현
  - 혁신 촉진: "let 1000 flowers bloom"

### SDN analogy: mainframe to PC revolution *(p.82)*
- mainframe: Specialized Applications / Specialized Operating System / Specialized Hardware
  - **Vertically integrated**, closed, proprietary, slow innovation, small industry
- PC: 수많은 App / Open Interface / Windows or Linux or MAC OS / Open Interface / Microprocessor
  - **Horizontal**, open interfaces, rapid innovation, huge industry
- (Slide courtesy: N. McKeown)

### Traffic engineering: difficult with traditional routing *(p.83~85)*
- 그래프: p.10의 u, v, w, x, y, z 그래프
- Q: network operator가 u→z traffic을 uxyz 대신 **uvwz**로 흐르게 하고 싶다면? *(p.83)*
  - A: routing algorithm이 그에 맞춰 route를 계산하도록 link weight를 다시 정의해야 함 (또는 새 routing algorithm 필요)!
  - link weight가 유일한 control "knob": 통제력이 별로 없음!
- Q: u→z traffic을 uvwz와 uxyz로 **나눠서**(load balancing) 보내고 싶다면? *(p.84)*
  - A: 불가능 (또는 새 routing algorithm 필요)
- Q: w가 w→z로 가는 blue traffic과 red traffic을 **다르게** routing하고 싶다면? *(p.85)*
  - A: 불가능 (destination-based forwarding과 LS, DV routing으로는)
  - Chapter 4에서 배웠듯이 generalized forwarding과 SDN을 쓰면 원하는 어떤 routing이든 가능

### SDN의 4가지 핵심 특징 *(p.86)*
1. generalized **"flow-based" forwarding** (e.g., OpenFlow)
2. **control, data plane separation**
3. control plane 기능이 data-plane switch **외부에** 존재
4. **programmable** control applications (routing, access control, load balance, …)

### SDN 구성요소: Data-plane switches *(p.87)*
- 빠르고 단순한 commodity switch로, generalized data-plane forwarding(Section 4.4)을 hardware로 구현
- flow(forwarding) table은 controller의 감독 하에 계산·설치됨
- table 기반 switch control을 위한 API (e.g., OpenFlow)
  - 무엇이 controllable하고 무엇이 아닌지 정의
- controller와 통신하기 위한 protocol (e.g., OpenFlow)
- 구조: network-control applications → **northbound API** → SDN Controller(network operating system) → **southbound API** → SDN-controlled switches

### SDN 구성요소: SDN controller (network OS) *(p.88)*
- network state 정보 유지
- "위"의 network control application과 northbound API로 상호작용
- "아래"의 network switch와 southbound API로 상호작용
- performance, scalability, fault-tolerance, robustness를 위해 **distributed system**으로 구현

### SDN 구성요소: network-control apps *(p.89)*
- control의 "두뇌(brains)": SDN controller가 제공하는 하위 서비스·API를 이용해 control 기능을 구현
- **unbundled**: 3rd party가 제공할 수 있음. routing vendor나 SDN controller와 별개

### Components of SDN controller *(p.90)*
- **interface layer to network control apps**: abstractions API
  - Interface, abstractions for network control apps: network graph, RESTful API, intent, …
- **network-wide state management**: network link, switch, service의 상태: **distributed database**
  - statistics, flow tables, … / Link-state info, host info, switch info, …
  - Network-wide distributed, robust state management
- **communication**: SDN controller와 controlled switch 간 통신
  - OpenFlow, …, SNMP
  - Communication to/from controlled devices

### OpenFlow protocol *(p.91)*
- controller와 switch 사이에서 동작
- message 교환에 **TCP** 사용
  - 암호화는 선택(optional)
- OpenFlow message의 세 가지 class
  - controller-to-switch
  - asynchronous (switch to controller)
  - symmetric (misc.)
- OpenFlow API와는 구별됨
  - API는 generalized forwarding action을 지정하는 데 사용

### OpenFlow: controller-to-switch messages *(p.92)*
- **features**: controller가 switch feature를 query, switch가 응답
- **configure**: controller가 switch configuration parameter를 query/set
- **modify-state**: OpenFlow table의 flow entry를 add, delete, modify
- **packet-out**: controller가 이 packet을 switch의 특정 port로 내보낼 수 있음

### OpenFlow: switch-to-controller messages *(p.93)*
- **packet-in**: packet(과 그 control)을 controller로 넘김. controller의 packet-out message 참고
- **flow-removed**: switch에서 flow table entry가 삭제됨
- **port status**: port의 변화를 controller에 알림
- 다행히 network operator는 OpenFlow message를 직접 만들고 보내서 switch를 "programming"하지 않음. 대신 controller의 상위 수준 abstraction을 사용

### SDN: control/data plane interaction example *(p.94~95)*
- 구성: switch s1~s4, SDN controller(Link-state info, host info, switch info / statistics, flow tables / network graph, RESTful API, intent), 위에 Dijkstra's link-state routing app
1. link failure를 겪는 S1이 OpenFlow **port status** message로 controller에 알림
2. SDN controller가 OpenFlow message를 받고 link status 정보를 갱신
3. Dijkstra's routing algorithm application은 link status가 바뀔 때마다 호출되도록 미리 등록해 두었음. 호출됨
4. Dijkstra's routing algorithm이 controller 안의 network graph 정보, link state 정보에 접근해서 새 route를 계산
5. link state routing app이 SDN controller의 flow-table-computation 구성요소와 상호작용해서, 필요한 새 flow table을 계산 *(p.95)*
6. controller가 OpenFlow로 update가 필요한 switch에 새 table을 설치 *(p.95)*

### Google ORION SDN control plane *(p.96)*
- **ORION**: Google의 SDN control plane (NSDI'21). Google의 datacenter(Jupiter)와 wide area(B4) 네트워크의 control plane
- routing(intradomain, iBGP), traffic engineering: ORION core 위의 application으로 구현
- edge-edge flow 기반 control(e.g., CoFlow scheduling)로 계약 SLA 충족
- management: ORION core 안의 pub-sub distributed microservice, switch signaling/monitoring에는 OpenFlow
- Note: ORION은 Google 네트워크 내부의 intradomain service를 제공

### OpenDaylight (ODL) controller *(p.97)*
- 위: Network Orchestrations and Applications (Traffic Engineering, Firewalling, Load Balancing, …) → Northbound API
- REST/RESTCONF/NETCONF APIs
- Basic Network Functions: Topology processing, Switch mgr., Stats mgr., Forwarding rules mgr., Host Tracker / Enhanced Services: AAA, …
- config. and operational data store, messaging
- **Service Abstraction Layer (SAL)**: 내부·외부 application과 service를 서로 연결(interconnect)
- Southbound API: OpenFlow, NETCONF, SNMP, OVSDB

### ONOS controller *(p.98)*
- 위: Network Applications (Traffic Engineering, Firewalling, Load Balancing, …) → Northbound API
- northbound abstractions, protocols: REST, API, Intent
- ONOS distributed core: hosts, paths, flow rules, topology, devices, links, statistics
- southbound abstractions, protocols: device, link, host, flow, packet / OpenFlow, Netconf, OVSDB → Southbound API
- 특징
  - control app이 controller와 분리
  - **intent framework**: service의 상위 수준 명세 — how가 아니라 **what**
  - distributed core를 상당히 강조: service reliability, replication, performance scaling

### SDN: selected challenges *(p.99)*
- control plane 강화(hardening): dependable, reliable, performance-scalable, secure한 distributed system
  - 장애에 대한 robustness: control plane에 reliable distributed system의 강력한 이론 활용
  - dependability, security: 처음부터 "내장(baked in)"?
- mission-specific 요구사항을 만족하는 네트워크, protocol
  - e.g., real-time, ultra-reliable, ultra-secure
- Internet-scaling: 단일 AS를 넘어서
- SDN은 5G cellular network에서 핵심(critical)

### SDN and the future of traditional network protocols *(p.100)*
- SDN이 계산한 forwarding table vs router가 계산한 forwarding table
  - logically-centralized 계산 vs protocol 계산의 한 예일 뿐
- SDN이 계산하는 congestion control도 상상해 볼 수 있음
  - controller가 router가 (controller에) 보고한 congestion level을 바탕으로 sender rate를 설정
- 네트워크 기능 구현(SDN vs protocol)은 어떻게 진화할까?

## 8. ICMP: Internet Control Message Protocol *(p.101~103)*

### ICMP *(p.102)*
- **ICMP**: host와 router가 network 수준 정보를 주고받는 데 사용
  - error reporting: unreachable host, network, port, protocol
  - echo request/reply (ping이 사용)
- IP "위"의 network-layer:
  - ICMP message는 IP datagram에 실려 운반됨
- **ICMP message**: type, code + error를 일으킨 IP datagram의 처음 8 bytes

| Type | Code | description |
|---|---|---|
| 0 | 0 | echo reply (ping) |
| 3 | 0 | dest. network unreachable |
| 3 | 1 | dest host unreachable |
| 3 | 2 | dest protocol unreachable |
| 3 | 3 | dest port unreachable |
| 3 | 6 | dest network unknown |
| 3 | 7 | dest host unknown |
| 4 | 0 | source quench (congestion control - not used) |
| 8 | 0 | echo request (ping) |
| 9 | 0 | route advertisement |
| 10 | 0 | router discovery |
| 11 | 0 | TTL expired |
| 12 | 0 | bad IP header |

### Traceroute and ICMP *(p.103)*
- source가 destination으로 UDP segment 묶음(set)을 보냄 (각 set은 3 probes)
  - 1번째 set은 TTL=1, 2번째 set은 TTL=2, …
- n번째 set의 datagram이 n번째 router에 도착하면:
  - router가 datagram을 버리고 source에게 ICMP message(**type 11, code 0**: TTL expired)를 보냄
  - ICMP message에 router 이름과 IP address가 포함될 수 있음
- ICMP message가 source에 도착하면: RTT 기록
- **stopping criteria**
  - UDP segment가 결국 destination host에 도착
  - destination이 ICMP "port unreachable" message(**type 3, code 3**)를 반환
  - source가 멈춤

## 9. Network management, configuration *(p.104~116)*

### What is network management? *(p.105)*
- autonomous systems(aka "network"): 수천 개의 상호작용하는 hardware/software 구성요소
- monitoring, configuration, control이 필요한 다른 복잡한 시스템: jet airplane, nuclear power plant, 등
- 정의: "Network management includes the deployment, integration and coordination of the hardware, software, and human elements to monitor, test, poll, configure, analyze, evaluate, and control the network and element resources to meet the real-time, operational performance, and Quality of Service requirements at a reasonable cost."
  - (network management = 네트워크와 구성요소 자원을 monitor, test, poll, configure, analyze, evaluate, control하기 위해 hardware, software, 사람을 배치·통합·조정해서, 합리적 비용으로 실시간·운영 성능·QoS 요구사항을 만족시키는 것)

### Components of network management *(p.106)*
- **Managing server**: application. 보통 network manager(사람)가 loop 안에 있음
- **Managed device**: 관리·설정 가능한 hardware, software 구성요소를 가진 장비 (안에 agent와 data)
- **Data**: device "state" — configuration data, operational data, device statistics
- **Network management protocol**: managing server가 device를 query, configure, manage하는 데 사용. device가 managing server에게 data, event를 알리는 데 사용

### Network operator approaches to management *(p.107)*
- **CLI (Command Line Interface)**
  - operator가 개별 device에 직접 명령을 내림(타이핑, 스크립트) (e.g., via ssh)
- **SNMP/MIB**
  - operator가 Simple Network Management Protocol(SNMP)로 device data(MIB)를 query/set
- **NETCONF/YANG**
  - 더 추상적, network-wide, holistic
  - multi-device configuration management에 중점
  - YANG: data modeling language
  - NETCONF: YANG 호환 action/data를 원격 device로/에서/사이에서 전달

### SNMP protocol *(p.108)*
- MIB 정보, command를 전달하는 두 가지 방식
  - **request/response mode**: managing server가 request → managed device의 agent가 response
  - **trap mode**: managed device의 agent가 managing server에게 trap message를 보냄

### SNMP protocol: message types *(p.109)*

| Message type | Function |
|---|---|
| GetRequest / GetNextRequest / GetBulkRequest | manager-to-agent: "get me data" (data instance, next data in list, block of data) |
| SetRequest | manager-to-agent: set MIB value |
| Response | Agent-to-manager: value, response to Request |
| Trap | Agent-to-manager: inform manager of exceptional event |

### SNMP protocol: message formats *(p.110)*
- SNMP PDU 구조
- **message types 0-3** (Get/Set 계열)
  - Get/set header: PDU type (0-3) | Request ID | Error Status (0-5) | Error Index
  - Variables to get/set: Name | Value | Name | Value | ….
- **message type 4** (Trap)
  - Trap header: PDU type (4) | Enterprise | Agent Addr | Trap Type (0-7) | Specific code | Time stamp
  - Trap info: Name | Value | ….

### SNMP: Management Information Base (MIB) *(p.111)*
- managed device의 operational(일부 configuration) data
- device MIB module로 모아짐
  - RFC에 정의된 MIB module 400개, vendor-specific MIB은 훨씬 더 많음
- **Structure of Management Information (SMI)**: data definition language
- UDP protocol에 대한 MIB variable 예시

| Object ID | Name | Type | Comments |
|---|---|---|---|
| 1.3.6.1.2.1.7.1 | UDPInDatagrams | 32-bit counter | total # datagrams delivered |
| 1.3.6.1.2.1.7.2 | UDPNoPorts | 32-bit counter | # undeliverable datagrams (no application at port) |
| 1.3.6.1.2.1.7.3 | UDInErrors | 32-bit counter | # undeliverable datagrams (all other reasons) |
| 1.3.6.1.2.1.7.4 | UDPOutDatagrams | 32-bit counter | total # datagrams sent |
| 1.3.6.1.2.1.7.5 | udpTable | SEQUENCE | one entry for each port currently in use |

### NETCONF overview *(p.112)*
- 목표: 네트워크 전체의 device를 능동적으로 관리/설정
- managing server와 managed network device 사이에서 동작
  - action: configuration을 retrieve, set, modify, activate
  - 여러 device에 걸친 **atomic-commit** action
  - operational data와 statistics query
  - device로부터 notification 구독(subscribe)
- **remote procedure call (RPC)** paradigm
  - NETCONF protocol message는 **XML**로 encoding
  - secure, reliable transport(e.g., **TLS**) protocol 위에서 교환

### NETCONF initialization, exchange, close *(p.113)*
1. Session initiation, capabilities exchange: `<hello>`
2. `<rpc>` → `<rpc-reply>` (반복)
3. `<notification>` (agent → managing server)
4. `<rpc>` → `<rpc-reply>`
5. Session close: `<close-session>`

### Selected NETCONF Operations *(p.114)*

| NETCONF | Operation Description |
|---|---|
| `<get-config>` | 주어진 configuration의 전체 또는 일부를 retrieve. device는 여러 configuration을 가질 수 있음 |
| `<get>` | configuration state와 operational state data 둘 다의 전체 또는 일부를 retrieve |
| `<edit-config>` | managed device의 지정된(running일 수도 있는) configuration을 변경. managed device의 `<rpc-reply>`에 `<ok>` 또는 rollback과 함께 `<rpcerror>` 포함 |
| `<lock>`, `<unlock>` | managed device의 configuration datastore를 lock(unlock). 다른 출처의 NETCONF, SNMP, CLI 명령을 막기 위해 |
| `<create-subscription>`, `<notification>` | managed device로부터 event notification 구독 활성화 |

### Sample NETCONF RPC message *(p.115)*
```xml
01 <?xml version="1.0" encoding="UTF-8"?>
02 <rpc message-id="101"
03   xmlns="urn:ietf:params:xml:ns:netconf:base:1.0">
04   <edit-config>
05     <target>
06       <running/>
07     </target>
08     <config>
09       <top xmlns="http://example.com/schema/1.2/config">
10         <interface>
11           <name>Ethernet0/0</name>
12           <mtu>1500</mtu>
13         </interface>
14       </top>
15     </config>
16   </edit-config>
17 </rpc>
```
- 02: message id에 주목 (`message-id="101"`)
- 04: configuration 변경 (`<edit-config>`)
- 06: running configuration을 변경 (`<running/>`)
- 11~12: Ethernet 0/0 interface의 MTU를 1500으로 변경

### YANG *(p.116)*
- **YANG**: NETCONF network management data의 structure, syntax, semantics를 지정하는 data modeling language
  - SMI처럼 built-in data type을 가짐
- device와 capability를 설명하는 XML document를 YANG description으로부터 생성할 수 있음
  - 예: NETCONF RPC message의 `<edit-config>` 안에 YANG-generated XML
- 유효한 NETCONF configuration이 만족해야 하는 data 간 제약조건을 표현할 수 있음
  - NETCONF configuration이 correctness, consistency 제약을 만족하도록 보장

## 10. Summary *(p.117~118)*
- network control plane 접근법
  - per-router control (traditional)
  - logically centralized control (software defined networking)
- traditional routing algorithms
  - 인터넷에서의 구현: OSPF, BGP
- SDN controllers
  - 실제 구현: ODL, ONOS
- Internet Control Message Protocol
- network management
- 다음: link layer!

---

## 수업에서 다룬 섹션
1. Control Plane 개요
2. Routing protocols
3. Link State: Dijkstra's algorithm
4. Distance Vector algorithm
5. Intra-ISP routing: OSPF
6. Routing among ISPs: BGP
7. SDN control plane
8. ICMP: Internet Control Message Protocol
9. Network management, configuration
10. Summary
