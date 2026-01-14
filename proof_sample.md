### Combinatorial Identity Proof: Vandermonde's Identity
**Goal:** Show $\sum_{k=0}^{r} \binom{m}{k} \binom{n}{r-k} = \binom{m+n}{r}$ using a committee selection argument.

**Proof:**
Suppose we have a group of $m$ men and $n$ women, and we want to form a committee of $r$ people. 

1. **Direct Counting:** The number of ways to choose $r$ people from the total $m+n$ people is simply $\binom{m+n}{r}$.

2. **Case-based Counting:** We can also count this by the number of men ($k$) chosen for the committee. If we choose $k$ men, we must choose $r-k$ women to complete the committee. 
   - Ways to choose $k$ men: $\binom{m}{k}$
   - Ways to choose $r-k$ women: $\binom{n}{r-k}$
   - By the product rule, for a fixed $k$, there are $\binom{m}{k} \binom{n}{r-k}$ ways.

Summing over all possible values of $k$ (from 0 to $r$) gives the total ways:
$$\sum_{k=0}^{r} \binom{m}{k} \binom{n}{r-k}$$

Since both methods count the same set of committees, the expressions must be equal. $\blacksquare$
