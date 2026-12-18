+++
date = '2026-12-18T07:18:54-05:00'
draft = true
title = 'Test'
+++


##Finite Fields

In ML-KEM, we work over the finite field $\mathbb{F}_{3329}$.

Consider the polynomial quotient ring:

$$
R_q = \frac{\mathbb{F}_q[X]}{(X^{256}+1)}.
$$

The number theoertic transform will statisy

$$
\operatorname{NTT}^{-1}(\operatorname{NTT}(f)) = f.
$$
