# Chapter 22-2 수업노트: Elementary Graph Algorithms — Searching a Graph (BFS, DFS)

*정리 노트: `notes/기말고사/chapter-22-2.md` / 수업일: 2026-11-29*

**목표**: BFS와 DFS를 손으로 돌려서 d, π, d/f timestamp를 채우고, DFS 결과로 간선을 tree / back / forward / cross로 분류할 수 있다.

## 0. 선수 개념 확인
- **Queue / Stack**: queue는 FIFO, stack은 LIFO.
- **재귀와 스택**: 재귀 호출은 콜 스택을 쓴다. LIFO라서 가장 최근에 시작한 호출이 가장 먼저 끝난다.
- **인접 리스트 길이의 합**: directed는 **|E|** (간선 (u, v)는 u의 리스트에만 들어감), undirected는 **2|E|** (양 끝 정점의 리스트에 한 번씩 들어감). 정점마다 리스트를 여는 비용까지 더하면 전부 훑는 비용은 V + E, V + 2E이고, 상수배를 무시하면 둘 다 **Θ(V + E)**다. 이 값이 BFS/DFS running time에서 그대로 나온다.
- **Tree 조건**: 정점이 n개인 connected graph에서 간선이 n − 1개면 tree다.
- **Ancestor**: root에서 x까지 가는 경로 위의 모든 정점. x 자신도 포함한다. **Descendant**: y가 x의 ancestor이면 x는 y의 descendant다.
    - CLRS 기준으로 **자기 자신도 자기의 ancestor이자 descendant**다. 자기 자신을 빼고 말할 때는 *proper* ancestor/descendant라고 한다.
    - 예: root 1 → 2 → 4인 트리에서 4의 ancestor는 {4, 2, 1}이고, 1의 descendant는 트리 전체다.
    - parenthesis theorem과 간선 분류(forward/back)의 핵심 개념이다.

## 1. 개요, Searching a tree *(p.36~37)*
22장 흐름은 Graph basics, representation(22-1) → **그래프 탐색: BFS, DFS(22-2)** → DFS 응용: topological sort(22-3)다.

트리로 두 탐색 방식을 먼저 비교한다.
```
        1
      /   \
     2     3
    / \   / \
   4   5 6   7
```
- **Breadth-first** (넓게 먼저): 1 → 2 3 → 4 5 6 7. 레벨 단위로 옆으로 퍼진다.
- **Depth-first** (깊게 먼저): 1 → 2 → 4 → 5 → 3 → 6 → 7. 한 갈래를 끝까지 파고들고, 막히면 되돌아온다.

그래프에는 cycle이 있어서 같은 정점에 다시 도착할 수 있다. 그래서 "이미 방문한 정점인지" 표시하는 장치가 필요하고, 그게 **색깔(white / gray / black)**이다.

## 2. BFS 기본 *(p.38~43)*

### Distance *(p.38)*
**Distance from u to v**: u에서 v로 가는 shortest path에 있는 간선의 수.

예시 그래프 (undirected):
```
r --- s     t --- u
|     |   / |   / |
|     | /   | /   |
v     w --- x --- y
```
s에서 v까지는 s → r → v라서 distance가 **2**다. 여기서 거리는 간선 개수이고, 가중치 개념은 아직 없다.

### BFS의 정의 *(p.39~42)*
**BFS**: source vertex s에서 출발해, s에서 reachable한 모든 정점을 **s로부터의 distance가 증가하는 순서대로** discover하는 탐색 알고리즘.
- distance 1인 정점을 전부 찾고, 그다음 2, 그다음 3 순서로 찾는다.
- s를 source로 잡으면: 0: s / 1: r, w / 2: v, t, x / 3: u, y. s를 중심으로 물결이 한 겹씩 퍼지는 그림이다.

### BFS가 계산하는 것 *(p.43)*
- **v.d**: source로부터의 distance. 예) u.d = 3
- **v.π**: predecessor, 즉 v를 discover하게 해준 직전 정점. 예) u.π = t
- π는 "나는 누구 덕분에 발견됐나"를 기록한 것이다. u에서 π를 계속 따라가면 u → t → w → s가 되고, 이게 s에서 u로 가는 shortest path를 거꾸로 읽은 것이다.

### 확인 문제: source를 x로 잡으면?
- 0: x / 1: t, u, w, y / 2: s / 3: r / 4: v (정답)
- x에 바로 붙은 t, u, w, y가 1이고, w를 거쳐 s가 2, 그다음 r이 3, v가 4다.

