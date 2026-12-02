# Chapter 24: Single-Source Shortest Paths

```dataviewjs
await dv.view("02.Area/archive/coursework/_nav")
```

*Slides from Heejin Park, Hanyang Univ. / 파일: `24_Single Source Shortest Paths.pdf` (슬라이드 p.1~96)*

## 목차 *(슬라이드 p.2)*
- Definition
- Dijkstra's algorithm
- The Bellman-Ford algorithm
- Single-source shortest paths in directed acyclic graphs

## 1. 정의 *(p.3)*
- **Edge weight**: 간선마다 붙은 가중치.
- **Path weight**: 경로 위 모든 간선 가중치의 합.
- **Shortest path from u to v**: u에서 v로 가는 경로 중 weight가 가장 작은 경로. u는 source, v는 destination.
- **Shortest-path weight from u to v**: u에서 v로 가는 shortest path의 weight. 표기 `δ(u, v)`.

## 2. Shortest-path 문제의 종류 *(p.4)*
- Single-source & single-destination
- Single-source (& all destinations)
- Single-destination (& all sources)
- All pairs
- single-source(& all destinations) 문제를 푸는 알고리즘으로 나머지 문제들도 모두 풀 수 있다.

## 3. Negative-weight edges *(p.5~8)*
예제 그래프 *(p.5)*:
- 간선: s→a 3, a→b −4, b→g 4, s→c 5, c→d 6, d→c −3, d→g 8, s→e 2, e→f 3, f→e −6, f→g 7
- 별도 성분: h→i 2, i→j 3, j→h −8 (s에서 도달 불가)
- 결과 d 값: s 0, a 3, b −1, c 5, d 11, e −∞, f −∞, g −∞, h/i/j ∞
- 질문: s에서 g까지의 shortest path는? → e↔f 사이클(3 + (−6) = −3)이 음수라 계속 돌면 무한히 줄어든다 → g는 −∞.

질문들 *(p.6~7)*:
- 모든 negative-weight edge가 문제를 일으키는가? → 아니다. a→b(−4)는 문제없이 b = −1.
- 모든 negative-weight cycle이 문제를 일으키는가? → 아니다. c↔d 사이클은 6 + (−3) = 3 > 0이라 문제없음 (d = 11).
- source에서 도달 가능한 negative-weight cycle은 모두 문제를 일으키는가? → h→i→j 사이클(2+3−8 = −3)은 음수지만 s에서 도달 불가라 h, i, j는 그냥 ∞.

결론 *(p.8)*:
- source에서 도달 가능한 negative-weight cycle이 없으면 single-source shortest paths가 정의된다.

## 4. Cycles *(p.9)*
- 사이클을 포함하지 않는 shortest path가 존재한다.
- shortest path의 길이(간선 수)는 최대 |V| − 1.

## 5. Predecessor subgraph *(p.10~12)*
- **Predecessor subgraph**: shortest-path tree — 모든 single-source shortest path(SSSP)를 압축해서 저장한다.
- Optimal substructure를 이용한다.

예제 그래프 *(p.10)*:
- 간선: s→t 3, s→y 5, t→x 6, t→y 2, y→t 1, y→x 4, y→z 6, x→z 2, z→x 7, z→s 3
- 결과: s 0, t 3, y 5, x 9, z 11

shortest-path tree는 하나가 아닐 수 있다 *(p.11)*:
- 왼쪽 트리: t←s, y←s, x←t, z←y
- 오른쪽 트리: t←s, y←t, x←y, z←x

저장 방식 비교 *(p.12)* (오른쪽 트리 기준):
- 경로 전체 저장 → O(V²) space
  - t: s → t
  - y: s → t → y
  - x: s → t → y → x
  - z: s → t → y → x → z
- predecessor만 저장 → O(V) space
  - t: s, y: t, x: y, z: x

## 6. Relaxation *(p.13)*
- 예: d[u] = 5, w(u,v) = 2
  - d[v] = 9 → Relax 후 d[v] = 7 (갱신)
  - d[v] = 6 → Relax 후 d[v] = 6 (그대로)
```
RELAX(u, v, w)
1 if d[v] > d[u] + w[u, v]
2     then d[v] ← d[u] + w[u, v]
3          π[v] ← u
```

