# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Shellability of cut complexes of single-layer hexagonal grid graphs

## Original statement

    Is $\Delta_k(H_{1\times m\times n})$ shellable for all integers $m,n\ge 1$ and $k\ge 4$?
    
    For a finite simple graph $G$ with vertex set $V$, the facets of $\Delta_k(G)$ are the complements $V\setminus T$ of the sets $T\subseteq V$ with $|T|=k$ whose induced subgraph $G[T]$ is disconnected. The faces are all subsets of these facets.
    
    A shelling is an ordering $F_1,\ldots,F_s$ of all the facets such that for every $1\le i<j\le s$ there are an index $1\le \ell<j$ and a vertex $v\in F_j\setminus F_i$ with $F_\ell\cap F_j=F_j\setminus\{v\}$. When there are no facets, the complex is void and the empty order is a shelling.

## Source or original work

    Himanshu Chandrakar, On Shellability of 3-Cut Complexes of Hexagonal Grid Graphs, third arXiv version, 9 December 2026. Question Five dot One on page seventeen.

## Definitions and assumptions

    For positive integers $m,n$, put $q=n+mn$ and $h=m+q$. In Definition 2.1, the simple graph $H_{1\times m\times n}$ has vertex labels in $[1,2m+2n+2mn]$. Each interval below consists of the integers between its endpoints, inclusive. The undirected edge set is $E_1\cup E_2\cup E_3\cup E_4$.
    
    $$
    \begin{aligned}
    E_1&=\bigl\{\{i,i+h\}:i\in[1,m]\cup[q+1,h]\bigr\},\\
    E_2&=\bigl\{\{i,i+q\}:i\in[m+1,h]\bigr\},\\
    E_3&=\bigl\{\{i,i+h+1\}:i\in[1,h-1]\bigr\},\\
    E_4&=\bigcup_{t=1}^{n-1}\bigl\{\{i,i+h+2\}:t(m+1)\le i\le t(m+1)+m-1\bigr\}.
    \end{aligned}
    $$
    
    The fourth family is empty when $n=1$.