## 3. Predecessor subgraph와 breadth-first tree *(p.44~45)*
**Predecessor subgraph** Gπ = (Vπ, Eπ): BFS가 기록한 π 포인터들로 만든 G의 부분그래프. *(p.44)*
- **Vπ** = {v ∈ V | v.π ≠ NIL} ∪ {s}
    - discover된 정점은 π가 채워져 있으니 전부 들어간다. s는 π가 NIL이지만 출발점이라 따로 넣는다.
    - s에서 reachable하지 않은 정점은 끝까지 π = NIL이라서 빠진다.
- **Eπ** = {(v.π, v) | v ∈ Vπ − {s}}: 정점마다 "나를 발견한 정점 → 나" 간선을 하나씩 넣는다.

**Gπ는 breadth-first tree다** *(p.45)*. 22-1의 tree 동치 조건으로 바로 나온다.
- **connected**: 모든 정점이 π를 따라가면 s에 도착한다.
- **|Eπ| = |Vπ| − 1**: s를 뺀 정점마다 간선이 정확히 하나씩이다.
- connected이고 간선이 n − 1개면 tree다. 이 트리의 간선을 **tree edges**라고 부른다.

x-source BFS로 그린 breadth-first tree:
```
          x
       / / \ \
      t  u  w  y
            |
            s
            |
            r
            |
            v
```
트리에서 root부터의 깊이가 곧 d 값이다. 이 트리 경로가 shortest path라는 것이 BFS의 핵심 성질이다.

## 4. BFS 의사코드 *(p.46)*
```
BFS(G, s)
1  for each vertex u ∈ G.V − {s}
2      u.color = WHITE
3      u.d = ∞
4      u.π = NIL
5  s.color = GRAY
6  s.d = 0
7  s.π = NIL
8  Q = Ø
9  ENQUEUE(Q, s)
10 while Q ≠ Ø
11     u = DEQUEUE(Q)
12     for each v ∈ G.Adj[u]
13         if v.color == WHITE
14             v.color = GRAY
15             v.d = u.d + 1
16             v.π = u
17             ENQUEUE(Q, v)
18     u.color = BLACK
```

**인터페이스**
- 이름: **B**readth-**F**irst **S**earch
- 시그니처: `BFS(G, s)`
- 파라미터
    - `G`: 그래프. `G.V`는 정점 집합이고 `G.Adj[u]`는 u의 adjacency list다.
    - `s`: source vertex, 탐색을 시작할 정점
- 반환값: **없음.** 결과는 각 정점의 `color`, `d`, `π` 필드에 직접 쓴다. 끝났을 때 `v.d = ∞`, `v.π = NIL`이면 s에서 갈 수 없는 정점이다.
- 보조 연산: `ENQUEUE(Q, x)`는 큐 뒤에 x를 넣고, `DEQUEUE(Q)`는 큐 맨 앞을 꺼낸다. 둘 다 O(1)이다.

**구간별 흐름**
- **line 1~4**: s를 제외한 모든 정점을 "아직 모름" 상태로 초기화한다. 색은 WHITE, 거리는 ∞, 부모는 NIL.
- **line 5~9**: s를 거리 0인 발견 상태로 만들고 큐에 넣는다.
- **line 10~18**: 큐에서 u를 하나 꺼내고, u의 이웃 중 처음 보는(WHITE) v를 발견 처리(gray)한다.
    - `v.d = u.d + 1`: u보다 한 겹 바깥이라는 뜻이다.
    - `v.π = u`: u 덕분에 발견됐다는 기록이다.
    - v를 큐 뒤에 넣는다. u의 이웃을 다 보면 u는 BLACK이 된다.
- 큐가 FIFO라서 distance가 작은 정점부터 처리된다. "distance 순서로 discover"는 FIFO 성질에서 나온다.

## 5. 정점의 색 *(p.47)*
- **white**: 아직 discover되지 않음. 큐에 들어간 적이 없다.
- **gray**: discover됨. 지금 큐 안에 있다.
- **black**: finished. 큐에서 나왔고 인접 리스트도 다 확인했다.