## 7. Dijkstra's algorithm *(p.14~15)*
- 모든 간선 가중치가 nonnegative일 때 올바르게 동작한다. *(p.14)*
```
DIJKSTRA(G, w, s)
1 INITIALIZE-SINGLE-SOURCE(G, s)
2 S = Ø
3 Q = G.V
4 while Q ≠ Ø
5     u = EXTRACT-MIN(Q)
6     S = S ∪ {u}
7     for each vertex v ∈ G.Adj[u]
8         RELAX(u, v, w)
```

### 7-1. 예제 1 — Q 표로 d 값 추적 *(p.16~40)*
예제 그래프:
- 간선: s→t 10, s→y 5, t→x 1, t→y 2, y→t 3, y→x 9, y→z 2, x→z 4, z→x 6, z→s 7

진행 (Q 표의 각 행 = 해당 단계 후 d 값, `-`는 이미 S에 들어간 정점):

| 단계 | s | t | y | x | z | S |
|---|---|---|---|---|---|---|
| 초기 *(p.16)* | 0 | ∞ | ∞ | ∞ | ∞ | Ø |
| s 추출, relax *(p.17~21)* | – | 10 | 5 | ∞ | ∞ | {s} |
| y 추출, relax *(p.22~28)* | – | 8 | – | 14 | 7 | {s, y} |
| z 추출, relax *(p.29~33)* | – | 8 | – | 13 | – | {s, y, z} |
| t 추출, relax *(p.34~37)* | – | – | – | 9 | – | {s, y, z, t} |
| x 추출 *(p.38~40)* | – | – | – | – | – | {s, y, z, t, x} |

- y의 relax: t = min(10, 5+3) = 8, x = 5+9 = 14, z = 5+2 = 7
- z의 relax: x = min(14, 7+6) = 13, z→s(7)는 s가 이미 0이라 무시
- t의 relax: x = min(13, 8+1) = 9, t→y(2)는 y가 이미 S
- x의 relax: x→z(4)는 z가 이미 S
- 최종: s 0, t 8, y 5, x 9, z 7

### 7-2. 예제 2 — min-heap과 π 표로 추적 *(p.41~75)*
같은 그래프를 min-heap(priority queue)과 predecessor 표로 진행한다.
- 초기 *(p.41)*: heap 루트 (s,0), 나머지 (t,∞) (x,∞) (z,∞) (y,∞). π 표 비어 있음.
- s 추출 *(p.42~44)*: heap 재정렬.
- s 추출 *(p.42~44)*: 루트를 빼고 heap 재정렬 → 루트 (y,∞), 자식 (t,∞) (x,∞), (z,∞).
- s의 relax *(p.45~49)*:
  - t: 10, π[t] = s → heap에서 decrease-key (p.45: 루트 (y,∞), 자식 (t,10) (x,∞), (z,∞))
  - y: 5, π[y] = s → decrease-key로 위로 올라감 (p.48: (y,5)가 (t,10) 아래, 이후 루트로)
- y 추출 *(p.50~53)*: heap 루트 (t,10), 자식 (z,∞) (x,∞).
- y의 relax *(p.54~58)*:
  - y→t(3): t = 8, π[t] = y
  - y→x(9): x = 14, π[x] = y
  - y→z(2): z = 7, π[z] = y
  - p.58: heap (t,8) 루트, 자식 (z,7) (x,14) → heap 성질 위반이라 재정렬 필요
- z 추출 *(p.59~62)*: 이후 heap (t,8), 자식 (x,14).
- z의 relax *(p.63~66)*:
  - z→x(6): x = 13, π[x] = z
- t 추출 *(p.67~70)*: 이후 heap (x,13)만 남음.
- t의 relax *(p.71~72)*:
  - t→x(1): x = 9, π[x] = t
- x 추출 *(p.73~75)*: 종료.
- 최종 π: t = y, y = s, x = t, z = y / d: t 8, y 5, x 9, z 7

### 7-3. 의사코드 다시 보기 *(p.76)*
DIJKSTRA + RELAX 의사코드 (위 7번과 6번과 동일).

### 7-4. Running time *(p.77)*
- (정렬 안 된) 배열 사용: O(V²)
- heap 사용: O(V lg V + E lg V)

### 7-5. 문제 정의와 관찰 *(p.78~80)*
정의 *(p.78)*:
- length of a path: 경로를 따라 있는 간선 가중치의 합
- distance from u to v, d(u, v): 최소 length
- 문제: nonnegative 가중치 방향 그래프 G = (V, E)와 source s ∈ V가 주어졌을 때, s에서 모든 정점까지의 distance를 구한다.
  - d[v]: shortest path의 추정값
  - π[v]: 경로의 predecessor pointer

