# Mathematical Background: The Erdős Unit Distance Problem

## Prerequisites

This document covers the mathematical building blocks needed to understand the proof.

---

## 1. The Unit Distance Problem

**Definition.** Let `u(n) = max` over all sets `P ⊂ ℝ²` with `|P| = n` of the number of
unordered pairs `{x,y} ⊂ P` with `|x - y| = 1`.

**Question:** How fast does `u(n)` grow?

### Easy bounds

- **Lower bound (line):** `n` points on a line at unit spacing → `n-1` unit pairs. So `u(n) ≥ n-1`.
- **Lower bound (grid):** `√n × √n` integer grid → many pairs at distance `√(a²+b²)` for small
  integers `a,b`. Choosing the right distance gives `u(n) ≥ n^{1+Ω(1/log log n)}`.
- **Upper bound (K₂,₃-free):** The unit distance graph is `K₂,₃`-free (two unit circles
  intersect in ≤ 2 points). By the Kővári–Sós–Turán theorem, `u(n) = O(n^{3/2})`.
- **Upper bound (Szemerédi-Trotter):** The crossing number method gives `u(n) = O(n^{4/3})`.

---

## 2. Algebraic Number Theory Primer

### 2.1 Number Fields

A **number field** `K` is a finite extension of `ℚ`: `K = ℚ(α₁,...,αₖ)` where the `αᵢ`
are algebraic numbers (roots of polynomials with rational coefficients).

- **Degree:** `[K : ℚ]` = dimension of `K` as a `ℚ`-vector space.
- **Ring of integers:** `𝒪_K` = elements of `K` that are roots of monic integer polynomials.
  Generalizes `ℤ ⊂ ℚ`.
- **Units:** `𝒪_K^×` = invertible elements of `𝒪_K`. Generalizes `±1`.

### 2.2 Ideal Class Group

- **Ideals** of `𝒪_K` generalize divisibility. In `ℤ`, every ideal is `(d) = dℤ` for some `d`.
- In general `𝒪_K`, not every ideal is principal (of the form `(α)`).
- **Class group** `Cl(K)`: equivalence classes of ideals under the relation
  `I ~ J iff I = (α)J` for some `α ∈ K`.
- **Class number** `h(K) = |Cl(K)|`. If `h(K) = 1`, then `𝒪_K` has unique factorization
  (every ideal is principal).
- `ℤ[i]` (Gaussian integers) has class number 1 — that's why it has unique factorization.

### 2.3 Prime Splitting

A rational prime `p` can behave in `𝒪_K` in several ways:

- **Splits completely:** `(p) = P₁ P₂ ⋯ P_g` with `g = [K:ℚ]` distinct prime ideals.
  (The prime "breaks into as many pieces as possible.")
- **Ramifies:** `(p) = P₁² ⋯` — some prime ideal appears with multiplicity > 1.
- **Inert:** `(p)` remains prime in `𝒪_K`.

Splitting completely means `p` factors into the maximum number of distinct prime ideals,
giving us many prime ideals to work with in the pigeonhole argument.

---

## 3. CM Fields

A **CM field** `K` is a totally imaginary quadratic extension of a totally real field.
Concretely: `K = L(i)` where `L` is totally real (all embeddings `L → ℝ` land in `ℝ`).

### Why CM fields matter here

In a CM field, an element has `|σ(α)| = 1` in one embedding `σ: K → ℂ` if and only if
`|σ'(α)| = 1` in **all** embeddings `σ'`. This is because complex conjugation acts
transitively on the pairs of conjugate embeddings.

**Consequence:** The set `{u ∈ K : |u| = 1}` (unit circle elements) is well-behaved.
In non-CM fields, an element could have absolute value 1 in one embedding but not
in another, making the geometry harder to control.

### Example: `K = ℚ(i)`

- Totally real subfield: `ℚ` (trivially)
- `K = ℚ(i)` is CM
- `𝒪_K = ℤ[i]` (Gaussian integers)
- Class number `h(K) = 1`
- This is the field behind the classical grid construction.

---

## 4. The Minkowski Embedding

Given a number field `K` of degree `[K:ℚ] = 2f` (CM field with `f` pairs of complex
conjugate embeddings), the **Minkowski embedding** maps:

```
K ↪ ℂ^f
α ↦ (σ₁(α), σ₂(α), ..., σ_f(α))
```

where `σ₁,...,σ_f` are the `f` distinct pairs of complex conjugate embeddings.

### Properties

- `𝒪_K` maps to a **lattice** `Λ` in `ℂ^f` (discrete subgroup, full rank).
- The **covolume** of this lattice is `2^{-f} √|Disc(K)|`.
- **Root discriminant** = `|Disc(K)|^{1/[K:ℚ]}`. Bounded root discriminant means the
  lattice doesn't get too "spread out" as the degree grows.