### 확인 문제: GRAY를 DEQUEUE 시점에 칠하면? (답을 요청함)
색을 DEQUEUE할 때 바꾸면 **큐 안에서 대기 중인 정점도 계속 WHITE로 보인다.** 그래서 다른 정점이 그 정점을 또 "처음 본 정점"으로 처리한다.
```
w: s → t → x
t: u → w → x
```
1. w를 DEQUEUE하면 이웃 t와 x를 발견한다. x.d = 2, x.π = w로 기록하고 둘 다 큐에 넣는다. 수정된 코드에서는 x가 아직 WHITE 상태로 큐 안에 있다.
2. 나중에 t를 DEQUEUE하면 이웃 x가 여전히 WHITE라서 다시 발견 처리한다. **x.d = t.d + 1 = 3**, **x.π = t**로 덮어쓰고 x를 큐에 한 번 더 넣는다.
3. x의 진짜 distance는 2인데 3으로 기록되고, x는 큐에 두 번 들어간다.

GRAY는 **"이미 발견했고 큐에서 처리를 기다리는 중"**이라는 표시다. 그래서 큐에 넣는 순간 칠해야 정점마다 딱 한 번만 큐에 들어가고, 처음 기록한(가장 짧은) d가 보존된다.

## 6. BFS 예제 진행 *(p.47~123)*
인접 리스트 (이웃은 이 순서대로 확인된다):
```
r: s → v
s: r → w
t: u → w → x
u: t → x → y
v: r
w: s → t → x
x: t → u → w → y
y: u → x
```

| 단계  | DEQUEUE | 새로 discover (d, π)        | 끝난 뒤 Q         | 슬라이드      |
| --- | ------- | ------------------------- | -------------- | --------- |
| 초기화 | —       | s (0, NIL)                | s(0)           | p.47~49   |
| 1   | s       | r (1, s), w (1, s)        | r(1) w(1)      | p.50~66   |
| 2   | r       | v (2, r). s는 이미 GRAY라 무시  | w(1) v(2)      | p.67~79   |
| 3   | w       | t (2, w), x (2, w)        | v(2) t(2) x(2) | p.80~98   |
| 4   | v       | 없음. r는 이미 BLACK           | t(2) x(2)      | p.99~102  |
| 5   | t       | u (3, t). w, x는 WHITE가 아님 | x(2) u(3)      | p.103~109 |
| 6   | x       | y (3, x)                  | u(3) y(3)      | p.110~118 |
| 7   | u       | 없음                        | y(3)           | p.119~121 |
| 8   | y       | 없음                        | Ø              | p.122~123 |

- 최종 결과: s = 0, r = 1, w = 1, v = 2, t = 2, x = 2, u = 3, y = 3
- 5단계에서 위 확인 문제의 상황이 실제로 나온다. t를 처리할 때 x는 이미 GRAY라서 건너뛰고, x.d = 2가 유지된다.
- **큐에 들어가는 d 값은 항상 비감소 순서다**: 0 → 1 1 → 2 2 2 → 3 3. 큐 안에는 d 값이 많아야 두 종류(k와 k+1)만 섞여 있다. 이게 "distance 순서로 discover"가 성립하는 이유다.

## 7. BFS running time *(p.124~125)*
- **Initialization (line 1~9): Θ(V)**. 모든 정점을 한 번씩 초기화한다.
- **Graph exploration (line 10~18): O(V + E)**
    - 각 정점은 **최대 한 번** 큐에 들어가고 나온다. WHITE일 때만 ENQUEUE하고 그 즉시 GRAY로 바뀌기 때문이다. 큐 연산이 O(1)이니 합계는 O(V)다.
    - 각 정점의 인접 리스트는 그 정점이 DEQUEUE될 때 한 번만 훑는다. 리스트 길이의 합이 undirected에서 2|E|이니 합계는 O(E)다. 그래서 각 간선은 최대 두 번 explore된다.
- **Overall: O(V + E)**

### 확인 문제: exploration은 왜 Θ가 아니라 O인가? (답을 요청함)
- exploration에서는 **s에서 reachable한 정점만** 큐에 들어간다. 큐에 안 들어간 정점은 DEQUEUE되지 않으니 인접 리스트도 훑지 않는다.
- 극단적인 예로 s가 고립 정점이면 while문은 s 하나만 꺼내고 끝난다. 그래프가 아무리 커도 Θ(1)이다.
- 모든 정점이 reachable하면 V + E에 비례하는 일을 다 한다.
- 입력에 따라 비용이 1부터 V + E까지 달라지니 정확한 Θ는 못 붙이고 **상한 O(V + E)**만 말할 수 있다.
- Initialization은 그래프 모양과 상관없이 항상 모든 정점을 초기화하니 Θ(V)다.