Principle observation *(p.79)*:
- shortest path의 모든 subpath도 shortest path다.
- 정점마다 shortest path 추정값 d[v]를 유지한다.
- 초기: d[s] = 0, d[v] = ∞
- 항상 d[v] ≥ d(s, v). 알고리즘이 진행되면서 d[v]를 갱신해 d(s, v)로 수렴시킨다. 이 갱신 과정이 relaxation.
```
if (d[u] + w[u, v] < d[v])
    d[v] = d[u] + w[u, v];
    π[v] = u;
```

진행 방식 *(p.80)*:
- shortest distance를 "안다"(d[u] = d(s, u))고 주장할 수 있는 정점 집합 S ⊆ V를 유지한다.
- 초기 S = {}, 매 단계 V − S에서 정점 하나를 골라 S에 추가한다.
- d[u]가 최소인 정점을 고른다. priority queue로 구현하면 Insert, Delete_min, Decrease_key 모두 O(lg n).
- 각 단계:
  - unknown 정점 중 d[u]가 가장 작은 u를 고른다.
  - s에서 u까지의 shortest path를 안다고 선언한다.
  - d[v] = d[u] + w[u, v]가 개선이면 갱신한다 (v로 가는 경로에 u를 쓰는 게 좋은지 판단).

### 7-6. 정당성 Lemma *(p.81)*
- **Lemma**: 정점 u가 S에 추가될 때 d[u] = d(s, u).
- 증명 (모든 간선 가중치가 strictly positive라고 가정):
  - d[u] ≠ d(s, u), 즉 d[u] > d(s, u)인 u를 알고리즘이 **처음으로** S에 추가하려 한다고 가정.
  - u 삽입 직전 상황에서, s에서 u로 가는 진짜 shortest path를 생각한다. s ∈ S, u ∈ V − S이므로 이 경로는 어딘가에서 S 밖으로 나간다. 그 간선을 (x, y), x ∈ S, y ∈ V − S라 하자.
  - y는 s→u 경로 중간에 있고 이후 간선은 모두 양수이므로 d(s, y) < d(s, u). 따라서 d[y] = d(s, y) < d(s, u) < d[u].
  - 그러면 y가 u보다 **먼저** 추가됐어야 한다 → 가정과 모순.
  - y = u일 수 있나? → 아니다. x를 추가할 때 d[x] = d(s, x)였고 relaxation을 했으므로 d[u] = d[x] + w(x, u) = d(s, u)로 설정됐을 것인데, 이는 가정과 모순.

## 8. The Bellman-Ford algorithm *(p.82~88)*
- 간선 가중치가 음수일 수 있는 일반적인 경우의 single-source shortest-paths 문제를 푼다. *(p.82)*
```
BELLMAN-FORD(G, w, s)
1 INITIALIZE-SINGLE-SOURCE(G, s)
2 for i = 1 to |G.V| - 1
3     for each edge (u, v) ∈ G.E
4         RELAX(u, v, w)
5 for each edge (u, v) ∈ G.E
6     if v.d > u.d + w(u, v)
7         return FALSE
8 return TRUE
```
*(p.83)*

### 8-1. 예제 *(p.84~86)*
그래프:
- 간선: s→t 6, s→y 7, t→x 5, x→t −2, t→y 8, t→z −4, y→x −3, y→z 9, z→x 7, z→s 2
- Relaxation order: (t,x), (t,y), (t,z), (x,t), (y,x), (y,z), (z,x), (z,s), (s,t), (s,y)

| 시점 | s | t | x | y | z |
|---|---|---|---|---|---|
| 초기 *(p.84 왼쪽)* | 0 | ∞ | ∞ | ∞ | ∞ |
| pass 1 후 *(p.84 오른쪽)* | 0 | 6 | ∞ | 7 | ∞ |
| pass 2 후 *(p.85 왼쪽)* | 0 | 6 | 4 | 7 | 2 |
| pass 3 후 *(p.85 오른쪽)* | 0 | 2 | 4 | 7 | 2 |
| pass 4 후 *(p.86)* | 0 | 2 | 4 | 7 | −2 |

### 8-2. Running time *(p.87)*
- O(VE)

