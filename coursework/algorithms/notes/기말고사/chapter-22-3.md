# Chapter 22-3. Elementary Graph Algorithms — Topological sort

## 1. 로드맵 *(슬라이드 p.147)*
- Graphs: basics, representation
- Searching a graph: BFS, DFS
- **Applications of depth-first search: Topological sort** ← 이번 범위

## 2. 정의 *(슬라이드 p.148)*
- **Topological sort**: DAG(directed acyclic graph)가 주어졌을 때, **모든 간선이 왼쪽에서 오른쪽으로 향하도록** 모든 정점을 일렬로 나열한 것(linear ordering).

## 3. 예제 그래프 — 옷 입는 순서 *(슬라이드 p.149~150)*
- 정점: socks, under shorts, pants, shoes, watch, shirt, belt, tie, jacket
- 간선 (u → v: u를 먼저 입어야 v를 입을 수 있음)
    - under shorts → pants, under shorts → shoes
    - pants → shoes, pants → belt
    - socks → shoes
    - shirt → belt, shirt → tie
    - belt → jacket, tie → jacket
    - watch: 간선 없음
- 위상 정렬 결과 예시 *(p.149)*: socks, under shorts, pants, shoes, watch, shirt, belt, tie, jacket
- **Indegree Array** 초기값 *(p.150)*

| socks | under shorts | pants | shoes | watch | shirt | belt | tie | jacket |
|---|---|---|---|---|---|---|---|---|
| 0 | 0 | 1 | 3 | 0 | 0 | 2 | 1 | 2 |

## 4. 방법 1 — Indegree 배열을 매번 스캔 *(슬라이드 p.151~196)*
- 과정
    1. indegree 배열을 처음부터 스캔해서 **indegree가 0인 정점**을 찾는다.
    2. 그 정점을 결과 리스트(왼쪽부터)에 붙이고, 배열 값을 **-1**로 바꿔 "이미 출력됨" 표시를 한다.
    3. 그 정점에서 나가는 간선의 head 정점들의 indegree를 1씩 줄인다.
    4. 모든 정점이 출력될 때까지 반복.
- 진행 *(p.151~195)*
    - socks 출력(-1) → shoes 3→2
    - under shorts 출력 → pants 1→0, shoes 2→1
    - pants 출력 → shoes 1→0, belt 2→1
    - shoes 출력 → watch 출력 → shirt 출력 → belt 1→0, tie 1→0
    - belt 출력 → jacket 2→1
    - tie 출력 → jacket 1→0
    - jacket 출력
    - 결과: socks, under shorts, pants, shoes, watch, shirt, belt, tie, jacket
- **Time Complexity = O(V²)** *(p.196)*: 정점 하나 출력할 때마다 배열 전체(V)를 스캔하므로.

## 5. 방법 2 — Indegree + 스택 *(슬라이드 p.197~231)*
- **Time Complexity = O(V+E)** *(p.197)*
- 과정
    1. 처음에 indegree 배열을 한 번 스캔해서 indegree 0인 정점을 전부 **스택**에 넣는다. *(p.198)*
        - 스택: shirt, watch, under shorts, socks (socks가 top)
    2. 스택에서 pop한 정점을 출력하고, 그 정점의 나가는 간선을 따라 indegree를 줄인다. **0이 되는 정점은 스택에 push**.
    3. 스택이 빌 때까지 반복.
- 진행 *(p.199~230)*
    - pop socks → shoes 3→2
    - pop under shorts → pants 1→0 (push pants), shoes 2→1
    - pop pants → shoes 1→0 (push), belt 2→1
    - pop shoes → pop watch → pop shirt → belt 1→0, tie 1→0 (둘 다 push)
    - pop belt → jacket 2→1
    - pop tie → jacket 1→0 (push)
    - pop jacket
    - 결과: socks, under shorts, pants, shoes, watch, shirt, belt, tie, jacket
- 각 정점은 한 번 push/pop, 각 간선은 한 번 확인 → **O(V+E)** *(p.231)*

## 6. 방법 3 — DFS 이용 *(슬라이드 p.232)*
- DFS를 돌려 각 정점의 finishing time을 구하고, **finishing time이 큰 순서(내림차순)**로 나열하면 위상 정렬이 된다.
    - 즉, 정점이 finish될 때마다 리스트의 **맨 앞(오른쪽부터 채우기)**에 삽입.
- 예제의 d/f

| socks | under shorts | pants | shoes | watch | shirt | belt | tie | jacket |
|---|---|---|---|---|---|---|---|---|
| 17/18 | 11/16 | 12/15 | 13/14 | 9/10 | 1/8 | 6/7 | 2/5 | 3/4 |

- f 내림차순: socks(18), under shorts(16), pants(15), shoes(14), watch(10), shirt(8), belt(7), tie(5), jacket(4)

## 7. Correctness *(슬라이드 p.233)*
- **Lemma**: directed graph G가 acyclic ⇔ G의 DFS에 **back edge가 없다**.
    - (⇒) back edge가 있다고 가정 → 대우로 증명: back edge (u, v)가 있으면 v는 u의 ancestor이므로 tree path v ⇝ u + 간선 (u, v)가 cycle을 이룬다.
    - (⇐) G가 cycle을 가진다고 가정 → cycle에서 처음 발견되는 정점 v를 잡으면, v.d 시점에 cycle의 나머지 정점은 white path로 도달 가능하므로 전부 v의 descendant가 되고, cycle 상 v의 직전 정점 u에서 v로 가는 간선 (u, v)는 back edge가 된다.
- **핵심**: DAG에서 간선 u → v가 있으면 **v.f < u.f**.
    - 임의의 간선 (u, v)를 탐색할 때 **v는 gray일 수 없다** (gray면 back edge → cycle 존재, 모순).
    - v가 white → v는 u의 descendant가 되어 u보다 먼저 finish → v.f < u.f
    - v가 black → v는 이미 finish → v.f < u.f
    - 따라서 f 내림차순으로 나열하면 모든 간선이 왼쪽→오른쪽.

## 8. Main ideas 정리 *(슬라이드 p.234)*
- 왼쪽부터 **in-degree 0**인 정점을 차례로 배치한다.
- 오른쪽부터 **out-degree 0**인 정점을 차례로 배치한다.
- G에 DFS를 돌리고, **finishing time이 증가하는 순서대로 오른쪽부터** 배치한다.
- **Θ(V+E)** time

## 9. Self-study *(슬라이드 p.235)*
- Exercise 22.4-2: s에서 t로 가는 simple path의 개수를 linear time에 계산
- Exercise 22.4-3: undirected graph의 cycle detection
- Exercise 22.4-5: 또 다른 topological sort 알고리즘

## 10. Programming Assignment *(슬라이드 p.236)*
- Depth-first search and its applications
    - Exercise 22.3-10 (2판 22.3-9) (#1): edge classification을 포함한 DFS
    - Exercise 22.3-12 (2판 22.3-11) (#2): connected component 식별
    - Topological sort (#3): 입력이 DAG인지 아닌지도 판별해야 함

---

## 수업에서 다룬 섹션
1. 정의, 예제 그래프(옷 입는 순서), Indegree Array (p.148~150)
2. 방법 1: Indegree 배열 스캔, O(V²) (p.151~196)
3. 방법 2: Indegree + 스택, O(V+E), 큐 버전과 사이클 판별 (p.197~231)
4. 방법 3: DFS finishing time 내림차순 (p.232)
5. Correctness: acyclic ⇔ back edge 없음, v.f < u.f (p.233)
6. Main ideas 정리 (p.234)
7. Self-study / Programming Assignment 안내 (p.235~236)
