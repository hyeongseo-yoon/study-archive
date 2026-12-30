---
created: 2026-12-30
tags:
  - review
---

# 그래프 탐색 (BFS, DFS, 위상 정렬)

관련 노트: [[02.Area/archive/CS/algorithm/shortest-path]] · [[02.Area/archive/CS/algorithm/minimum-spanning-tree]]

## 그래프 표현

| | Adjacency list | Adjacency matrix |
|---|---|---|
| 공간 | Θ(V + E) | Θ(V²) |
| 간선 (u, v) 존재 확인 | O(V) | Θ(1) |
| 모든 간선 방문 | Θ(V + E) | Θ(V²) |
| 유리한 경우 | sparse | dense |

## BFS — O(V + E)

**BFS**: 시작점에서 가까운 정점부터(거리 순으로) 발견하는 탐색. queue를 씀.

```
BFS(G, s)
    for each u ∈ G.V − {s}
        u.color = WHITE, u.d = ∞, u.π = NIL
    s.color = GRAY, s.d = 0, s.π = NIL
    Q = Ø
    ENQUEUE(Q, s)
    while Q ≠ Ø
        u = DEQUEUE(Q)
        for each v ∈ G.Adj[u]
            if v.color == WHITE
                v.color = GRAY
                v.d = u.d + 1
                v.π = u
                ENQUEUE(Q, v)
        u.color = BLACK
```

- `d` = 시작점에서의 최단 간선 수 → 가중치 없는 그래프의 최단 경로
- `π`를 따라가면 경로 복원. π 간선을 모으면 breadth-first tree
- 색: white(미발견) → gray(queue 안) → black(처리 끝)

## DFS — Θ(V + E)

**DFS**: 갈 수 있는 데까지 깊이 들어갔다가 막히면 되돌아오는 탐색. 재귀(stack)를 씀.

```
DFS(G)
    for each u ∈ G.V
        u.color = WHITE, u.π = NIL
    time = 0
    for each u ∈ G.V
        if u.color == WHITE
            DFS-VISIT(G, u)

DFS-VISIT(G, u)
    time = time + 1
    u.d = time
    u.color = GRAY
    for each v ∈ G.Adj[u]
        if v.color == WHITE
            v.π = u
            DFS-VISIT(G, v)
    u.color = BLACK
    time = time + 1
    u.f = time
```

- `d` = 발견 시각, `f` = 종료 시각. BFS의 `d`(거리)와 의미가 다름
- **Parenthesis theorem**: 두 정점의 [d, f] 구간은 완전히 포함되거나(조상-자손) 아예 겹치지 않음

### 간선 분류

간선 (u, v)를 처음 탐색할 때 v의 색으로 판단함.

| v의 색 | 종류 | 의미 |
|---|---|---|
| white | tree edge | DFS 트리의 간선 |
| gray | back edge | 조상으로 돌아감 = **사이클** (self-loop 포함) |
| black, u.d < v.d | forward edge | 이미 끝난 자손으로 감 |
| black, v.d < u.d | cross edge | 조상-자손 관계가 아님 |

- 무방향 그래프에는 tree edge와 back edge만 있음
- **방향 그래프에 사이클 없음 ⇔ DFS에 back edge 없음**

## 위상 정렬 (Topological Sort)

**위상 정렬**: DAG의 모든 간선이 왼쪽에서 오른쪽을 향하도록 정점을 일렬로 나열한 것. 선후 관계가 있는 작업 순서를 정할 때 씀.

| 방법 | 원리 | 시간 |
|---|---|---|
| indegree 배열 스캔 | indegree 0인 정점을 매번 배열 전체에서 찾음 | O(V²) |
| indegree + stack/queue | indegree가 0이 되는 순간 넣어두고 꺼내 씀 | O(V + E) |
| DFS | 종료 시각 f의 내림차순으로 나열 | Θ(V + E) |

- indegree 방식에서 출력된 정점이 V개보다 적으면 사이클이 있는 것
- DFS 방식이 맞는 이유: DAG에서 간선 u → v가 있으면 항상 v.f < u.f
    - v가 white면 u의 자손이 되어 먼저 끝남
    - v가 black이면 이미 끝남
    - v가 gray면 back edge라 사이클이 생겨 모순
