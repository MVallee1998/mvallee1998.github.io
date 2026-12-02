---
title: "Research Overview"
description: "Research of Mathieu Vallée: integrality in combinatorial optimization, algorithmic tropical geometry, and certified computation."
---


My research is about the polyhedral objects behind integrality in optimization and behind toric and tropical geometry: integer matrices, the cones they generate, and fans. It has two strands, **integrality in combinatorial optimization** and **algorithmic tropical geometry**, joined by one method: **certified computation**. When a theorem rests on a computation, the computation must be reproducible and checked independently, so all my code and data are public.

- **Combinatorics:** simplicial complexes, (delta-)matroids, graphs
- **Geometry:** polytopes, polyhedral fans, PL spheres, tropical varieties
- **Topology:** polyhedral products, moment-angle complexes, (topological) toric manifolds
- **Linear algebra:** $0/\pm1$-matrices, totally unimodular and totally equimodular matrices
- **Algebra:** Stanley–Reisner rings, Chow rings, algebraic groups, operads
- **Algorithms:** certified enumeration, GPU computing, Julia and OSCAR

#### Combinatorial optimization

<div class="research-item fig-right">
<div class="research-text">

**Box-integrality and integer decomposition.** A polyhedron is box-integral if it stays integral after intersecting it with any integer box. I study the integer decomposition properties of such polyhedra via triangulations, box-total dual integrality, and totally equimodular (TE) matrices, a generalization of totally unimodular matrices. We proved a structure theorem for $\{0,\pm1\}$ TE matrices and used it to build regular unimodular Hilbert triangulations of the cones they generate. With Suyoung Choi, I then classified the complement minimally non-totally unimodular matrices, which completes this programme.

[[paper](https://doi.org/10.1007/s10107-026-02347-z), [slides](TE.pdf), [poster](poster.pdf)] — *with Patrick Chervet, [Roland Grappe](https://www.lamsade.dauphine.fr/~rgrappe/index.html)*; [[arXiv](https://arxiv.org/abs/2608.08334)] — *with [Suyoung Choi](https://schoimath.github.io)*

**Dyadic triangulations of delta-matroid polytopes.** Every delta-matroid polytope, and more generally every integral generalized permutohedron of type B, has a regular triangulation whose simplices have normalized volumes that are powers of two.

[[arXiv](https://arxiv.org/abs/2609.18331)]

*Ongoing:* recognition and characterization of TE matrices, with [Roland Grappe](https://www.lamsade.dauphine.fr/~rgrappe/index.html).

</div>
<figure class="research-fig">
  <img src="fig_box.svg" width="256" alt="An integer triangle cut by a dashed square box; the vertex (1, 1/2) of the intersection is circled">
  <figcaption>The integer triangle $P$ meets the box $[-1,1]^2$ in a polygon with the non-integral vertex $(1,\tfrac12)$: $P$ is not box-integral.</figcaption>
</figure>
</div>

#### Tropical geometry

<div class="research-item fig-right">
<div class="research-text">

**Mukai's models for curves, tropically.** Tropicalization turns an algebraic variety into a polyhedral complex that retains much of its geometry. We computed the tropicalizations of the Grassmannian and of the flag variety of $G_2$, the smallest exceptional group, and classified their toric degenerations. Through Mukai's theory, this leads to tropical canonical curves of genus $10$. Public Julia code checks every computational statement of the paper.

[[arXiv](https://arxiv.org/abs/2611.24456), [code](https://github.com/dmg-lab/TropicalGeometryG2)] — *with [Michael Joswig](https://page.math.tu-berlin.de/~joswig/), [Kevin Kuehn](https://page.math.tu-berlin.de/~kuehn/), [Bernd Sturmfels](https://math.berkeley.edu/~bernd/)*

*Next:* the other Mukai Grassmannians (curves of genus $6$ to $9$), using Weyl group symmetries.

</div>
<figure class="research-fig">
  <img src="fig_berkovich.svg" width="325" alt="A Berkovich skeleton: a bold graph with red trivalent vertices, with thin trees branching off it">
  <figcaption>The Berkovich skeleton of a genus 10 curve, with its trivalent vertices in red.</figcaption>
</figure>
</div>

#### Toric topology and certified enumeration

<div class="research-item fig-right">
<div class="research-text">

**Toric manifolds of small Picard number.** Toric manifolds correspond to complete nonsingular fans, and their Picard number is the number of rays minus the dimension. We use the wedge operation on simplicial complexes to classify PL spheres and toric manifolds of small Picard number. A GPU enumeration found exactly $3153$ toric-colorable seeds of Picard number $4$, which led to the classification of toric manifolds of Picard number $4$. A dynamic program on binary matroids then extended the enumeration to Picard number $5$ (198,846 seeds), and replaced ten days of GPU computation by ten minutes on one CPU.

[[arXiv](https://arxiv.org/abs/2504.18134), [slides](toric.pdf), [code](https://github.com/MVallee1998/GPU_handle)] — *with [Suyoung Choi](https://schoimath.github.io), [Hyeontae Jang](https://sites.google.com/ajou.ac.kr/hyeontae1112)*; [[arXiv](https://arxiv.org/abs/2606.29309), [code](https://github.com/MVallee1998/Pic5_public)] — *with [Suyoung Choi](https://schoimath.github.io)*

*Ongoing:* enumeration of PL spheres and toric manifolds of small Picard number, with [Suyoung Choi](https://schoimath.github.io).

</div>
<figure class="research-fig">
  <img src="fig_fan.svg" width="280" alt="A complete fan in the plane with five rays, its cones shaded, on the integer lattice">
  <figcaption>A complete nonsingular fan in $\mathbb{R}^2$ with five rays, the fan of a toric surface of Picard number $3$.</figcaption>
</figure>
</div>

#### Operad theory

<div class="research-item fig-right wide-fig">
<div class="research-text">

**Set-theoretic operads.** Operads encode the operations acting on a category of algebras. I study operads on sets, in particular on simplicial complexes, and their action on polyhedral products, which give topological models for toric manifolds.

[[arXiv](https://arxiv.org/abs/2605.02440), [slides](operads.pdf)]

</div>
<figure class="research-fig">
  <img src="fig_operad.svg" width="428" alt="Partial composition of trees: a corolla T with three leaves, composed at its second leaf with a corolla S with two leaves">
  <figcaption>The partial composition $T \circ_2 S$ grafts the root of $S$ onto the second leaf of $T$.</figcaption>
</figure>
</div>

### Ph.D. thesis
  - **Title:** *Cones, fans, and wedges: combinatorial and geometrical perspectives*
  - **Date defended:** 9 September 2025
  - **Institution:** [LIPN](https://lipn.univ-paris13.fr/) (Laboratoire d’Informatique de Paris Nord), [Université Sorbonne Paris Nord](https://www.univ-spn.fr/), France
  - **Advisors:** [Roland Grappe](https://www.lamsade.dauphine.fr/~rgrappe/index.html) and [Bruno Vallette](https://www.math.univ-paris13.fr/~vallette/)
  - **Award:** [Prix solennel de thèse](https://www.sorbonne.fr/wp-content/uploads/Laureats-des-prix-Solennels-de-these-2026.pdf), Sciences “toutes spécialités”, Chancellerie des Universités de Paris, 2026
  - **Topics:** combinatorial optimization, polyhedral geometry, toric geometry
  - **Manuscript:** [PDF](manuscrit_thèse.pdf)
