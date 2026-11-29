# Chapter 23: Minimum Spanning Trees

```dataviewjs
await dv.view("02.Area/archive/coursework/_nav")
```

*Slides from Heejin Park, Hanyang Univ. / 파일: `23_Minimum Spanning Trees.pdf` (슬라이드 p.1~111)*

## 예제 그래프 (이 장 전체에서 사용)
- 정점: a, b, c, d, e, f, g, h, i
- 간선(가중치): (a,b)4, (a,h)8, (b,c)8, (b,h)11, (c,d)7, (c,i)2, (c,f)4, (d,e)9, (d,f)14, (e,f)10, (f,g)2, (g,h)1, (g,i)6, (h,i)7

## 1. Weighted undirected graph *(슬라이드 p.2)*
- **Weighted undirected graph** G = (V, E): 각 간선 (u, v) ∈ E마다 가중치 w(u, v)가 있다.

## 2. Spanning tree *(p.3~4)*
- **Spanning tree**: G의 모든 정점을 포함하고, 간선은 G의 간선 중에서 골라 만든 트리.
- spanning tree는 여러 개 존재한다. *(p.3~4: 같은 그래프의 서로 다른 spanning tree 예시)*

## 3. Minimum spanning tree *(p.5)*
- **Cost of a spanning tree**: `w(T) = Σ_{(u,v)∈T} w(u, v)`
- **Minimum-spanning-tree problem**: cost가 가장 작은 spanning tree를 찾는 문제.
- T는 acyclic이고 모든 정점을 연결 → 트리.

## 4. GENERIC-MST와 safe edge *(p.6)*
```
GENERIC-MST(G, w)
1 A = Ø
2 while A does not form a spanning tree
3     do find an edge (u, v) that is safe for A
4     A = A ∪ {(u, v)}
5 return A
```
- MST를 간선 하나씩 키워 나간다.
- A ∪ {(u, v)}도 어떤 MST의 부분집합이 되도록 (u, v)를 추가한다.
- **Safe edge**: A에 추가해도 A ∪ {(u, v)}가 여전히 어떤 MST의 부분집합이 되는 간선.

## 5. Prim's algorithm — 배열(cost/pre 표) 예제 *(p.7~22)*
- 시작 정점 a. 표의 `cost`는 트리와 연결하는 최소 간선 가중치, `pre`는 그 간선의 반대쪽 정점.
- 초기 *(p.7)*: cost a=0, 나머지 ∞ / pre a=a
- a 선택 → b=4(a), h=8(a) *(p.8)*
- b 선택(4) → c=8(b) *(p.9~10)*
- c 선택(8) → d=7(c), f=4(c), i=2(c) *(p.11~12)*
- i 선택(2) → g=6(i), h=7(i) *(p.13~14)*
- f 선택(4) → e=10(f), g=2(f) *(p.15~16)*
- g 선택(2) → h=1(g) *(p.17~18)*
- h 선택(1) → 갱신 없음 *(p.19)*
- d 선택(7) → e=9(d) *(p.20~21)*
- e 선택(9) → 종료 *(p.22)*
- 최종 표: cost `0 4 8 7 9 4 2 1 2` / pre `a a b c d c f g c` (a~i 순)
- MST 간선: (a,b)4, (b,c)8, (c,d)7, (d,e)9, (c,f)4, (f,g)2, (g,h)1, (c,i)2 → 총 cost 37

