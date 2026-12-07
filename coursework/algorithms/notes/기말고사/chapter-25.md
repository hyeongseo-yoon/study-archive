# Chapter 25: All-Pairs Shortest Paths

```dataviewjs
await dv.view("02.Area/archive/coursework/_nav")
```

*Slides from Heejin Park, Hanyang Univ. / 파일: `25_All-pairs shortest paths.pdf` (슬라이드 p.1~22)*

## 목차 *(슬라이드 p.2, p.5)*
- Using SSSP (single source shortest path) algorithms
- Floyd-Warshall algorithm — Θ(V³)-time
- Transitive closure of a directed graph

## 1. SSSP 알고리즘으로 풀기 *(p.3~4)*
- all-pairs shortest-paths 문제는 **single-source shortest-paths 알고리즘을 |V|번** 돌려서 풀 수 있다 — 각 정점을 한 번씩 source로 삼는다. *(p.3)*
- **Nonnegative-weight edges** → Dijkstra's algorithm *(p.3)*
  - linear-array 구현: `O(V·V²) = O(V³)`
  - binary min-heap 구현: `O(V·(V lg V + E lg V)) = O(V² lg V + V E lg V)`
- **Negative-weight edges** → Bellman-Ford algorithm *(p.4)*
  - `O(V·VE) = O(V²E)`
  - dense graph에서는 `O(V⁴)`

## 2. 정의 *(p.6~9)*

예제 그래프 (정점 1~5, 방향 간선) *(p.6)*:
- 1→2: 3, 1→3: 8, 1→5: −4
- 2→4: 1, 2→5: 7
- 3→2: 4
- 4→1: 2, 4→3: −5
- 5→4: 6

### Adjacency Matrix W *(p.6)*
- `w_ij = w(i, j)`

```
W =
 0   3   8   ∞  -4
 ∞   0   ∞   1   7
 ∞   4   0   ∞   ∞
 2   ∞  -5   0   ∞
 ∞   ∞   ∞   6   0
```

### Shortest Distance Matrix D *(p.7)*
- `d_ij = δ(i, j)`

```
D =
 0   1  -3   2  -4
 3   0  -4   1  -1
 7   4   0   5   3
 2  -1  -5   0  -2
 8   5   1   6   0
```

### Predecessor Matrix Π *(p.8)*
- `π_ij = NIL` : i = j 이거나 i에서 j로 가는 경로가 없을 때.
- 그 외에 `π_ij`는 i에서 j로 가는 어떤 shortest path 위에서 **j의 predecessor**(j 바로 앞 정점).

```
Π =
 NIL  3    4    5    1
 4    NIL  4    2    1
 4    3    NIL  2    1
 4    3    4    NIL  1
 4    3    4    5    NIL
```

### PRINT-ALL-PAIRS-SHORTEST-PATH *(p.9)*
- shortest-paths 문제의 **optimal substructure** 덕분에 아래 프로시저로 i에서 j까지의 shortest path를 출력할 수 있다.

```
PRINT-ALL-PAIRS-SHORTEST-PATH(Π, i, j)
1  if i == j
2      print i
3  elseif π_ij == NIL
4      print "no path from" i "to" j "exists"
5  else PRINT-ALL-PAIRS-SHORTEST-PATH(Π, i, π_ij)
6      print j
```

## 3. Floyd-Warshall algorithm *(p.10~21)*

### Intermediate Vertex *(p.10)*
- simple path `p = <v_1, v_2, ..., v_l>`의 **intermediate vertex**: p 위에서 v_1과 v_l 사이에 있는 모든 정점 (양 끝점 제외).

### The structure of a shortest path *(p.11~12)*
- Floyd-Warshall은 **intermediate vertex에 대한 관찰**에 기반하며, Θ(V³) 시간이 걸린다. *(p.11)*
- `V = {1, 2, ..., n}`이라 하자. *(p.11)*
- 임의의 정점 쌍 i, j ∈ V에 대해, intermediate vertex가 모두 `{1, 2, ..., k}`에서 나오는 i→j 경로들을 생각하고, 그중 최소 weight 경로를 p라 하자. *(p.11)*
- **k가 p의 intermediate vertex가 아닌 경우**: p의 intermediate vertex는 모두 `{1, 2, ..., k−1}`에 있다. *(p.12)*
- **k가 p의 intermediate vertex인 경우**: p를 `i ⇝(p1) k ⇝(p2) j`로 쪼갠다. *(p.12)*
  - p1(i→k), p2(k→j) 모두 intermediate vertex가 `{1, 2, ..., k−1}`에 있다.
  - p 전체는 intermediate vertex가 `{1, 2, ..., k}`에 있다.

### A recursive solution *(p.13)*
- `d_ij^(k)`: intermediate vertex가 모두 `{1, 2, ..., k}`에 있는 i→j shortest path의 weight.
- 점화식 (25.5):

```
d_ij^(k) = w_ij                                          if k = 0
         = min( d_ij^(k-1), d_ik^(k-1) + d_kj^(k-1) )    if k ≥ 1
```

- 어떤 경로든 intermediate vertex는 모두 `{1, 2, ..., n}`에 있으므로, 행렬 `D^(n) = (d_ij^(n))`이 최종 답이다: 모든 i, j ∈ V에 대해 `d_ij^(n) = δ(i, j)`.

### FLOYD-WARSHALL 의사코드 *(p.14)*

```
FLOYD-WARSHALL(W)
1  n = W.rows
2  D^(0) = W
3  for k = 1 to n
4      let D^(k) = (d_ij^(k)) be a new n x n matrix
5      for i = 1 to n
6          for j = 1 to n
7              d_ij^(k) = min( d_ij^(k-1), d_ik^(k-1) + d_kj^(k-1) )
8  return D^(n)
```

