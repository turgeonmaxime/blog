---
layout: post
title: "A relative fundamental lemma for U(4): my Master's thesis"
tags: [mathematics, number theory]
slug: my-msc-thesis
date: 2026-12-01
comments: true
---

Before I moved to statistics, I did a Master's in arithmetic geometry at McGill, supervised by Jayce Getz. My thesis, *A relative fundamental lemma for $U(4)$* (2013), proves one small, technical piece of a much larger plan. Given the recent advances of AI in mathematics (most recently, an [AI-assisted proof of the Riemann Hypothesis](https://www.scientificamerican.com/article/anthropic-mathematician-claims-to-prove-riemann-hypothesis-most-famous-problem-in-all-of-math/)), I wanted to revisit my thesis. In this post, I want to explain what I actually proved. I'll also quickly discuss where the field has gone since.

The plan begins with the [Tate conjecture](https://www.math.columbia.edu/~chaoli/docs/TateConjecture.html), a major open problem in arithmetic geometry. A smooth projective variety has cohomology, an algebraic invariant that records its shape, and some of its cohomology classes come from subvarieties, called *algebraic cycles*. The Tate conjecture predicts that every class with a certain arithmetic symmetry, namely being fixed by the action of the Galois group, comes from an algebraic cycle. It's the arithmetic cousin of the [Hodge conjecture](https://www.claymath.org/millennium/hodge-conjecture/), and only a few cases are known.

One of those cases is due to Harder, Langlands and Rapoport (1986), who proved it for most of the cohomology of [Hilbert modular surfaces](https://en.wikipedia.org/wiki/Hilbert_modular_variety). These are examples of Shimura varieties: spaces built from a group, with lots of symmetries. My thesis aimed to take one small step towards similar results for some unitary [Shimura varieties](https://en.wikipedia.org/wiki/Shimura_variety).

## Distinction and relative trace formulas

To link cycles and automorphic forms, we use *periods*. Take a group, a subgroup, and an automorphic representation of the group, which is the kind of object that shows up in the cohomology of a Shimura variety. The representation is called *distinguished* by the subgroup if integrating its functions over the subgroup can give something nonzero. When the subgroup cuts out a smaller Shimura variety inside the bigger one, distinguished representations are exactly the ones whose cohomology can pair nontrivially with that cycle. So to show that the Galois-fixed classes come from such cycles, we need to understand which representations are distinguished.

For general linear groups this is well understood. Work of Jacquet, Friedberg and others gives clean criteria: whether a representation is distinguished by $GL(n) \times GL(n)$ inside $GL(2n)$ is detected by a pole of an L-function and the nonvanishing of another. The problem is that general linear groups do not give Shimura varieties. Unitary groups do, but for them distinction is much harder to get at.

To transfer information between the two settings, one ca use the relative trace formula. It computes one quantity in two ways: as a sum over representations, weighted by their periods (the spectral side), and as a sum over geometric data, namely orbital integrals (the geometric side). If you can match the geometric sides for a unitary group and a general linear group, the spectral sides match too. As a consequence, distinction on the unitary side can be deduced from the well-understood general linear side. Getz and Wambach set up this comparison between $U(2n)$, with its subgroup $U(n) \times U(n)$, and $GL(2n)$ over a quadratic extension.

## The fundamental lemma

Matching geometric sides breaks down into local problems, one prime at a time. At almost every prime, the test functions are simply indicator functions of maximal compact subgroups, i.e. the unit element of the Hecke algebra. The statement that these unit elements have matching orbital integrals is called the *fundamental lemma*.

In the classical setting of the Langlands program, the fundamental lemma was open for about thirty years, and Ngô Bao Châu's proof earned him a Fields Medal in 2010. Relative versions, built for periods instead of traces, are separate problems and have to be proved case by case.

My thesis works out the smallest interesting case of the Getz–Wambach comparison: $n = 2$. On one side, we have $GL(4)$ over an unramified quadratic extension $M$ of a $p$-adic field $F$, with two involutions: one cuts out $GL(2) \times GL(2)$, and the other cuts out a unitary group. On the other side, we have the unitary group $U(4)$, with the subgroup $U(2) \times U(2)$. The orbital integrals are integrals over double cosets, and the fundamental lemma says that the two sides agree for matching elements. The statement compares stable orbital integrals, which sum over all the conjugacy classes that become identified over an algebraic closure.

## What I proved

The thesis has two main results. The first is the matching itself. I defined a norm map that pairs “relative classes” on the unitary side with “twisted relative classes” on the $GL(4)$ side, used Galois cohomology to count the classes in each stable class, and proved that matching elements exist (for regular semisimple elements).

The second is the fundamental lemma in the depth zero case, where the elements stay regular after reduction modulo $p$. A key observation is that orbital integrals of unit elements are lattice counts. Each one counts the points of a Bruhat–Tits building, a combinatorial space whose vertices are lattices, that are fixed by a given element. I had first learned about buildings as an undergraduate with Monica Nevins at the University of Ottawa, and that background was instrumental in making the problem accessible to a Master's student. At depth zero, the fixed points form a single orbit of a torus. Both orbital integrals then equal 1, so they match.

## Looking back

Being stuck at depth zero was the most frustrating part. Beyond it, the fixed-point sets get complicated quickly, and the computations by hand became unmanageable. There are two ideas that could have helped, but I didn't manage to use them. The first is to work on the Lie algebra instead of the group (this idea was actually suggested by a PhD student in my group just before I was ready to submit), where orbital integrals become much more tractable counting problems. The second is relative endoscopy: near certain special elements, the naive matching statement needs correction terms.

Since then, Spencer Leslie, who was a postdoc in Getz's group at Duke from 2018 to 2022, proved the endoscopic fundamental lemma for the Lie algebra of $U(2n)/U(n) \times U(n)$ (Annals of Mathematics, 2025). He also developed a descent theory that brings the group case back to the Lie algebra. With Xiao and Zhang, he has also built a relative trace formula for these periods.

Recently I revisited my thesis with exact computer experiments on the lattice counts at $p = 3$. They agree with my old result at depth zero, which was a relief! Beyond it, they suggest that my statement holds as written in many cases, but needs a character twist and a sign near the element −1, which is where relative endoscopy would have helped.

It was good to see that my small piece of a larger problem was pointing in the right direction!
