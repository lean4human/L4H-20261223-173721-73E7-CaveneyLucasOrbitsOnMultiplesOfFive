# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Lucas–Collatz orbits starting at multiples of five

## Original statement

    Let $L_0=2$, $L_1=1$ and $L_{i+2}=L_{i+1}+L_i$. Write a positive integer $n$ as a sum of Lucas numbers by repeatedly subtracting the largest Lucas number at most the remainder. Its word $w(n)$ has a one in each chosen position $i$, counted from zero at the right, and zeros elsewhere, with no leading zeros. Thus $w(1)=10$ and $w(2)=1$.
    
    If $w(n)$ ends in zero and deleting that last zero gives the greedy word $w(m)$ of a positive integer $m$, put $F(n)=m$. In every other case put $F(n)=2n$.
    
    For every positive integer $n$ with $5\mid n$, is there a nonnegative integer $t$ such that
    $$F^{t}(n)\in\{5,70\}?$$
    Here $F^t$ denotes iteration and $F^0(n)=n$. The two targets lie on the short cycle $5,10,5$ and the cycle of period $122$ through $70$, respectively.

## Source or original work

    Geoffrey Caveney proposed this conjecture in A399308 and restated it in A399721. In Open Math Agents, the finite check by ddanila for the reduction by wesleyfei1 covers starts through twenty thousand. Oceanswave and Zjjj10 contributed results on larger finite ranges and short periods for a scaled map. Boundedness and the remaining cycles are unresolved there.

## Definitions and assumptions

    The word uses Lucas weights. A final zero may be removed only when the shortened word is itself the greedy representation of its value.
