---
title: "The Riemann Hypothesis, proved in Lean"
description: "Digest of November 2026 on AI and mathematics. A formal proof of the Riemann Hypothesis, independently verified, opened a new phase, in which the challenge becomes understanding what has been proved."
news: "Digest of November 2026, the Riemann Hypothesis proved in Lean."
kind: digest
key: resumo-2026-11
---
{%- capture invite -%}{% include invite-href.html %}{%- endcapture -%}

In September and October, the question was how to verify results produced by models at scale. In November, that question was put to the test in the most symbolic case possible. On 20 November, Levent Alpöge, a mathematician at Anthropic, released a proof of the **Riemann Hypothesis**, obtained working with Claude and written entirely in Lean. In less than a week, the proof was checked by several independent verifiers, and the team behind Lean and Mathlib publicly certified that both the statement and the proof are correct.

On the same day, proofs of finite-time blow-up for the Euler and Navier–Stokes equations without external forcing appeared. A few days later, Anthropic and OpenAI announced, almost simultaneously, proofs that **VP ≠ VNP**, the algebraic version of P versus NP. The story of the month is therefore not just a list of famous problems. It is a change of phase. **The central question is no longer whether a statement has been proved, but how to turn machine-certified proofs into human mathematical understanding.**

## Overview of the month

| Date | Event | Status on 6 December 2026 |
|---|---|---|
| 9 and 10 November | A committee chaired by David Gross assesses OpenAI’s Yang–Mills construction | Favourable assessment of existence, with no treatment of the mass gap |
| 12 November | Kevin Buzzard publishes four criteria for taking a “checked in Lean” proof seriously | Later adopted in the certification of the Riemann proof |
| 13 November | Hirst, Platt, Sá Earp and Stein construct counterexamples to Eells’ conjecture | Preprint with a computer-assisted proof, public code and certificates |
| 13 November | Launch of MathHelm, a forum to discuss OpenAI’s manuscripts | Open discussion space |
| 20 November | Alpöge releases a Lean proof of the Riemann Hypothesis and of the generalised hypothesis for Dirichlet L-functions | Formally verified by several checkers, still with no human-readable exposition |
| 20 November | Proofs of unforced blow-up for Euler and Navier–Stokes | Texts and formalisations public, no conclusive independent review |
| 21 November | Lean FRO and Mathlib Initiative certify the statement and proof of RH | Statement limited to formal correctness |
| 23 November | Anthropic and OpenAI announce proofs of VP ≠ VNP | Lean formalisations, no independent human verification |
| 24 November | The G.R.H. Polymath begins | Open project to extract an understandable proof |
| 25 November | Google publishes six papers produced by the Cogentic agent | Unverified claims, with formalisation promised |
| 4 December | The Clay Mathematics Institute comments on the Riemann announcement | No verdict, following the process |

## The Riemann Hypothesis

### 1. The announcement