### Unit distances from the lattice

If we have elements `u ∈ K` with `|σⱼ(u)| = 1` for all `j`, then in the Minkowski
embedding, `u` is a lattice point on the "unit torus" `U_Λ = {x ∈ Λ : |xⱼ| = 1 ∀j}`.

Translating any lattice point `x ∈ Λ ∩ B_R` by `u` gives `x + u`, which is still in
`Λ ∩ B_{R+1}`. But in the projection to a single coordinate (embedding `K ↪ ℂ ≅ ℝ²`),
the distance between `x` and `x + u` is `|σ₁(u)| = 1`.

**This is how unit distances arise:** every pair `(x, x+u)` with `x ∈ Λ ∩ B_{R-1}`
and `u ∈ U_Λ` is a unit-distance pair, and there are `~|U_Λ| · |Λ ∩ B_{R-1}|` such pairs.

---

## 5. Golod-Shafarevich Theory

### 5.1 The Problem

We need number fields of **arbitrarily large degree** but **bounded root discriminant**.
This is nontrivial because:

- The discriminant grows with the degree in general.
- We need the root discriminant `|Disc|^{1/[K:ℚ]}` to stay bounded as `[K:ℚ] → ∞`.

### 5.2 Class Field Towers

A **class field tower** is a sequence:

```
K₀ ⊂ K₁ ⊂ K₂ ⊂ K₃ ⊂ ⋯
```

where each `K_{i+1}` is the Hilbert class field of `Kᵢ` (the maximal unramified abelian
extension). The **class field tower conjecture** asked whether this tower can be infinite.

### 5.3 The Golod-Shafarevich Theorem (1964)

Let `G` be a pro-p group (inverse limit of finite p-groups) with:
- `d(G)` = minimal number of generators
- `r(G)` = minimal number of relations

**Theorem:** If `r(G) ≤ d(G)²/4`, then `G` is infinite.

This proves that certain class field towers are infinite — specifically, when the number
of relations grows slowly enough compared to the number of generators.

### 5.4 Application to Our Setting

We need towers that are:
1. Unramified outside a fixed finite set `T` of primes (→ bounded discriminant)
2. Split completely at a fixed prime `p` (→ many prime ideals for pigeonhole)

**Generator count:** `d = |T| - 1` (from the multi-quadratic subfield)

**Relation count:** Each splitting prime adds one relation, so `r ≤ d + |S| - 1`

**Golod-Shafarevich condition:**

```
d + |S| - 1 ≤ d²/4
```

With `|T| = 6, |S| = 2`: `5 + 1 = 6 ≤ 25/4 = 6.25` ✓

This gives infinitely many fields of growing degree, bounded root discriminant,
with `p = 101` splitting completely.

---

## 6. The Pigeonhole Principle on Ideal Classes

This is the mechanism that converts "many prime ideals" into "many unit-norm elements."

### Setup

- `K` is a CM field
- `P₁, P̄₁, ..., Pₛ, P̄ₛ` are conjugate pairs of prime ideals above a split prime `p`
- `k₁, ..., kₛ` are positive integer exponents

### The Count

Consider all ideals of the form:

```
I(a₁,...,aₛ) = P₁^{a₁} P̄₁^{k₁-a₁} ⋯ Pₛ^{aₛ} P̄ₛ^{kₛ-aₛ}
```

for `0 ≤ aⱼ ≤ kⱼ`. There are `∏(kⱼ+1)` such ideals, each lying in some ideal class in `Cl(K)`.

By pigeonhole: at least `∏(kⱼ+1) / h(K)` of them lie in the same class.

### Extracting Unit-Norm Elements

If `I(a)` and `I(a')` are in the same class, then `I(a) = (α) · I(a')` for some `α ∈ K`.
Set `u = α/ᾱ`. Then:

- `|u| = 1` (because `|α| = |ᾱ|` in a CM field)
- `u ∈ Q⁻²` where `Q = ∏(Pⱼ P̄ⱼ)^{kⱼ}` (the ideal denominator is bounded)
- Different pairs `(a, a')` give distinct `u` (because the ideals `(u) = (α²)` are distinct)

### The Payoff

We get `≥ ∏(kⱼ+1) / h(K)` unit-norm elements with bounded denominator.

If we have `s = f` prime ideal pairs (one per embedding pair, from the split prime)
and all `kⱼ = k`, this is:

```
|U| ≥ (k+1)^f / h(K)
```

With `h(K) ≤ |Disc(K)| ≤ r^{2f}` (bounded root discriminant):

```
|U| ≥ ((k+1)/r²)^f = u^f
```

Making `k` large enough gives `u > 36v/π`, which is exactly what Lemma 4.1 needs.