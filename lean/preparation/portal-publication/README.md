# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Reflection-Symmetric Periodic Potentials Floquet Isospectral to Zero

## Original statement

    For every integer $q>3$, there exists a nonzero complex-valued $q\mathbb{Z}$-periodic potential $V$ satisfying $V(j)=V(q+1-j)$ for every $1\le j\le q$, such that $\Delta+V$ and $\Delta$ are Floquet isospectral.

## Source or original work

    Matthew Faust, Leo Friedman, Gavin O’Malley, Rolando Ramos, and Aaryan Sharma. Algebraic Properties of the Ideal of Spectral Invariants for the Discrete Laplacian. 2026. Section Four, Conjecture Two, page nine.

## Definitions and assumptions

    On the integer lattice, the discrete Laplacian acts by $(\Delta f)(j)=f(j-1)+f(j+1)$. A potential acts by multiplication. The periodicity condition is $V(j+q)=V(j)$ for all $j\in\mathbb{Z}$, so its values at sites $1,\ldots,q$ determine it.
    
    Floquet isospectrality means equality of the Floquet spectra, with multiplicities, at every Bloch phase on the unit circle. In one dimension this is equivalent to $\det(L_V(1)-\lambda I)=\det(L_0(1)-\lambda I)$ as polynomials in $\lambda$. The matrix $L_V(1)$ has diagonal entries $V(1),\ldots,V(q)$, entries one between cyclic neighbors, including the two corner entries, and all other entries zero. Here $L_0(1)$ is the matrix for the zero potential.

## Source attribution

Authors: Matthew Faust, Leo Friedman, Gavin O’Malley, Rolando Ramos, Aaryan Sharma

Location: Section Four, Conjecture Two, page nine, in the first arXiv version

Matthew Faust, Leo Friedman, Gavin O’Malley, Rolando Ramos, and Aaryan Sharma posed Conjecture Two. In their attempted even-period construction on page nine, they cite a potential of Faust, Liu, Matos, Robinson, Plute, Tao, Tran, and Zhuang and apply a cyclic shift. The displayed shifted potential has different values at the two middle sites paired by the required reflection.

Previous manuscript commit: `67f0426b2510bc6f68e24425e0f842849b8f157f`

## 中文题名

与零势弗洛凯等谱的反射对称周期势

## 中文题面

对每个整数 $q>3$，都存在非零的复值 $q\mathbb{Z}$ 周期势 $V$，使得对每个 $1\le j\le q$ 都有 $V(j)=V(q+1-j)$，并且 $\Delta+V$ 与 $\Delta$ 弗洛凯等谱。

## Mathematical value

The conjecture asks whether at every period greater than three there is a nonzero reflection-symmetric potential with the free Floquet spectra. At period four the reflection condition leaves two independent site values. Comparing the cubic and quadratic coefficients of the phase-one characteristic polynomial from Section Two forces both values to vanish.

## 中文价值说明

这一猜想询问，对每个大于三的周期，是否都存在弗洛凯谱与零势完全相同的非零反射对称势。周期为四时，反射条件只留下两个独立的格点取值。比较第二节相位为一的特征多项式的三次项和二次项系数可推出这两个取值均为零。