**Self-study** *(p.126)*: Exercise 22.2-4 (adjacency matrix일 때 BFS 시간), 22.2-6 (불가능한 breadth-first tree), 22.2-7 (Rivalry)

## 8. DFS: 정점의 색과 timestamps *(p.128~129)*
**DFS**: 방금 발견한 정점에서 갈 수 있는 데까지 계속 깊이 들어가고, 더 갈 곳이 없으면 되돌아와서(backtrack) 다른 갈래를 탐색하는 그래프 탐색 알고리즘.

BFS와 달리 source가 하나로 정해져 있지 않다. 탐색이 끝났는데 안 가본 정점이 남아 있으면 거기서 새로 시작해서 **모든 정점**을 방문한다.

예시 그래프 (directed):
```
u ──→ v     w
│   ↗ │   ↙ │
↓ ↗   ↓ ↙   ↓
x ←── y     z ⟲
```
간선: u→v, u→x, v→y, w→y, w→z, x→v, y→x, z→z(self-loop)

### 정점의 색 *(p.128)*
- **white**: 아직 discover되지 않음. 모든 정점이 처음엔 white다.
- **gray**: discover됐지만 아직 끝나지 않음. 자기 인접 리스트를 탐색하는 중이다.
- **black**: finished. 인접 리스트를 전부 examine했다.

BFS의 gray는 "큐 안에 있음", **DFS의 gray는 "재귀 호출이 아직 안 끝남"**이다.

### Timestamps *(p.129)*
전역 시계 `time`이 하나 있고, 사건이 생길 때마다 1씩 증가한다.
- **v.d** (discovery time): v가 gray가 되는 시각
- **v.f** (finishing time): v가 black이 되는 시각
- 이름이 BFS의 d와 같지만 **DFS의 d는 거리가 아니라 시각**이다.
- 항상 v.d < v.f이고, 사건은 정점마다 discover 한 번, finish 한 번이라서 timestamp는 1 ~ 2|V| 범위다.
- 표기는 `d/f`. 예) u = 1/은 discover만 된 상태이고, x = 4/5는 끝난 상태다.

## 9. DFS 예제 진행 *(p.130~133)*
인접 리스트 순서: u: v → x / v: y / w: y → z / x: v / y: x / z: z. 바깥 루프는 정점을 u, v, w, x, y, z 순서로 확인한다.

| 그림 | 일어난 일 | 상태 |
|---|---|---|
| (a) | u가 white라서 u에서 시작 | u = 1/ |
| (b) | u의 첫 이웃 v가 white라서 들어감 | v = 2/ |
| (c) | v → y, white라서 들어감 | y = 3/ |
| (d) | y → x, white라서 들어감 | x = 4/ |
| (e) | x → v를 확인. v는 **gray**라서 들어가지 않음 | |
| (f) | x는 더 갈 곳이 없어서 finish | x = 4/5 |
| (g) | y로 돌아오고, y도 더 없어서 finish | y = 3/6 |
| (h) | v로 돌아와서 finish | v = 2/7 |
| (i) | u로 돌아와서 u → x를 확인. x는 **black**이라서 패스 | |
| (j) | u finish | u = 1/8 |
| (k) | 바깥 루프가 v, (w)를 확인. w가 white라서 새로 시작 | w = 9/ |
| (l) | w → y를 확인. y는 **black**이라서 패스 | |
| (m) | w → z, white라서 들어감 | z = 10/ |
| (n) | z → z (self-loop)를 확인. z는 **gray** | |
| (o) | z finish | z = 10/11 |
| (p) | w finish | w = 9/12 |

- **최종**: u 1/8, v 2/7, y 3/6, x 4/5, w 9/12, z 10/11
- u → v → y → x로 쭉 내려갔다가, 막히면 x, y, v, u 순서로 끝나면서 올라온다. 가장 늦게 시작한 x가 가장 먼저 끝난다. 재귀 스택의 LIFO 그대로다.
- (e), (i), (l), (n)처럼 들어가지 않고 확인만 한 간선 네 개가 뒤의 간선 분류에서 다시 나온다.

