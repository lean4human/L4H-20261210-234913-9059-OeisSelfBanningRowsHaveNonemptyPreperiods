# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Nonempty preperiods for OEIS A398589 rows with index greater than two

## Original statement

    Joshua B. Weinstein conjectures that every row of index greater than two has a nonempty preperiod. For the infinite greedy row defined below, every positive candidate period must have a mismatch when tested from the first term.
    
    $$
    \forall n\in\mathbb{N},\quad n>2\ \Rightarrow\
    \bigl(\forall p\in\mathbb{N},\ p>0\ \Rightarrow\
      \exists t\in\mathbb{N},\ a_n(t+p)\ne a_n(t)\bigr).
    $$

## Source or original work

    Joshua B. Weinstein, OEIS A398589, first conjecture in the Comments section, September 8, 2026.

## Definitions and assumptions

    For each $n\in\mathbb{N}$, let $a_n$ be the infinite greedy row with $a_n(0)=n$. At time $t>0$, choose the least integer $x\ge n$ that is available. An occurrence at time $s$ forbids that value at the next $x$ positions, so it can be chosen again only at a time $t$ with $s+x<t$.
    
    $$
    a_n(t)=\min\bigl\{x\in\mathbb{N}\mid x\ge n\ \land\
      \bigl(\forall s\in\mathbb{N},\ (s<t\land a_n(s)=x)\Rightarrow s+x<t\bigr)\bigr\}.
    $$
    
    At least one of the $t+1$ labels from $n$ to $n+t$ is absent from the $t$ earlier terms and is therefore available. The OEIS column numbered $t+1$ is the term at time $t$. The rule defines the continuation beyond the displayed entries.
