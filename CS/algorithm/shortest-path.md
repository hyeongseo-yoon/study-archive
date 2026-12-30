---
created: 2026-12-30
tags:
  - review
---

# 최단 경로 (Shortest Path)

관련 노트: [[02.Area/archive/CS/algorithm/graph-search]] · [[02.Area/archive/CS/algorithm/heap-priority-queue]] · [[02.Area/archive/CS/algorithm/dynamic-programming]]

## 정의

**최단 경로**: 두 정점을 잇는 경로 중 간선 가중치 합이 가장 작은 것. 그 가중치를 δ(u, v)로 씀.

- 최단 경로의 부분 경로도 최단 경로임 (optimal substructure)
- 사이클 없는 최단 경로가 존재함 → 간선 수 ≤ |V| − 1
- 음수 간선 자체는 괜찮음. **시작점에서 도달 가능한 음수 사이클**이 있으면 계속 돌수록 줄어들어 정의되지 않음

## Relaxation

모든 single-source 알고리즘의 공통 동작. u를 거쳐 가는 게 더 짧으면 갱신함.

```
RELAX(u, v, w)
    if v.d > u.d + w(u, v)
        v.d = u.d + w(u, v)
        v.π = u
```

- `d`는 항상 실제 최단 거리 이상이고, 갱신되면서 실제 값으로 내려감
- 경로 전체 대신 직전 정점 `π`만 저장하면 O(V) 공간으로 모든 경로를 복원함

## 알고리즘 선택

| 상황 | 알고리즘 | 시간 |
|---|---|---|
| 가중치 없음 | BFS | O(V + E) |
| DAG | 위상 정렬 순서로 relax | O(V + E) |
| 가중치 0 이상 | Dijkstra | 배열 O(V²), heap O((V + E) lg V) |
| 음수 간선 있음 | Bellman-Ford | O(VE) |
| 모든 쌍 | Floyd-Warshall | Θ(V³) |

## Dijkstra

```
DIJKSTRA(G, w, s)
    INITIALIZE-SINGLE-SOURCE(G, s)      // 모든 d = ∞, π = NIL, s.d = 0
    S = Ø
    Q = G.V
    while Q ≠ Ø
        u = EXTRACT-MIN(Q)
        S = S ∪ {u}
        for each v ∈ G.Adj[u]
            RELAX(u, v, w)
```

- d가 가장 작은 정점을 꺼내는 순간 그 거리를 확정함 (greedy)
- 맞는 이유: 더 짧은 경로가 있다면 S 바깥의 다른 정점 y를 거쳐야 하는데, 그러면 y.d가 더 작아서 y가 먼저 꺼내졌어야 함
- 음수 간선이 있으면 안 되는 이유: 돌아가는 길이 더 짧아질 수 있어서 위 논리가 깨짐

## Bellman-Ford

```
BELLMAN-FORD(G, w, s)
    INITIALIZE-SINGLE-SOURCE(G, s)
    for i = 1 to |G.V| − 1
        for each edge (u, v) ∈ G.E
            RELAX(u, v, w)
    for each edge (u, v) ∈ G.E
        if v.d > u.d + w(u, v)
            return FALSE
    return TRUE
```

- |V| − 1번인 이유: 최단 경로의 간선이 최대 |V| − 1개고, i번째 pass가 끝나면 간선 i개 이하인 최단 경로가 확정됨
- 그 뒤에도 갱신되는 간선이 있으면 도달 가능한 음수 사이클이 있는 것 → FALSE

## DAG

위상 정렬 순서대로 정점마다 나가는 간선을 한 번씩 relax함.

- 순서상 앞 정점의 거리가 이미 확정되어 있어서 한 번이면 충분함
- 사이클이 없으니 음수 간선도 가능

## Floyd-Warshall

**d_ij^(k)**: 중간 정점으로 {1, ..., k}만 쓸 수 있을 때 i에서 j까지의 최단 거리.

$$d_{ij}^{(k)} = \min\left(d_{ij}^{(k-1)},\ d_{ik}^{(k-1)} + d_{kj}^{(k-1)}\right)$$

- 왼쪽은 k를 안 거치는 경우, 오른쪽은 거치는 경우. 두 경우를 비교하는 DP임

```
FLOYD-WARSHALL(W)
    n = W.rows
    D^(0) = W
    for k = 1 to n
        for i = 1 to n
            for j = 1 to n
                d_ij^(k) = min(d_ij^(k-1), d_ik^(k-1) + d_kj^(k-1))
    return D^(n)
```

- **k가 가장 바깥 루프**여야 함. k−1 단계가 전부 끝나야 k 단계를 계산할 수 있음
- 음수 간선 가능
- 비교: SSSP를 V번 돌리면 Dijkstra(배열) O(V³), Bellman-Ford O(V²E)
