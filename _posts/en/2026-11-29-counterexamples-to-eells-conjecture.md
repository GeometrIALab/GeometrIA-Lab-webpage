---
title: "Counterexamples to Eells’ conjecture"
description: "Edward Hirst, Henrique N. Sá Earp and Jakob Stein, from GeometrIA, and Daniel Platt, from Imperial College London, construct new harmonic maps from S³ to S² and disprove the conjectures of Eells and Ding, with a computer-assisted proof."
news: "A new paper from the lab disproves Eells’ conjecture on harmonic maps from S³ to S²."
kind: news
key: eells-contraexemplos
---
{%- assign img = "/assets/img/blog/eells/" -%}

GeometrIA researchers Edward Hirst, Henrique N. Sá Earp and Jakob Stein, together with Daniel Platt (Imperial College London), have published the paper [“Numerical verification for harmonic maps: Counterexamples to Eells’ conjecture”](https://arxiv.org/abs/2611.17697), arXiv:2611.17697. It constructs harmonic maps from the 3-sphere to the 2-sphere of a kind that, to the authors’ knowledge, had not appeared in the literature, neither with a proof nor in numerical experiments. In doing so, it disproves a conjecture of James Eells and a weaker one attributed to Ding.

<figure>
  <img src="{{ img | append: 'hopf-q2-fibre-torus.webp' | relative_url }}" alt="Animation of a closed curve in space, the fibre over a point of the sphere, moving along with the point. Then many fibres side by side sweep out a torus." width="800" height="450" loading="lazy">
  <figcaption>Fibres of the map u<sub>2</sub>, with Hopf invariant 2, projected into three-dimensional space. First, a single point of the sphere S² (on the right) and the closed curve in S³ that is mapped to it. Then, points along a circle of latitude, whose fibres sweep out a torus.</figcaption>
</figure>

## Harmonic maps and the Hopf fibration

A map between two spaces is harmonic when it is a critical point of the Dirichlet energy, which measures how much the map stretches and distorts its domain. Harmonic maps generalise geodesics and harmonic functions, and they have been a central topic in geometric analysis since the work of Eells and Sampson in the 1960s.

Between the spheres S³ and S², they are hard to find. Every nonconstant harmonic map from S³ to S² is unstable, that is, a saddle point of the energy rather than a minimum, so it cannot be found simply by minimising the energy.

The classical example is the Hopf fibration. It maps S³ to S² so that the preimage of each point of S², its fibre, is a circle, and any two fibres are linked once, like two links of a chain. Composing the Hopf fibration with an isometry of S³ and a conformal map from S² to S² gives further harmonic maps. Eells’ conjecture states that there are no others. It remained open and had drawn recent attention. In 2025, for instance, Georgakopoulos, Magliaro, Mari and Savas-Halilaj proved that it holds under additional conditions on the Hessian and the singular values of the map ([arXiv:2511.16522](https://arxiv.org/abs/2511.16522)).

## The Hopf invariant and Ding’s conjecture

Every map from S³ to S² has a Hopf invariant, an integer that does not change when the map is deformed continuously. Geometrically, it counts how many times the fibres over two distinct points link with each other. For the Hopf fibration it equals 1. For the harmonic maps predicted by Eells it is always a perfect square, namely the square of the degree of the conformal map.

This leads to Ding’s conjecture, which follows from Eells’ conjecture. It states that a homotopy class of maps from S³ to S² contains a harmonic map if and only if its Hopf invariant is a perfect square.

## The result

The main theorem of the paper establishes the existence of harmonic maps from S³ to S² with Hopf invariants 2, 3, 4, 5 and 6. None of them is of the kind predicted by Eells. Their energies, divided by 8π² and rounded, are as follows.

| Hopf invariant | Energy ÷ 8π² |
|---|---|
| 2 | 1.587 |
| 3 | 1.971 |
| 4 | 2.251 |
| 5 | 2.472 |
| 6 | 2.652 |

Since 2, 3, 5 and 6 are not perfect squares, the maps with these invariants already disprove Ding’s conjecture and therefore Eells’ conjecture. The case 4 is new as well. A map of the kind predicted by Eells has energy equal to 8π² times the square root of its Hopf invariant, which would give 2 for invariant 4, not 2.251.

The method also gives detailed information about the solutions. The energies are determined to many decimal places. For Hopf invariant 2, for example, the energy lies between 125.2744885848 and 125.2744885858. For the same map, the authors show that the Morse index is at least 9, meaning that there are at least nine independent directions in which the energy decreases.

## From neural networks to a proof

The work began with physics-informed neural networks, in line with the lab’s earlier work on [Willmore energy and neural flows](https://arxiv.org/abs/2604.04321). To keep the Hopf invariant fixed during training, the network modelled a deformation starting from a known map in each class and was trained to minimise the energy at the other end. Training produced many promising candidates in several classes, and studying these approximations revealed a common symmetry, an action of the group O(2) × Z<sub>2</sub> on S³ and S² that depends on the invariant q.

With this symmetry, the problem becomes more tractable. The authors rewrite the harmonic map equation as a polynomial equation and look for the solution as a combination of spherical harmonics on S³ with the chosen symmetry, of degree 40 for q = 2 up to degree 184 for q = 6. A damped Newton method, in double precision, produces approximations with residuals of order 10⁻⁸ to 10⁻¹¹.

A good approximation, however, is not yet a proof. The decisive step is a fixed-point argument, a consequence of the Banach fixed-point theorem, which guarantees a genuine harmonic map, with the same symmetry, within an explicit distance of each approximation. All constants in the proof are computed with interval arithmetic and exact quadrature, so that rounding errors are kept under control. The Hopf invariant of each solution is obtained by comparing it, through an explicit homotopy, with a reference map whose invariant is known.

The paper is transparent about its use of AI tools. After the neural network stage, Claude (Anthropic) helped build the candidate function, write the numerical code and draft key stages of the computer-assisted proof, and Codex (OpenAI) was used to assess and review what had been produced. Everything was reviewed again and written up by the authors, who retain full responsibility for the mathematical content and the computational results. The code and the proof certificates are available on [GitHub](https://github.com/edhirst/eells_counterexamples).

This path is a good summary of [how GeometrIA works]({{ site.data.routes.approach.en | relative_url }}). Neural networks explore the problem and suggest structure, classical numerical methods approximate the solution, and a rigorous proof closes the argument.

## What the animations show

Each point of S² has a closed curve in S³ as its preimage under u<sub>q</sub>, its fibre. The animations show these fibres stereographically projected into three-dimensional space, and the small sphere in the corner marks the points of S² whose fibres are drawn.

In the animations below, the points travel along a meridian of S², from one pole to the other. Their fibres form a band between the fibres over the two poles, and this band twists q times. Any two fibres link q times, which is how the Hopf invariant shows up in the picture.

<figure>
  <div class="post-gallery">
    <figure class="wide">
      <img src="{{ img | append: 'hopf-q2-meridian.webp' | relative_url }}" alt="Fibres over a meridian for the map with Hopf invariant 2." width="720" height="406" loading="lazy">
      <figcaption>q = 2</figcaption>
    </figure>
    <figure>
      <img src="{{ img | append: 'hopf-q3-meridian.webp' | relative_url }}" alt="Fibres over a meridian for the map with Hopf invariant 3." width="560" height="316" loading="lazy">
      <figcaption>q = 3</figcaption>
    </figure>
    <figure>
      <img src="{{ img | append: 'hopf-q4-meridian.webp' | relative_url }}" alt="Fibres over a meridian for the map with Hopf invariant 4." width="560" height="316" loading="lazy">
      <figcaption>q = 4</figcaption>
    </figure>
    <figure>
      <img src="{{ img | append: 'hopf-q5-meridian.webp' | relative_url }}" alt="Fibres over a meridian for the map with Hopf invariant 5." width="560" height="316" loading="lazy">
      <figcaption>q = 5</figcaption>
    </figure>
    <figure>
      <img src="{{ img | append: 'hopf-q6-meridian.webp' | relative_url }}" alt="Fibres over a meridian for the map with Hopf invariant 6." width="560" height="316" loading="lazy">
      <figcaption>q = 6</figcaption>
    </figure>
  </div>
  <figcaption>Fibres over the points of a meridian of S², for the maps u<sub>q</sub> with Hopf invariant q = 2, …, 6.</figcaption>
</figure>

The full paper is available at [arXiv:2611.17697](https://arxiv.org/abs/2611.17697).
