---
title: "Fourth-order finite differences and numerical linear algebra in Python"
excerpt: "Python implementations, from scratch, of a 4th-order finite-difference scheme for the Poisson equation with verified 4th-order convergence, LU and Cholesky factorizations, conjugate gradient, power and inverse power iterations, and forward and backward Euler (with Newton's method) for time-dependent problems."
date: 2023-03-21
info: "Applied Mathematics: an Introduction to Scientific Computing · SISSA · 2021–2022"
authors: "**Harshith Gowrachari**"
header:
  teaser: portfolio/numerical-analysis.jpg
notebook: https://nbviewer.org/github/harshith-gowrachari/numerical-analysis-2021-2022/blob/ee45fc08d501aa683b935a7ba07af771363579c3/FinalProject_Harshith_Gowrachari.ipynb
github: https://github.com/harshith-gowrachari/numerical-analysis-2021-2022/blob/main/FinalProject_Harshith_Gowrachari.ipynb
share: false
---

![Poisson solution compared with sin(x), and the heat equation solution compared with the exact solution](/images/portfolio/numerical-analysis-results.jpg)

Final project for the course *Applied Mathematics: an Introduction to Scientific Computing* (Luca Heltai, Gianluigi Rozza, Stefano Piani, Giovanni Stabile), SISSA, 2021–2022.

The project solves the Poisson equation $$-u_{xx} = f$$ on $$(0, \pi)$$ with a 5-point, 4th-order finite-difference stencil. On $$(0, 1)$$ with $$f(x) = x(1-x)$$, the scheme shows 4th-order convergence: the error drops by a factor of 16 each time the grid spacing is halved, down to about $$2 \times 10^{-13}$$.

All the linear algebra is written from scratch: LU and Cholesky factorizations with forward and backward substitution, the condition number and the inverse of the matrix from the LU factors, a conjugate gradient solver with an optional preconditioner, and power and inverse power iterations for the largest and smallest eigenvalues. The time-dependent problem $$u_t - u_{xx} = \cos(t) \sin(x)$$ is integrated with forward Euler under its stability limit and matches the exact solution, and a backward Euler scheme with Newton's method solves the nonlinear Cauchy problem $$y' = -t y^2$$.

<span class="pub-links">[Notebook](https://nbviewer.org/github/harshith-gowrachari/numerical-analysis-2021-2022/blob/ee45fc08d501aa683b935a7ba07af771363579c3/FinalProject_Harshith_Gowrachari.ipynb) [GitHub](https://github.com/harshith-gowrachari/numerical-analysis-2021-2022/blob/main/FinalProject_Harshith_Gowrachari.ipynb)</span>
