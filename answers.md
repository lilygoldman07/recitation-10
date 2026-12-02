# CMPS 2200 Recitation 10

## Answers

**Name:**Lily Goldman


Place all written answers from `recitation-10.md` here for easier grading.



- **1) (3 pts)** In star contraction, what is the probability that a vertex $v$ with degree $d$ is removed?

  Each vertex flips a fair coin: heads means it becomes a star center, tails means it becomes a satellite. $v$ is removed when it flips tails **and** at least one of its $d$ neighbors flips heads, so it can join that neighbor's star.

  - $P(v \text{ flips tails}) = \frac{1}{2}$
  - $P(\text{at least one neighbor flips heads}) = 1 - \left(\frac{1}{2}\right)^d$

  So $P(v \text{ is removed}) = \frac{1}{2}\left(1 - \frac{1}{2^d}\right)$.

  (For $d \ge 1$ this is at least $\frac{1}{4}$. If $d = 0$, $v$ is never removed.)

- **2) (2 pts)** Suppose I come up with a contraction algorithm that is guaranteed to reduce $|V|$ by 5 at each iteration. In Big-Oh notation, what is the worst-case number of iterations this contraction algorithm will have?

  Each iteration removes only a constant number of vertices (5), so it takes about $n/5$ iterations to get down to a single vertex. That is $O(n)$ iterations.

  This is much worse than reducing $|V|$ by a constant *fraction* each round (like star contraction), which needs only $O(\log n)$ iterations.