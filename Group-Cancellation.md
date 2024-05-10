## Statement
If $a, b, c$ are elements of a [[Group]] $G$, then $ba = ca \implies b = c$, and $ab = ac \implies b = c$.

## Explanation

## Proof(s)
Let $a, b, c \in G$ and suppose $ab = ac$.\
Since $G$ is a [[Group]], all elements have inverses - particularly $a$.\
Let $a^{-1}$ be the inverse of $a$.\
Then

$$\begin{align*}
ab &= ac\\
\iff a^{-1} a b &= a^{-1} a c & \text{left multiplying by $a^{-1}$}\\
\iff b &= c
\end{align*}$$

and

$$\begin{align*}
ba &= ca\\
\iff baa^{-1} &= caa^{-1} & \text{right multiplying by $a^{-1}$}\\
\iff b &= c
\end{align*}$$

as wanted.

## History

## Applications

## Links
### Dependencies
- [[Group]]
### Dependents

## Sources