### 확인 문제: 어느 시점의 gray 정점들은 어떤 모양인가?
- 학생 답: 일직선으로 쭉 가는 경로 형태 (정답)
- 정확히는 **현재 DFS tree의 root에서 지금 탐색 중인 정점까지 가는 하나의 경로**다. (d) 시점이면 u → v → y → x이고, 각 간선이 tree edge다.
- 이유: gray 정점은 DFS-VISIT 호출이 아직 안 끝난 정점, 즉 **재귀 스택의 프레임**이다. 스택에서 바로 위 프레임은 바로 아래 프레임이 호출한 것이니 둘 사이에 간선이 있고, 이어 붙이면 일직선 경로가 된다.
- 이 성질이 parenthesis theorem과 back edge의 기반이다.

## 10. DFS 의사코드 *(p.134)*
```
DFS(G)
1  for each vertex u ∈ G.V
2      u.color = WHITE
3      u.π = NIL
4  time = 0
5  for each vertex u ∈ G.V
6      if u.color == WHITE
7          DFS-VISIT(G, u)

DFS-VISIT(G, u)
1  time = time + 1
2  u.d = time
3  u.color = GRAY
4  for each v ∈ G.Adj[u]
5      if v.color == WHITE
6          v.π = u
7          DFS-VISIT(G, v)
8  u.color = BLACK
9  time = time + 1
10 u.f = time
```

**인터페이스 1: `DFS(G)`**
- 이름: **D**epth-**F**irst **S**earch
- 파라미터: `G`는 그래프다. **source를 받지 않는다.** 모든 정점을 훑는 게 목적이기 때문이다.
- 반환값: 없음. 각 정점의 `color`, `π`, `d`, `f`를 채운다.
- line 1~3: 전부 WHITE, π = NIL로 초기화하고, line 4에서 전역 시계를 0으로 맞춘다.
- line 5~7: 정점을 순서대로 보다가 WHITE인 정점이 있으면 거기서 새 탐색(새 tree)을 시작한다. 예제 (k)에서 w부터 다시 시작한 부분이다.

**인터페이스 2: `DFS-VISIT(G, u)`**
- 이름: u를 **visit**한다. u를 discover하고, u에서 갈 수 있는 곳을 다 탐색한 뒤 finish한다.
- 파라미터: `G`는 그래프, `u`는 방문할 정점이다. 호출될 때 항상 WHITE다.
- 반환값: 없음. 끝나면 u와 u에서 새로 발견된 정점들이 전부 BLACK이고 d, f, π가 채워져 있다.
- line 1~3: 시계를 1 올려 u.d에 기록하고 GRAY로 칠한다. **discover**.
- line 4~7: WHITE인 이웃 v가 있으면 v.π = u로 기록하고 **즉시 재귀**로 들어간다. BFS가 큐에 넣고 나중에 처리하는 것과 달리 바로 파고드는 게 "깊이 우선"의 정체다.
- line 8~10: 이웃을 다 보면 BLACK으로 칠하고 시계를 1 올려 u.f에 기록한다. **finish**.

## 11. DFS running time *(p.135)*
- **DFS line 1~3 (Initialization): Θ(V)**
- **DFS line 4~7 (Graph Exploration): Θ(V + E)**
    - 바깥 루프 자체가 정점마다 한 번씩 돌아서 Θ(V)다.
    - **DFS-VISIT은 정점마다 정확히 한 번 호출된다.** WHITE일 때만 호출되고, 호출되자마자 GRAY가 되기 때문이다.
    - DFS-VISIT(u)의 line 4 루프는 |Adj[u]|번 돈다. 모든 정점에 대해 더하면 인접 리스트 길이의 합이니 **DFS-VISIT 전체는 Θ(E)**다.
- **Overall: Θ(V + E)**
- BFS는 s에서 reachable한 부분만 탐색해서 O였지만, DFS는 바깥 루프가 **모든 정점을 빠짐없이 탐색**하니 항상 V + E만큼 일한다. 그래서 Θ가 붙는다.

## 12. Depth-first forest *(p.136)*
**Depth-first forest**: DFS의 π 포인터로 만든 predecessor subgraph. 바깥 루프에서 새로 시작할 때마다 tree가 하나씩 생겨서 forest가 된다.
- Gπ = (V, Eπ), Eπ = {(v.π, v) | v ∈ V, v.π ≠ NIL}
- BFS와 달리 정점 집합이 **V 전체**다. DFS는 모든 정점을 방문하기 때문이다.
```
  u          w
  |          |
  v          z
  |
  y
  |
  x
```
트리 두 개(u → v → y → x, w → z)로 된 forest다.

