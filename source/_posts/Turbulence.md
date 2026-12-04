---
title: Turbulence
math: true
date: 2026-12-04 13:02:35
updated: 2026-12-04 13:02:35
categories:
    - fluid
tags:
---

- Frisch, U. (1995). *Turbulence: The legacy of A. N. Kolmogorov*. Cambridge University Press.

<!-- more -->

## A model for deterministic chaos

- poor man's Navier-Stokes equation:
    $$
    v_{t+1}=1-2v_t^2,\quad v_0=\varpi,\quad t=0,1,2,\cdots \tag{3.1}
    $$
    $$
    \left.
    \begin{array}{ccccccc}
    v_{t+1}-v_t & = & -2v_t^2 & - & v_t & + & 1 \\
    \partial_t\boldsymbol{v} & = & -(\boldsymbol{v}\cdot\nabla\boldsymbol{v}+\nabla p) & + & \nu\nabla^2\boldsymbol{v} & + & \boldsymbol{f}.
    \end{array}
    \right\}
    \tag{3.2}
    $$

    ![](fig3.4.png)

    To obtain the *probability density function* (p.d.f.), we make the change of variable
    $$
    v_t=\sin\left(\pi x_t-\frac{\pi}{2}\right),\quad 0\le x_t\le 1 \tag{3.6}
    $$
    then the map Eq. (3.1) gives
    $$
    x_{t+1}=\left\{\begin{array}{ll}
        2x_t & {\rm for}\ 0\le x_t\le \frac{1}{2} \\
        2-2x_t & {\rm for}\ \frac{1}{2}\le x_t\le 1 \\
    \end{array}\right.\tag{3.8}
    $$
    (the tent map)

    ![](fig3.7.png)

    Obviously, ${\rm len}([a,b])={\rm len}(I_1)+{\rm len}(I_2)$,
    denote $B$ as the map $x_t\mapsto x_{t+1}$,
    i.e., ${\rm len}(x_0\in[a,b])={\rm len}(x_0\in B^{-1}[a,b])$.

    Then we can define the probability for this dynamical system as
    $$
    {\rm Prob}\{x_0\in[a,b]\}=b-a,\quad \forall\ 0\le a\le b\le 1 \tag{3.16}
    $$
    i.e., $P(x){\rm d}x={\rm d}x$, using $P(x){\rm d}x=P(v){\rm d}v$, we have
    $$
    P(v)=\frac{P(x){\rm d}x}{\mathrm{d}v}=\left(\frac{\mathrm{d}v}{\mathrm{d}x}\right)^{-1}=\left[\pi\cos\left(\pi x-\frac{\pi}{2}\right)\right]^{-1}=\frac{1}{\pi\sqrt{1-v^2}} \tag{3.21}
    $$
    and this is the profile for the histogram in Fig. 3.4, except for a normalization factor (the integral of a p.d.f. is $1$).

- Definition. A dynamical system is a quadruplet $(\Omega,\mathcal{A},P,G_t)$.
    $\Omega$ is the probability space, $\mathcal{A}\subseteq\Omega$,
    $P$ is the probability measure $P:\mathcal{A}\mapsto[0,1]$, and satisfies
    $$
    P(A)\ge 0\ \ \ \forall\ A\in\mathcal{A},\quad P(\bigcup_i A_i)=\sum_i P(A_i),\quad P(\Omega)=1 \tag{3.22}
    $$
    $G_t$ is the time-shifts, satisfies the semi-group property
    $$
    G_0=I,\quad G_t G_{t'}=G_{t+t'}\tag{3.23}
    $$
    and conserves the probability:
    $$
    P(G_t^{-1}A)=P(A),\quad\forall\ t\ge 0,\ \ \forall\ A\in\mathcal{A}.\tag{3.24}
    $$

- Birkhoff's ergodic theorem:
    The basic hypothesis is that the only sets in $\mathcal{A}$ which are globally invariant under the time shifts $G_t$ are those of measure zero and one (e.g., the empty set or the entire set $\Omega$).
    It then follows that for any integrable function $f$ define on $\Omega$ and for almost all $\varpi'\in\Omega$
    $$
    \lim_{T\rightarrow\infty}\frac{1}{T}\int_0^T f(G_t\varpi'){\rm d}t=\int_\Omega f(\varpi){\rm d}P\equiv\langle f\rangle.\tag{3.25}
    $$
