# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Minimum order in Schütte’s tournament problem for triples

## Original statement

    The smallest order of a tournament in which every set of $3$ vertices has a common external dominator is $19$. Order $19$ is attained and every admissible order is at least $19$.

## Source or original work

    Esther Szekeres and George Szekeres, On a Problem of Schütte and Erdös, The Mathematical Gazette 49 (1965), 290–293. Printed p. 293, exact minimum for property S with parameter three

## Definitions and assumptions

    A tournament has no loops and exactly one directed edge between each pair of distinct vertices. Write $x\to y$ for an edge from $x$ to $y$. For a positive integer $k$, an order $m$ is admissible if $m\ge k$ and some tournament of order $m$ has Schütte's property $S_k$. This property is
    $$\forall E\subseteq V,\quad |E|=k\ \Longrightarrow\ \exists x\in V\setminus E,\ \forall y\in E,\ x\to y.$$