- 수행 시간: **Θ(n³)**.

### 예제 *(p.15~20)*
p.6과 같은 그래프 / W에서 시작. *(p.15)* (바뀐 칸은 슬라이드에서 빨간 원으로 표시됨)

**k = 0 → 1** *(p.16)*

```
D^(0) =                    Π^(0) =
 0   3   8   ∞  -4          NIL  1    1    NIL  1
 ∞   0   ∞   1   7          NIL  NIL  NIL  2    2
 ∞   4   0   ∞   ∞          NIL  3    NIL  NIL  NIL
 2   ∞  -5   0   ∞          4    NIL  4    NIL  NIL
 ∞   ∞   ∞   6   0          NIL  NIL  NIL  5    NIL

D^(1) =                    Π^(1) =
 0   3   8   ∞  -4          NIL  1    1    NIL  1
 ∞   0   ∞   1   7          NIL  NIL  NIL  2    2
 ∞   4   0   ∞   ∞          NIL  3    NIL  NIL  NIL
 2   5  -5   0  -2          4    1    4    NIL  1
 ∞   ∞   ∞   6   0          NIL  NIL  NIL  5    NIL
```
- 바뀐 칸: d_42 = 5, d_45 = −2 / π_42 = 1, π_45 = 1

**k = 2** *(p.17)*

```
D^(2) =                    Π^(2) =
 0   3   8   4  -4          NIL  1    1    2    1
 ∞   0   ∞   1   7          NIL  NIL  NIL  2    2
 ∞   4   0   5  11          NIL  3    NIL  2    2
 2   5  -5   0  -2          4    1    4    NIL  1
 ∞   ∞   ∞   6   0          NIL  NIL  NIL  5    NIL
```
- 바뀐 칸: d_14 = 4, d_34 = 5, d_35 = 11 / π_14 = 2, π_34 = 2, π_35 = 2

**k = 3** *(p.18)*

```
D^(3) =                    Π^(3) =
 0   3   8   4  -4          NIL  1    1    2    1
 ∞   0   ∞   1   7          NIL  NIL  NIL  2    2
 ∞   4   0   5  11          NIL  3    NIL  2    2
 2  -1  -5   0  -2          4    3    4    NIL  1
 ∞   ∞   ∞   6   0          NIL  NIL  NIL  5    NIL
```
- 바뀐 칸: d_42 = −1 / π_42 = 3

**k = 4** *(p.19)*

```
D^(4) =                    Π^(4) =
 0   3  -1   4  -4          NIL  1    4    2    1
 3   0  -4   1  -1          4    NIL  4    2    1
 7   4   0   5   3          4    3    NIL  2    1
 2  -1  -5   0  -2          4    3    4    NIL  1
 8   5   1   6   0          4    3    4    5    NIL
```
- 바뀐 칸: d_13 = −1, d_21 = 3, d_23 = −4, d_25 = −1, d_31 = 7, d_35 = 3, d_51 = 8, d_52 = 5, d_53 = 1
- Π: π_13 = 4, π_21 = 4, π_23 = 4, π_25 = 1, π_31 = 4, π_35 = 1, π_51 = 4, π_52 = 3, π_53 = 4

**k = 5** *(p.20)*

```
D^(5) =                    Π^(5) =
 0   1  -3   2  -4          NIL  3    4    5    1
 3   0  -4   1  -1          4    NIL  4    2    1
 7   4   0   5   3          4    3    NIL  2    1
 2  -1  -5   0  -2          4    3    4    NIL  1
 8   5   1   6   0          4    3    4    5    NIL
```
- 바뀐 칸: d_12 = 1, d_13 = −3, d_14 = 2 / π_12 = 3, π_14 = 5
- D^(5) = p.7의 D, Π^(5) = p.8의 Π.

### Constructing A Shortest Path *(p.21)*
- `π_ij^(k)`: intermediate vertex가 모두 `{1, 2, ..., k}`에 있는 i→j shortest path 위에서 j의 predecessor.

```
π_ij^(0) = NIL   if i = j or w_ij = ∞
         = i     if i ≠ j and w_ij < ∞

π_ij^(k) = π_ij^(k-1)   if d_ij^(k-1) ≤ d_ik^(k-1) + d_kj^(k-1)
         = π_kj^(k-1)   if d_ij^(k-1) > d_ik^(k-1) + d_kj^(k-1)
```

## 4. Transitive Closure of Graph *(p.22)*
- 방향 그래프 `G = (V, E)`, 정점 집합 `V = {1, 2, ..., n}`이 주어졌을 때,
- G의 **transitive closure**는 그래프 `G* = (V, E*)`로 정의한다. 여기서 `E* = {(i, j) : G에서 정점 i에서 정점 j로 가는 경로가 존재}`.

## 수업에서 다룬 섹션
1. SSSP 알고리즘을 |V|번 돌리기 — Dijkstra O(V³) / O(V² lg V + VE lg V), Bellman-Ford O(V²E), dense O(V⁴) (p.3~5)
2. 정의 — W, D, Π 행렬, PRINT-ALL-PAIRS-SHORTEST-PATH (p.6~9)
3. Intermediate vertex와 최단경로의 구조 — k를 안 거치는 경우 / 거치는 경우 (p.10~12)
4. 점화식 d_ij^(k), FLOYD-WARSHALL 의사코드, Θ(n³) (p.13~14)
5. 예제 추적 D^(0)~D^(5) (p.15~20)
6. Π^(k) 점화식으로 최단경로 만들기, 예제의 Π 변화 (p.16~21)
7. Transitive closure 정의 (p.22)