### 8-3. 정당성 *(p.88)*
- negative weight cycle이 없으면 |V| − 1번 반복 후 d[v] = d(s, v).
- negative cycle이 있으면 FALSE를 반환함을 보인다:
  - negative cycle ⟨v₀, v₁, …, v_k⟩ (v₀ = v_k)가 있는데 Bellman-Ford가 TRUE를 반환한다고 가정.
  - 그러면 모든 i = 1, 2, …, k에 대해 `d[v_i] ≤ d[v_{i−1}] + w[v_{i−1}, v_i]`.
  - 사이클 전체에 대해 합하면
    `Σ_{i=1..k} d[v_i] ≤ Σ_{i=1..k} (d[v_{i−1}] + w[v_{i−1}, v_i]) = Σ_{i=1..k} d[v_{i−1}] + Σ_{i=1..k} w[v_{i−1}, v_i]`
  - v₀ = v_k이므로 `Σ d[v_i] = Σ d[v_{i−1}]`.
  - 따라서 `0 ≤ Σ_{i=1..k} w[v_{i−1}, v_i]` → negative cycle이라는 가정과 모순.

## 9. DAG에서의 single-source shortest paths *(p.89~93)*
```
DAG-SHORTEST-PATHS(G, w, s)
1 topologically sort the vertices of G
2 INITIALIZE-SINGLE-SOURCE(G, s)
3 for each vertex u, taken in topologically sorted order
4     for each vertex v ∈ G.Adj[u]
5         RELAX(u, v, w)
```
*(p.89)*

### 9-1. 예제 *(p.90~93)*
그래프 (위상 정렬 순서 r, s, t, x, y, z):
- 간선: r→s 5, r→t 3, s→t 2, s→x 6, t→x 7, t→y 4, t→z 2, x→y −1, x→z 1, y→z −2
- source = s

| 처리한 정점 | r | s | t | x | y | z |
|---|---|---|---|---|---|---|
| 초기 *(p.90 위)* | ∞ | 0 | ∞ | ∞ | ∞ | ∞ |
| r *(p.90 아래)* | ∞ | 0 | ∞ | ∞ | ∞ | ∞ |
| s *(p.91 위)* | ∞ | 0 | 2 | 6 | ∞ | ∞ |
| t *(p.91 아래)* | ∞ | 0 | 2 | 6 | 6 | 4 |
| x *(p.92 위)* | ∞ | 0 | 2 | 6 | 5 | 4 |
| y *(p.92 아래)* | ∞ | 0 | 2 | 6 | 5 | 3 |
| z *(p.93)* | ∞ | 0 | 2 | 6 | 5 | 3 |

- r은 d = ∞라 relax해도 변화 없음 (s보다 앞이라 s에서 도달 불가).
- Running time: O(V + E) *(p.93)*

## 10. PERT chart *(p.94~96)*
- **PERT**: Program evaluation and review technique. *(p.94)*
  - 간선 = 수행할 작업(job)
  - 간선 가중치 = 그 작업에 걸리는 시간
- *(p.95)*
  - 간선 (u, v)가 v로 들어오고 (v, x)가 v에서 나가면, 작업 (u, v)가 작업 (v, x)보다 먼저 수행돼야 한다.
  - dag의 경로 = 특정 순서로 수행돼야 하는 작업들의 순서열
  - **Critical path**: dag에서 가장 긴 경로(longest path)
- Critical path 찾기 *(p.96)*:
  - 간선 가중치를 음수로 바꾸고(negate) DAG-SHORTEST-PATHS 실행, 또는
  - DAG-SHORTEST-PATHS에서 "∞"를 "−∞"로, ">"를 "<"로 바꿔서 실행

## 수업에서 다룬 섹션
1. 정의 — path weight, shortest path, δ(u,v) (p.3)
2. Shortest-path 문제의 종류, single-source로 나머지를 푸는 방법 (p.4)
3. Negative-weight edges / cycles — 도달 가능한 음수 사이클만 문제 (p.5~8)
4. Cycles — 최단경로 간선 수 ≤ |V|−1 (p.9)
5. Predecessor subgraph — shortest-path tree, O(V) 저장 (p.10~12)
6. Relaxation (p.13)
7. Dijkstra — 의사코드, 예제 2개, running time, 정당성 Lemma (p.14~81)
8. Bellman-Ford — 의사코드, 예제, O(VE), 음수 사이클 검출 증명 (p.82~88)
9. DAG shortest paths — 예제, O(V+E) (p.89~93)
(PERT chart p.94~96은 시험범위 아님 — 수업에서 생략)
