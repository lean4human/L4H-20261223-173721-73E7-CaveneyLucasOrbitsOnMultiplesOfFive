# Lucas–Collatz orbits starting at multiples of five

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

[Portal preparation and Lean input](lean/preparation/portal-publication/README.md)

## Original paper

Four cycles of the Lucas–Collatz map

https://raw.githubusercontent.com/oeis/oeisdata/9b59c758280f870fb681f548fc4827e5ee2fc91c/seq/A399/A399721.seq

Paper 6b2b8b9a48baa47a9b8b3ee7 / 7 / root

SHA-256: 119f394d399378182e906ad2c3244ce48d1c844d052dfc0749b2a0b8d88907a9

Geoffrey Caveney, OEIS A399721, revision six, lines five and six. Second clause of the conjecture, starting values divisible by five.

%N A399721 The map of the "Lucas-Collatz" function: if n is Lucas-odd (A399306), then a(n)=2*n; if n is Lucas-even (A399305), then a(n) is the integer whose minimal Lucas representation (A130310) results from removing the final 0 of A130310(n).
%C A399721 Conjecture: Under repeated iteration of this function, the orbit of every positive integer that is not a multiple of 5 reaches either the cycle 2, 4, 3, 1, 2 or the long cycle of 23 (A399307), and the orbit of every positive multiple of 5 reaches either the cycle 5, 10, 5 or the long cycle of 70 (A399308).
