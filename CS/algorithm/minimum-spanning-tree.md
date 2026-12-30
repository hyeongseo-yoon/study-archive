---
created: 2026-12-30
tags:
  - review
---

# 최소 신장 트리 (Minimum Spanning Tree)

관련 노트: [[02.Area/archive/CS/algorithm/disjoint-set]] · [[02.Area/archive/CS/algorithm/heap-priority-queue]] · [[02.Area/archive/CS/algorithm/graph-search]]

## 정의

**MST**: 가중치가 있는 무방향 그래프에서 모든 정점을 연결하는 트리 중 간선 가중치 합이 최소인 것.

- 간선 수는 항상 |V| − 1
- 가중치가 같은 간선이 있으면 MST가 여러 개일 수 있음. 총 비용은 같음

## 원리 — safe edge를 하나씩 추가

- **Cut (S, V−S)**: 정점을 두 그룹으로 나눈 것
- **Light edge**: cut을 가로지르는 간선 중 가중치가 최소인 것
- **Safe edge**: 지금까지 고른 간선 집합 A에 추가해도 여전히 어떤 MST의 일부인 간선

**핵심 정리**: A의 간선이 하나도 가로지르지 않는 cut을 잡으면, 그 cut의 light edge는 A에 safe함.

증명 아이디어 (교환 논법):

1. A를 포함하는 MST T가 light edge (u, v)를 포함하지 않는다고 가정
2. T에는 u에서 v로 가는 경로가 있고, 그 경로 어딘가에 cut을 가로지르는 간선 (x, y)가 있음
3. (x, y)를 빼고 (u, v)를 넣어도 spanning tree임
4. w(u, v) ≤ w(x, y)라서 비용이 늘지 않음 → 이것도 MST

두 알고리즘은 이 정리에서 cut을 잡는 방법만 다름.

## Prim vs Kruskal

| | Prim | Kruskal |
|---|---|---|
| 아이디어 | 트리 하나를 키움 | 여러 트리(forest)를 합침 |
| 고르는 간선 | 트리와 바깥을 잇는 최소 간선 | 서로 다른 트리를 잇는 최소 간선 |
| 자료구조 | min-priority queue | disjoint set |
| 시간 | 배열 O(V²), heap O(E lg V) | O(E lg V), 정렬이 지배 |

### Prim

```
MST-PRIM(G, w, r)
    for each u ∈ G.V
        u.key = ∞
        u.π = NIL
    r.key = 0
    Q = G.V
    while Q ≠ Ø
        u = EXTRACT-MIN(Q)
        for each v ∈ G.Adj[u]
            if v ∈ Q and w(u, v) < v.key
                v.π = u
                v.key = w(u, v)
```

- `key` = 현재 트리와 연결하는 최소 간선 가중치. 시작점부터의 거리가 아님 (Dijkstra와의 차이)

### Kruskal

```
MST-KRUSKAL(G, w)
    A = Ø
    for each v ∈ G.V
        MAKE-SET(v)
    sort the edges of G.E by weight w
    for each edge (u, v) ∈ G.E, in nondecreasing order
        if FIND-SET(u) ≠ FIND-SET(v)
            A = A ∪ {(u, v)}
            UNION(u, v)
    return A
```

- FIND-SET이 같으면 이미 연결된 상태라, 추가하면 사이클이 생김 → 버림
