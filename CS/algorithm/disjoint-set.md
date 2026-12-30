---
created: 2026-12-30
tags:
  - review
---

# 서로소 집합 (Disjoint Set, Union-Find)

관련 노트: [[02.Area/archive/CS/algorithm/minimum-spanning-tree]] · [[02.Area/archive/CS/algorithm/amortized-analysis]]

## 정의

**Disjoint set 자료구조**: 서로 겹치지 않는 집합들을 관리하면서, 두 집합을 합치고 어떤 원소가 어느 집합에 속하는지 찾는 자료구조.

각 집합은 대표 원소(representative)로 식별함.

| 연산 | 역할 |
|---|---|
| MAKE-SET(x) | x 하나로 된 집합 생성 |
| UNION(x, y) | x의 집합과 y의 집합을 합침 |
| FIND-SET(x) | x가 속한 집합의 대표 원소 반환 |

두 원소가 같은 집합인지 확인: `FIND-SET(x) == FIND-SET(y)`

## 왜 쓰는가

- Connected component: 간선 (u, v)마다 대표가 다르면 UNION
- 간선이 계속 추가되는 그래프에 유리함. DFS는 매번 Θ(V+E)로 다시 돌아야 하지만, 여기서는 UNION 한 번이면 됨
- Kruskal의 사이클 검사

## 표현 1 — Linked list

모든 원소가 대표를 직접 가리킴.

- MAKE-SET, FIND-SET: Θ(1)
- UNION: 붙는 쪽 원소들의 대표 포인터를 전부 바꿔야 해서 Θ(붙는 list 길이)
- **Weighted-union**: 짧은 list를 긴 list에 붙임. 포인터가 바뀔 때마다 속한 집합 크기가 2배 이상 → 원소당 최대 lg n번

## 표현 2 — Forest

각 원소가 부모만 가리킴. root가 대표.

```
MAKE-SET(x)
    x.p = x
    x.rank = 0

FIND-SET(x)
    if x ≠ x.p
        x.p = FIND-SET(x.p)      // path compression
    return x.p

UNION(x, y)
    LINK(FIND-SET(x), FIND-SET(y))

LINK(x, y)                        // union by rank
    if x.rank > y.rank
        y.p = x
    else
        x.p = y
        if x.rank == y.rank
            y.rank = y.rank + 1
```

- **Union by rank**: rank(높이의 상한)가 작은 root를 큰 root 밑에 붙임. 트리가 높아지는 걸 막음
- **Path compression**: FIND-SET 하면서 지나온 노드를 전부 root에 직접 연결. 다음 검색이 빨라짐

## 복잡도 비교

연산 총 m개, 원소 n개 기준.

| 표현 | m개 연산 |
|---|---|
| Linked list, 단순 union | O(m + n²) |
| Linked list + weighted-union | O(m + n lg n) |
| Forest + rank + path compression | O(m α(n)) |

α(n)은 현실적인 모든 n에서 4 이하라 연산당 거의 상수임.