## 13. Parenthesis theorem *(p.137)*
**Gray interval** $[v.d, v.f]$는 그 정점이 gray였던 기간, 즉 재귀 스택에 올라가 있던 기간이다.

**Parenthesis theorem**: DFS에서 임의의 두 정점의 gray interval은 한쪽이 다른 쪽을 완전히 포함하거나, 완전히 disjoint이거나 둘 중 하나다.
- **Inclusion**: u가 v의 ancestor이면 $[u.d, u.f]$가 $[v.d, v.f]$를 포함한다.
- **Disjoint**: 서로의 ancestor가 아니면 두 interval은 겹치지 않는다.

```
time:  1  2  3  4  5  6  7  8  9  10 11 12
u     [----------------------]
v        [----------------]
y           [----------]
x              [----]
w                          [-----------]
z                             [-----]
```
- $u[1,8] \supset v[2,7] \supset y[3,6] \supset x[4,5]$
- $w[9,12] \supset z[10,11]$
- u 쪽 interval들과 w 쪽 interval들은 disjoint다.

"괄호 정리"인 이유는 discover를 `(`, finish를 `)`로 쓰면 보인다.
```
(u (v (y (x x) y) v) u) (w (z z) w)
```
괄호가 항상 올바르게 짝지어진다. `(u (v u) v)`처럼 엇갈리는 모양은 절대 안 나온다.

### 확인 문제: 엇갈림 `u.d < v.d < u.f < v.f`는 왜 불가능한가? (설명을 요청함)
학생 답에서 짚은 점:
- `u.d < v.d`이므로 **u가 먼저** 스택에 올라간다. v가 먼저 올라간다고 한 것은 반대다.
- **엇갈림은 disjoint가 아니다.** disjoint는 전혀 안 겹치는 경우(`u.d < u.f < v.d < v.f`)이고, 엇갈림은 **일부만 겹치는** 경우다. 정리가 말하는 건 "포함 아니면 disjoint만 가능하고, 반만 겹치는 경우는 불가능하다"는 것이다.
```
time →    u.d    v.d    u.f    v.f
u         [-------------]
v                [-------------]
```

설명:
- **(a)** 시각 v.d에서 u는 이미 discover됐고(u.d < v.d) 아직 finish되지 않았다(v.d < u.f). 따라서 u는 **gray**, 즉 스택에 있다. v는 지금 올라오는 중이니 **v는 u보다 위**에 있다. v는 u의 DFS-VISIT 안에서 호출 사슬을 따라 호출된 것이므로 u의 descendant다.
- **(b)** 스택은 LIFO다. 나중에 올라간 v가 **먼저** 빠져야 하니 v.f < u.f여야 한다. u의 DFS-VISIT는 자기 안에서 호출한 v의 DFS-VISIT가 return해야 끝날 수 있다. 가정 u.f < v.f와 모순이다.
- 결론: v.d가 u의 interval 안에 들어오면 v의 interval 전체가 u의 interval 안에 들어간다(**inclusion**). v.d가 u의 interval 밖이면 **disjoint**다. 경우는 이 둘뿐이다.

## 14. Classification of edges *(p.138~139)*
- **Tree edge**: depth-first forest에 속한 간선. DFS가 실제로 타고 내려간 간선이다.
- **Back edge**: descendant에서 ancestor로 거슬러 올라가는 간선. self-loop도 back edge다. 자기 자신이 자기의 ancestor이기 때문이다.
- **Forward edge**: ancestor에서 descendant로 내려가는 non-tree 간선. 트리 경로를 건너뛰는 지름길이다.
- **Cross edge**: 나머지 전부. 어느 쪽도 다른 쪽의 ancestor가 아닌 두 정점 사이의 간선이다. 다른 가지끼리, 또는 다른 tree끼리 잇는다.

예제 그래프 *(p.138)*:
```
Tree:    u→v, v→y, y→x, w→z
Back:    x→v,  z→z
Forward: u→x
Cross:   w→y
```

**Back edge가 중요한 이유**: back edge가 있으면 cycle이 있다. ancestor에서 tree edge를 타고 descendant까지 내려온 다음, back edge로 다시 올라가면 한 바퀴가 된다. 예제의 x→v는 v → y → x → v cycle을 만든다. 22-3(topological sort)에서 그대로 쓰인다.