## 6. Prim's algorithm — min-priority queue(min-heap) 예제 *(p.23~83)*
- 모든 정점을 key로 min-heap에 넣고(초기 a=0, 나머지 ∞), EXTRACT-MIN으로 꺼낸 뒤 인접 정점의 key가 줄면 heap에서 위로 올린다(decrease-key).
- 하단 표는 각 정점의 π(pre).
- a 추출 *(p.23~32)*: 마지막 원소 i를 루트로 올려 heapify → b.key=4, π=a로 감소 후 위로 이동 → h.key=8, π=a로 감소 후 위로 이동
- b 추출 *(p.33~38)*: heapify → c.key=8, π=b, 위로 이동
- c 추출 *(p.39~52)*: heapify → d=7(c), f=4(c), i=2(c) 차례로 감소·이동
- i 추출 *(p.53~61)*: heapify → g=6(i), h=7(i)
- f 추출 *(p.62~69)*: heapify → e=10(f), g=2(f)
- g 추출 *(p.70~75)*: heapify → h=1(g)
- h 추출 *(p.76~78)*: 갱신 없음
- d 추출 *(p.79~82)*: e=9(d)
- e 추출 → heap 비어 종료 *(p.83)*
- 최종 π: b=a, c=b, d=c, e=d, f=c, g=f, h=g, i=c (배열 버전과 동일한 MST)

## 7. MST-PRIM 의사코드 *(p.84)*
```
MST-PRIM(G, w, r)
1  for each u ∈ G.V
2      u.key = ∞
3      u.π = NIL
4  r.key = 0
5  Q = G.V
6  while Q ≠ Ø
7      u = EXTRACT-MIN(Q)
8      for each v ∈ G.Adj[u]
9          if v ∈ Q and w(u, v) < v.key
10             v.π = u
11             v.key = w(u, v)
```

## 8. Cut, crossing, respect, light edge *(p.85~86)*
- **Cut (S, V − S)**: undirected graph G = (V, E)의 정점 집합 V의 partition.
- **Crosses the cut**: 간선 (u, v)의 한 끝점은 S에, 다른 끝점은 V − S에 있으면 그 간선은 cut을 가로지른다.
- **A cut respects a set A of edges**: A의 어떤 간선도 cut을 가로지르지 않는다.
- **Light edge**: cut을 가로지르는 간선 중 가중치가 최소인 간선.

## 9. Theorem 23.1 *(p.87~91)*
- **명제**: 어떤 MST에 포함된 간선 부분집합 A, A를 respect하는 cut이 있을 때, 그 cut을 가로지르는 light edge는 A에 대해 safe하다.
- **증명 개요** *(p.87)*: A를 포함하는 MST T를 잡고, T가 light edge (u, v)를 포함하지 않는다고 가정 → A ∪ {(u, v)}를 포함하는 다른 MST T′를 만든다.
- *(p.88)* (u, v)는 T 안의 u→v 경로 p의 간선들과 cycle을 이룬다. u, v는 cut의 반대편에 있으므로, p 위에 cut을 가로지르는 T의 간선이 최소 하나 있다. 그중 하나를 (x, y)라 한다.
- *(p.89)*
    - (x, y)는 A에 없다 — cut이 A를 respect하므로.
    - (x, y)를 제거하면 T가 두 component로 나뉜다 — (x, y)가 T에서 u→v의 유일한 경로 위에 있으므로.
    - (u, v)를 추가하면 다시 연결되어 새 spanning tree `T′ = T − {(x, y)} ∪ {(u, v)}`
- *(p.90)* T′가 MST임을 보임: (u, v)는 light edge이고 (x, y)도 같은 cut을 가로지르므로 w(u, v) ≤ w(x, y).
```
w(T′) = w(T) − w(x, y) + w(u, v)
      ≤ w(T)
```
  T는 MST이므로 w(T) ≤ w(T′) → T′도 MST.
- *(p.91)* (u, v)가 safe함: A ⊆ T이고 (x, y) ∉ A ⇒ A ⊆ T′, 따라서 A ∪ {(u, v)} ⊆ T′. T′가 MST이므로 (u, v)는 A에 대해 safe.

## 10. Corollary 23.2 *(p.92~93)*
- G = (V, E), A ⊆ E는 어떤 MST에 포함, C = (V_C, E_C)는 forest G_A = (V, A)의 connected component(tree).
- (u, v)가 C를 G_A의 다른 component와 잇는 light edge이면, (u, v)는 A에 대해 safe.
- **증명** *(p.93)*: cut (V_C, V − V_C)는 A를 respect하고, (u, v)는 이 cut의 light edge → Theorem 23.1에 의해 safe.