On 20 November, Alpöge published a [short note](https://alpo.ge/remark.pdf) and an archive with the formal proof. In the note he says he believes he has discovered, working with Claude, a proof of the Riemann Hypothesis, and that the method extends to the Generalised Riemann Hypothesis. The timeline accompanying the note runs from 6 October to 16 November, and Alpöge credits the model with decisive steps near the finish line.

The choice of release is also new. Alpöge decided to present **only the Lean proof**, rather than an informal text that, in his view, would be unreadable in its current state. The library has about **175 thousand files and 17.4 million lines**, built on Mathlib. He acknowledges that the argument is extremely long, that it may contain strange and suboptimal choices, and that he expects shorter arguments to follow. The figure of “250,000 pages” that circulated in the press refers to exploratory texts he produced with Claude, not to the size of the released proof.

### 2. What was verified

Eight days before the announcement, Kevin Buzzard had published on the Xena blog a [guide to interpreting the phrase “the proof is checked in Lean”](https://xenaproject.wordpress.com/2026/11/12/and-the-proof-is-checked-in-lean/), organised as four questions.

1. Does the Lean statement match the informal statement?
2. Does the code compile?
3. Does the code prove exactly the stated theorem?
4. Does the code exploit a bug in the checker itself?

The Riemann proof was put through all four. The [verification log kept by Andrew Sutherland](https://math.mit.edu/~drew/grh/), at MIT, lists the results. The main theorem uses the `RiemannHypothesis` definition that already existed in Mathlib, built from the library’s own zeta function. The five headline theorems depend only on Lean’s three standard axioms. The library was rebuilt on an independent machine, with a byte-identical result, and the export was accepted by Lean’s kernel (in about 48 hours), by its stricter mode (in about 72 hours) and by independently written checkers such as nanoda, lean4lean, con-leche and con-ron. The comparator tool confirmed that the proved theorem is exactly Mathlib’s statement.

Besides the Riemann Hypothesis, the formal proof covers the **Generalised Riemann Hypothesis for all Dirichlet L-functions**, of every modulus and character. It does not cover Dedekind zeta functions, Hecke L-functions or general automorphic L-functions.

On 21 November, the Lean FRO and the Mathlib Initiative published a [joint statement](https://leanprover-community.github.io/blog/posts/riemann-hypothesis/) saying they have full confidence in the correctness of the proof and certifying that both the statement and the proof are correct. The statement deliberately limits itself to formal correctness, and ends by looking forward to the mathematical community helping to explain the new ideas.

### 3. What we still do not know

Nobody has read the proof. Terence Tao [wrote on the day of the announcement](https://terrytao.wordpress.com/2026/11/20/unforced-euler-singularity-unforced-navier-stokes-singularity-and-the-generalized-riemann-hypothesis/) that digesting it will take time, that a very initial analysis suggests it uses the full power of modern developments in the Langlands programme and arithmetic geometry, and that at least there is a human author to talk to. On 24 November, Anurag Sahay, Will Sawin and Lior Silberman launched, on Tao’s blog, the [G.R.H. Polymath](https://terrytao.wordpress.com/2026/11/24/g-r-h-polymath/), an open project with four goals. They are to bring together the efforts scattered around the world, obtain a readable and understandable proof of RH and GRH, clarify the related literature and explore the mathematical advances embedded in the formal proof. The discussions take place in a [public forum](https://rh-polymath.zulipchat.com).

Simplification has already begun. On 25 November a [much shorter version of the Lean proof](https://math.mit.edu/~drew/shortgrh/) appeared, also verified. It is a sign that the first proof is probably far from the most economical, as Alpöge himself anticipated.

Institutional reactions reflect this unusual situation. The Association for Human Mathematics published, on the 20th itself, a [statement](https://www.ahmath.org/statements) saying that no human can yet claim to understand the document, calling for democratic oversight of AI companies and arguing that the value of the Riemann Hypothesis has always lain in its role as a guide for research. On 4 December, the [Clay Mathematics Institute](https://www.claymath.org/news/millennium-prize-problems-update/) called the announcement a moment of enormous historic significance, said it will closely follow the effort to establish a rigorous human understanding, and recalled that its rules rest on correctness and on the broad acceptance that flows from understanding. There was no verdict on the prize.

**Classification.** A complete formal proof, with the statement checked against Mathlib’s definition and verified by several independent checkers. There is still no human-readable exposition and no peer review, and the mathematical understanding of the proof is in progress.
{: .post-note}

## Euler and Navier–Stokes without forcing

OpenAI’s Navier–Stokes announcement in September relied on a smooth external force, allowed by the statement of the Millennium problem but regarded by many experts as a less natural version of the problem. On 20 November, Tao noted two results that remove the force.

- Alpöge, Tristan Buckmaster and Matei Coiculescu wrote, with heavy use of AI, a [human-readable proof of finite-time blow-up for the three-dimensional incompressible Euler equations](https://cims.nyu.edu/~tristanb/cc.pdf) without external forcing, also formalised in Lean. Coiculescu [presented the work](https://terrytao.wordpress.com/2026/11/23/finite-time-singularity-formation-for-the-three-dimensional-euler-equations/) on Tao’s blog on 23 November.
- Alpöge and Buckmaster released a [proof of finite-time blow-up for the three-dimensional incompressible Navier–Stokes equations without external forcing](https://github.com/tristanbuckmaster/navier-stokes), with a 79-page text and a Lean formalisation of about 600 thousand lines.

Tao described the Navier–Stokes text as technically human-readable, with an expected strategy, which numerically builds an approximate discretely self-similar solution and then uses rigorous perturbation theory to obtain an exact solution. He stressed that more work is needed to reach a professionally written proof. The repository itself lists open items. The numerical certificate cited in the paper has not been released yet, the interval-arithmetic check of that certificate is not formalised, and a patch of 20 November had not been rebuilt when the repository was assembled.

**Classification.** Results with public texts and formalisations, addressing the unforced version. The numerical part of Navier–Stokes still depends on material yet to be released, and there is no conclusive independent review.
{: .post-note}

## VP ≠ VNP, twice on the same day

On 23 November, Anthropic published a paper, credited to Claude, that claims to prove [VP ≠ VNP over every field](https://github.com/anthropics/formal-math/tree/main/vp-vnp). This is Valiant’s conjecture from 1979, the algebraic version of P versus NP, which asks whether the permanent can be computed by polynomial-size arithmetic circuits. The paper obtains superpolynomial lower bounds for the permanent and, in characteristic 2, for the Hamiltonian cycle polynomial. The Lean formalisation, with about 73 thousand lines on top of Mathlib, uses only the standard axioms and was accepted by Lean’s kernel and by an independent checker. On the same day, OpenAI published [its own text](https://github.com/openai/math/blob/main/preprints/VP-and-VNP-are-different-November-23-2026/paper.pdf) reaching the same conclusion by another route, also with Lean.

Two caveats matter. Anthropic’s own page notes that no machine checks that the statement file says exactly what is claimed, and states that no human mathematician has checked the proof. Moreover, the result **does not settle P versus NP**. Arithmetic circuits compute polynomials as formal objects, and no known implication leads from VP ≠ VNP to separations between Boolean classes such as P ≠ NP.

**Classification.** Two independent claims with Lean formalisations, with no human audit of the formal statement or of the proof.
{: .post-note}

## Six papers from Cogentic

On 25 November, Google Research published in its [GitHub repository](https://github.com/google-research/google-research/tree/master/cogentic_research_papers) six papers produced by the Cogentic research agent, built on Gemini, with no human input beyond the initial prompt according to the authors. The most discussed one claims an integer factorisation algorithm running in time L<sub>N</sub>[1/3], randomised and without unproven hypotheses, whereas the best known rigorous bound was L<sub>N</sub>[1/2]. The constant involved makes the result irrelevant to the security of RSA in practice. The others deal with deterministic factorisation, discrete logarithms in small characteristic, approximate Nash equilibria, the log-rank conjecture and the edge reconstruction conjecture for dense graphs. Lean formalisations have been announced but not yet released, and there is no external verification.

## Other updates

**Yang–Mills.** The expert group chaired by David Gross, which follows the construction of Yang–Mills theories announced by OpenAI in October, released in November an assessment [favourable to the existence result](https://www.scientificamerican.com/article/openais-shepherds-affirm-blockbuster-physics-result/), according to press coverage. The mass gap, the best-known part of the Millennium problem, is not addressed by the construction, and the reviewers themselves said they do not yet fully understand the proof.

**OpenAI’s manuscripts.** On 13 November, [MathHelm](https://terrytao.wordpress.com/2026/11/13/introducing-mathhelm-a-place-to-discuss-ai-generated-papers/) was launched, a forum to discuss the 722 manuscripts released by OpenAI in October. It is one more piece of the community infrastructure for reading and verification that began to emerge the month before.

## The community in November

The debate intensified. At an MIT panel on the future of mathematics, [reported on 20 November](https://news.mit.edu/2026/following-mathocalypse-mathematicians-consider-future-1120), Bryna Kra summed up the mood by saying that mathematics has changed more in two months than in a hundred years, and the article calls October’s mass release the “mathocalypse”. The collective blog [Proofs and Prompts](https://proofsandprompts.com/) passed 200 posts in November, with contributions ranging from a defence of written exposition to criticism of formalisation itself and of collaboration with the companies. On Tao’s blog, Frank Calegari opened the month with a [piece on why many mathematicians are unhappy about the progress of AI](https://terrytao.wordpress.com/2026/11/01/mathematics-has-changed-lets-act-like-it/).

Two initiatives announced in early December point to where the debate is heading. [First Proof](https://1stproof.org/fourth-batch.html) opened its fourth round exclusively to open-source systems, with applications until 9 December, testing in January 2027 and a prize for the best open-weight system. SAIR, whose board Tao chairs, announced a new competition, the [Understanding challenge](https://terrytao.wordpress.com/2026/12/04/new-sair-competition-the-understanding-challenge/), with registration opening on 10 December.

## In Latin America and at GeometrIA

On 13 November, GeometrIA researchers, together with Daniel Platt (Imperial College London), published [counterexamples to Eells’ conjecture]({{ '/en/blog/counterexamples-to-eells-conjecture/' | relative_url }}) on harmonic maps from S³ to S². The path is an example of the use of AI we advocate. Neural networks suggested the right symmetry, Claude helped write the code and draft stages of the proof, Codex was used in the review, and a fixed-point argument with interval arithmetic closed the proof, with public code and certificates ([arXiv:2611.17697](https://arxiv.org/abs/2611.17697)). On 24 November, Guo, Magliaro, Mari and Savas-Halilaj published a [variational construction of a counterexample to the same conjecture](https://arxiv.org/abs/2611.32603), which they describe as building on an AI-generated counterexample.

The survey “AI and the practice of mathematics”, run by the lab with Daniel Fadel and Cristiano Torezzan, closed on 15 November. We thank everyone who answered. The aggregated results will be published in Portuguese and English.

## What changed in November

### 1. Formal verification got a standard

Buzzard’s four criteria stopped being a recommendation and became the procedure followed by the Lean community. In the Riemann case, the problem of matching the formal statement with the mathematical one, which dominated the Navier–Stokes debate in October, was solved in the cleanest possible way, because the statement was already in Mathlib before the proof existed. This does not automatically hold for other results, as Anthropic’s own caveat about VP ≠ VNP shows.

### 2. Understanding became the bottleneck

When a 17-million-line proof is accepted by machines within a few days, the question that remains is why the theorem is true. The G.R.H. Polymath, the short version of the proof and the efforts to read the Navier–Stokes and Yang–Mills work show that understanding has become a collective, open and long-term task.

### 3. The results come from few places

Riemann, Euler, Navier–Stokes and VP ≠ VNP came from people and models tied to a few companies. At the same time, the fourth round of First Proof and the open forums point to a response in favour of tools and spaces accessible to the whole community.

## For MathIA AmLat

A few concrete actions seem timely now.

1. **Join the G.R.H. Polymath.** The forum is public. Groups in the region with a tradition in analytic number theory, automorphic forms and arithmetic geometry can help extract and explain parts of the proof.
2. **Form reading groups in Portuguese and Spanish** on the ingredients of the proof and on the new Euler and Navier–Stokes results.
3. **Invest in Lean.** Knowing how to read and audit a formalisation, not just trust it, has become a basic mathematical skill.
4. **Build teams for open competitions**, such as the fourth round of First Proof, which now requires open-source systems.

## Conclusion

November 2026 will probably be remembered as the month the Riemann Hypothesis was proved, but also as the month it became clear that a proof can be certified without being understood. Machine verification answered, with an unprecedented degree of confidence, the question of whether the statement is true. The question of what it means remains open, and that is where the mathematical community, including Latin America’s, can and should turn its attention.

MathIA AmLat is our channel on Zulip, where Latin American mathematicians discuss and follow news on AI and mathematics. To join, [ask for an invitation]({{ invite | strip }}).
{: .post-note}

## Main sources

- Levent Alpöge, [note on the proof of the Riemann Hypothesis](https://alpo.ge/remark.pdf)
- Andrew Sutherland, [verification log of the proof](https://math.mit.edu/~drew/grh/) and [of the short version](https://math.mit.edu/~drew/shortgrh/)
- Lean FRO and Mathlib Initiative, [joint statement on the Riemann Hypothesis](https://leanprover-community.github.io/blog/posts/riemann-hypothesis/)
- Kevin Buzzard, [And the proof is checked in Lean](https://xenaproject.wordpress.com/2026/11/12/and-the-proof-is-checked-in-lean/)
- Terence Tao, [Unforced Euler singularity, unforced Navier–Stokes singularity, and the Generalized Riemann Hypothesis](https://terrytao.wordpress.com/2026/11/20/unforced-euler-singularity-unforced-navier-stokes-singularity-and-the-generalized-riemann-hypothesis/)
- Sahay, Sawin and Silberman, [G.R.H. Polymath](https://terrytao.wordpress.com/2026/11/24/g-r-h-polymath/)
- Association for Human Mathematics, [statements](https://www.ahmath.org/statements)
- Clay Mathematics Institute, [Millennium Prize Problems update](https://www.claymath.org/news/millennium-prize-problems-update/)
- Alpöge, Buckmaster and Coiculescu, [blow-up for Euler](https://cims.nyu.edu/~tristanb/cc.pdf), and Alpöge and Buckmaster, [blow-up for Navier–Stokes](https://github.com/tristanbuckmaster/navier-stokes)
- Anthropic, [VP ≠ VNP over every field](https://github.com/anthropics/formal-math/tree/main/vp-vnp), and OpenAI, [VP and VNP are different](https://github.com/openai/math/blob/main/preprints/VP-and-VNP-are-different-November-23-2026/paper.pdf)
- Google Research, [Cogentic papers](https://github.com/google-research/google-research/tree/master/cogentic_research_papers)
- MIT News, [Following the “mathocalypse,” mathematicians consider the future](https://news.mit.edu/2026/following-mathocalypse-mathematicians-consider-future-1120)
- [MathHelm](https://terrytao.wordpress.com/2026/11/13/introducing-mathhelm-a-place-to-discuss-ai-generated-papers/), [Proofs and Prompts](https://proofsandprompts.com/) and [First Proof, fourth batch](https://1stproof.org/fourth-batch.html)
- Hirst, Platt, Sá Earp and Stein, [Counterexamples to Eells’ conjecture](https://arxiv.org/abs/2611.17697), and Guo, Magliaro, Mari and Savas-Halilaj, [Equivariant harmonic maps from S³ to S²](https://arxiv.org/abs/2611.32603)