## 15. DFS로 간선 분류하는 법 *(p.140~144)*
정의대로 ancestor 관계를 일일이 따질 필요 없다. **간선 (u, v)를 처음 explore할 때(DFS-VISIT(u)의 line 5) v의 색**만 보면 된다.

| v의 색 | 분류 | 이유 |
|---|---|---|
| **white** | tree edge | 이 간선을 타고 v로 들어가니까 (v.π = u) |
| **gray** | back edge | gray 정점들은 root에서 u까지의 스택 경로다. 따라서 v는 u의 ancestor다 |
| **black** | forward 또는 cross | v는 이미 끝났다. 둘 중 무엇인지는 d로 구분한다 |

**black일 때 구분:**
- **u.d < v.d → forward**: v가 u보다 늦게 discover됐고, u는 아직 gray이니 v.d는 u의 interval 안에 있다. parenthesis theorem에 의해 v는 u의 descendant다.
- **v.d < u.d → cross**: v는 u가 discover되기도 전에 이미 끝났다. 두 interval이 disjoint이고 ancestor 관계가 아니다.

예제 *(p.141~144)*:
- (e) x→v: v는 **gray** → **B**
- (i) u→x: x는 **black**, u.d = 1 < x.d = 4, $[1,8] \supset [4,5]$ → **F**
- (l) w→y: y는 **black**, y.d = 3 < w.d = 9, $[9,12]$와 $[3,6]$은 disjoint → **C**
- (n) z→z: z는 **gray** (자기 자신) → **B**

## 16. Undirected graph의 DFS *(p.145~146)*
- Undirected graph를 DFS하면 모든 간선은 **tree edge 아니면 back edge**다. forward와 cross는 생기지 않는다.
- **Running time: Θ(V + E)**
- 이유 (종료 질문에서 학생이 모른다고 해서 설명함): 간선 {u, v}에서 u가 먼저 discover됐다고 하자 (u.d < v.d).
    - u의 인접 리스트에 v가 있으니 u는 v를 확인하기 전에는 finish할 수 없다. 따라서 v는 u가 gray인 동안 discover되고 **v는 u의 descendant**다. ancestor 관계가 없는 경우가 없으니 **cross 불가능**.
    - 처음 explore하는 방향이 u → v면 v는 white라서 **tree edge**, v → u면 u는 gray(ancestor)라서 **back edge**다.
    - forward가 되려면 v가 이미 black인 상태에서 u가 v를 봐야 한다. 그런데 v는 finish하기 전에 자기 리스트에 있는 u를 먼저 확인하므로, 그 간선은 이미 back edge로 분류된 뒤다. **forward 불가능**.

**Self-study** *(p.146)*: Exercise 22.3-5 (edge classification), Problem 22-2 a-d (articulation points)

## 17. 종료 점검 (학생 설명)
- **BFS vs DFS**: BFS는 큐를 이용해 거리 순으로 탐색하고 **d = 거리**다. DFS는 스택(재귀)을 이용해 깊이 순으로 탐색하고 **d = 시각(discovery time)**이다. (통과)
- gray면 왜 back edge인가 (모른다고 해서 설명함): gray 정점은 재귀 스택에 있는 정점이고, root에서 지금 탐색 중인 u까지 일직선 경로를 이룬다. u는 그 경로의 맨 끝이므로, 경로 위의 gray 정점 v는 u의 ancestor다. 따라서 (u, v)는 descendant → ancestor, 즉 **back edge**다.
- Undirected DFS에서 forward/cross가 없는 이유: 16번 참고.

## Self-study
- BFS에서 line 14의 GRAY 칠하기를 빼고, DEQUEUE할 때 처음으로 색을 바꾸도록 고치면 무슨 문제가 생길까? 예시 그래프(source s)에서 어떤 정점이 어떻게 꼬이는지 구체적으로 하나 들어 말해봐.
- BFS에서 Initialization은 Θ(V)인데, exploration은 왜 Θ가 아니라 O(V + E)로만 표기할까?
- 두 정점 u, v의 interval이 엇갈리는 경우(`u.d < v.d < u.f < v.f`)가 왜 절대 안 생기는지, "gray 정점들은 일직선 경로(스택)를 이룬다"는 성질을 써서 설명해봐.
- DFS 도중 간선 (u, v)를 처음 볼 때 v가 gray이면 왜 back edge라고 확신할 수 있는지 설명해봐.
- Undirected graph의 DFS에서 forward edge와 cross edge가 생기지 않는 이유는 뭘까?