## 11. Prim's algorithm의 정당성 *(p.94)*
- A의 간선들은 항상 하나의 트리를 이룬다.
- 임의의 root r에서 시작해 V의 모든 정점을 span할 때까지 자란다.
- 매 단계 A를 G_A = (V, A)의 고립된 정점과 잇는 light edge를 추가한다.
- Corollary 23.2에 의해 이 규칙은 safe edge만 추가 → 종료 시 A는 MST.

## 12. Kruskal's algorithm 아이디어와 정당성 *(p.95)*
- forest의 서로 다른 두 트리를 잇는 모든 간선 중 가중치 최소인 (u, v)를 safe edge로 고른다.
- (u, v)가 잇는 두 트리를 C1, C2라 하면, (u, v)는 C1을 다른 트리와 잇는 light edge → Corollary 23.2에 의해 C1에 대해 safe.

## 13. Kruskal's algorithm 예제 *(p.96~110)*
- disjoint-set forest(union by rank, 숫자는 rank)로 집합을 관리. 처음엔 모든 정점이 rank 0의 단독 집합 *(p.96)*.
- 간선을 가중치 오름차순으로 검사:
    - (a) (h,g)1 채택 *(p.97)*
    - (b) (i,c)2 채택 *(p.98)*
    - (c) (g,f)2 채택 *(p.99)*
    - (d) (a,b)4 채택 *(p.100)*
    - (e) (c,f)4 채택 *(p.101)*
    - (f) (i,g)6 거부 — 같은 집합(cycle) *(p.102)*
    - (g) (c,d)7 채택 *(p.103)*
    - (h) (h,i)7 거부 *(p.104)*
    - (i) (a,h)8 채택 *(p.105)*
    - (j) (b,c)8 거부 *(p.106)*
    - (k) (d,e)9 채택 *(p.107)*
    - (l) (e,f)10 거부 *(p.108)*
    - (m) (b,h)11 거부 *(p.109)*
    - (n) (d,f)14 거부 — 모든 정점이 하나의 집합 *(p.110)*
- 오른쪽 forest 그림은 union by rank + path compression 적용 (예: (f)에서 FIND-SET(g) 후 g가 루트 i 바로 밑으로 붙음)
- 채택 간선 8개 = |V| − 1, 총 cost 37 (Prim과 간선 일부는 다르지만 cost 동일: (b,c) 대신 (a,h))

## 14. MST-KRUSKAL 의사코드 *(p.111)*
```
MST-KRUSKAL(G, w)
1 A = Ø
2 for each vertex v ∈ G.V
3     MAKE-SET(v)
4 sort the edges of G.E into nondecreasing order by weight w
5 for each edge (u, v) ∈ G.E, taken in nondecreasing order by weight
6     if FIND-SET(u) ≠ FIND-SET(v)
7         A = A ∪ {(u, v)}
8         UNION(u, v)
9 return A
```

## 수업에서 다룬 섹션
1. Weighted graph, spanning tree, MST 정의 (p.2~5)
2. GENERIC-MST와 safe edge, loop invariant (p.6)
3. Prim: cost/pre 배열 예제 (p.7~22)
4. Prim: min-heap 예제 (p.23~83)
5. MST-PRIM 의사코드, `v ∈ Q` 조건 (p.84)
6. Cut / crosses / respects / light edge (p.85~86)
7. Theorem 23.1과 증명 (p.87~91)
8. Corollary 23.2 (p.92~93)
9. Prim의 정당성 (p.94)
10. Kruskal의 아이디어와 정당성 (p.95)
11. Kruskal 예제 (p.96~110)
12. MST-KRUSKAL 의사코드 (p.111)
