---
title: "Finite element methods for fluid–solid interaction"
excerpt: "The Navier–Stokes equations in ALE form on a moving mesh, linear elasticity with Newmark time stepping, partitioned Dirichlet–Neumann coupling with relaxation, its stability and convergence on a simplified model, and fully coupled solution strategies."
date: 2022-07-11
info: "Numerical Solution of PDEs course exam (Prof. Andrea Cangiani) · SISSA · 11 July 2022"
authors: "**Harshith Gowrachari**, Sajad Salavatidezfouli"
header:
  teaser: portfolio/fsi-numerical-methods.jpg
pdf: /files/NumericalMethodsFSI_presentation.pdf
share: false
---

![Title slide of Numerical Methods for Fluid–Solid Interaction](/images/portfolio/fsi-numerical-methods-title.jpg)

Exam presentation for the course *Numerical Solution of Partial Differential Equations* (Prof. Andrea Cangiani), SISSA, 11 July 2022, with Sajad Salavatidezfouli.

The fluid is modelled by the incompressible Navier–Stokes equations, discretized in time with BDF2 (fully implicit with Newton or Picard iterations, or semi-implicit with an extrapolated convective velocity) and in space with finite elements. Inf-sup stable Taylor–Hood elements, or a Brezzi–Pitkäranta stabilization for equal-order pairs, avoid spurious pressure modes. On a moving domain, the mesh follows a harmonic extension of the interface displacement and the equations are written in Arbitrary Lagrangian Eulerian (ALE) form.

The solid follows linear elasticity in a Lagrangian frame, integrated with the Newmark average-acceleration scheme. Céa's lemma shows why low-order elements lock as the material becomes nearly incompressible.

For the coupled problem, a simplified piston and pipe model shows the added-mass effect. The explicit Dirichlet–Neumann scheme is unconditionally unstable when the structure is light compared with the fluid, and the implicit scheme converges only with a relaxation parameter that becomes very small as the solid density approaches the fluid density. Robin–Robin coupling, Aitken relaxation and artificial compressibility improve convergence, and monolithic and double-loop strategies handle the fully coupled problem with large displacements.

<span class="pub-links">[PDF](/files/NumericalMethodsFSI_presentation.pdf)</span>
