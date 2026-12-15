# Signed expansion of the pure condition at a separator

## Original statement

The pure condition equals a signed sum of products of the two augmented pure conditions over all allocations giving each side of order $m$ exactly $dm-\binom{d+1}2$ edges. Each sign is fixed independently of coordinates.

## Source or original work

Oren Dubin and Yuval Peled, arXiv 2612.01128v1, Lemma 4.1.

## Definitions and assumptions

Fix $d\ge2$. A simple graph on $n\ge d+2$ vertices has $dn-\binom{d+1}2$ edges and full generic rigidity row rank in dimension $d$. Fix two proper vertex subsets covering the graph, meeting in a set $S$ of $d$ vertices, with no cross edges outside $S$. Allocate all missing edges inside $S$ between the two induced sides. Use pure conditions normalized by the complete anchor determinant, assigning zero to dependent graphs. Each graph is assigned a polynomial in its vertex coordinates satisfying this normalization for all choices of anchors.

[Portal preparation and Lean input](lean/preparation/portal-publication/README.md)

## Original paper

On the structure of minimally weakly saturated graphs for cliques

https://arxiv.org/pdf/2612.01128v1

File SHA-256: 51c21ee4707a66bd6eb135613aa00a86d2664fbfb0854def745dc75ebb2b794b

p. 11, Lemma 4.1

Lemma 4.1. Let G be a minimally d-rigid graph with a separator S of size d, and let
U1,U2 be the sides of an S-decomposition. Write $F=\binom{S}{2}\setminus E(G)$ and $H_i(F_i)=G[U_i]+F_i$ for $F_i\subseteq F$. Then $P_G=\sum_{F=F_1\dot\cup F_2}\varepsilon(F_1,F_2)P_{H_1(F_1)}P_{H_2(F_2)}$, where the sum is over partitions for which $|E(H_i(F_i))|=d|U_i|-\binom{d+1}{2}$ for $i=1,2$, and each $\varepsilon(F_1,F_2)$ is a sign.
