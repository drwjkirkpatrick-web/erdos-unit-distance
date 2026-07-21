# The Disproof of the Erdős Unit Distance Conjecture

## Full Self-Contained Proof

*Reconstructed from the human-verified writeup by Alon, Bloom, Gowers, Litt, Sawin, Shankar, Tsimerman, Wang, and Wood (arXiv:2605.20695), with explicit bounds from Sawin (arXiv:2605.20579).*

---

## 1. Statement

**Theorem 1.1.** *There exists ε > 0 such that there are point sets 𝒫ᵢ in ℝ² with |𝒫ᵢ| → ∞ and the number of unit-distance pairs in 𝒫ᵢ is at least |𝒫ᵢ|^{1+ε} for all i.*

This disproves:

**Erdős's Conjecture (1946).** *u(n) = n^{1+o(1)}, where u(n) is the maximum number of unit-distance pairs among n points in the plane.*

Sawin's refinement gives the explicit value **ε = 0.014**.

---

## 2. The Classical Construction (Erdős 1946)

Before the new proof, let's understand the classical lower bound that everyone believed was optimal.

### 2.1 Gaussian Integers

The Gaussian integers `ℤ[i] = {a + bi : a, b ∈ ℤ}` form a lattice in `ℂ ≅ ℝ²`. The key property is **unique factorization**: every Gaussian integer factors uniquely into Gaussian primes, just as every integer factors into rational primes.

### 2.2 The Grid Construction

Take a `√n × √n` portion of the integer lattice `ℤ²`. How many pairs of points are at distance exactly `r` for a given `r`? We need integer solutions to:

```
(a - c)² + (b - d)² = r²
```

The number of representations of `r²` as a sum of two squares, denoted `r₂(r²)`, is a well-studied arithmetic function. For the right choice of `r`, Erdős showed:

```
u(n) ≥ n^{1 + Ω(1/log log n)}
```

The `1/log log n` term → 0, so this is `n^{1+o(1)}` — *almost* linear, but with a subpolynomial gain.

### 2.3 Why People Believed the Conjecture

- The lower bound hadn't been improved in 80 years.
- The best upper bound `O(n^{4/3})` (Spencer-Szemerédi-Trotter, 1984) hadn't improved either.
- Alon-Bucić-Sauermann showed "most" non-Euclidean norms satisfy the conjecture.
- The gap between bounds was huge: `n^{1+o(1)}` vs `n^{4/3}`, but neither moved.

---

## 3. The Key Idea: Beyond the Gaussian Integers

### 3.1 The Insight

The Gaussian integers `ℤ[i]` are the ring of integers of the number field `K = ℚ(i)`. This is the simplest **CM field** (complex multiplication field). The AI proof asks:

> *What if we use a more complicated number field instead of ℚ(i)?*

The answer: if the field has the right properties, we can get **polynomially more** unit-distance pairs than the grid gives.

### 3.2 What Properties Do We Need?

We need a sequence of number fields `Kⱼ` with:

1. **Kⱼ is a CM field** — so that "absolute value 1 in one embedding ⟺ absolute value 1 in all embeddings" (this ensures unit-norm elements are genuinely unit distance in the plane).

2. **Growing degree**: `[Kⱼ : ℚ] → ∞` — more embeddings means more room for unit-norm elements.

3. **Bounded root discriminant**: `|Disc(Kⱼ)|^{1/[Kⱼ:ℚ]} ≤ r` for a fixed constant `r` — this keeps the lattice "not too spread out" as the degree grows.

4. **A split prime** `p` that splits completely in every `Kⱼ` — this provides many prime ideals to run the pigeonhole argument.

Fields satisfying (2)–(4) exist by **Golod-Shafarevich theory**.

---

## 4. Two Key Lemmas

### Lemma 4.1 (Geometry of Numbers / Bounded Window)

*Let f be a positive integer and 0 < δ ≤ 1. Let Λ be a full-rank lattice in `ℂᶠ` such that every nonzero `x ∈ Λ` has some coordinate with `|xᵢ| ≥ δ`. Assume the projection of Λ onto one coordinate is injective. Let `v ≥ δ⁻² · covol(Λ)^{1/f}`.*

*Suppose `|U_Λ| ≥ uᶠ` for some `u > 0`, where `U_Λ = {x ∈ Λ : |xᵢ| = 1 for all i}` (the "unit torus" lattice points).*

*Then for every `R ≥ 2`, there exists a translate `a + Λ` such that the set `(a+Λ) ∩ B_R` projected onto one coordinate gives a point set 𝒫 in `ℝ²` with:*

```
2ν(𝒫) ≥ (uπR² / (4vδ²))^f      (unit distance pairs)
|𝒫|  ≤ (9R²/δ²)^f              (total points)
```

**Why this gives the theorem:** If we can make `u > 36v/π` and keep `u, v, δ` constant while `f → ∞`, then:

```
log(2ν(𝒫))     log(uπR²/(4vδ²))
----------- ≥ —————————————————————— > 1
  log|𝒫|        log(9R²/δ²)
```

The ratio is bounded below by a constant `> 1`, so `ν(𝒫) ≥ |𝒫|^{1+ε}` for some `ε > 0`.

### Lemma 4.2 (Pigeonhole on Ideal Classes)

*Let K be a CM field. Let `P₁,...,Pₛ` be pairwise distinct prime ideals of `𝒪_K` with `Pᵢ ≠ P̄ⱼ` for all i,j. Let `k₁,...,kₛ` be positive integers. Define:*

```
Q = ∏ⱼ (Pⱼ P̄ⱼ)^{kⱼ}
U = {u ∈ Q⁻² : |u| = 1}    (elements of Q⁻² with complex absolute value 1)
```

*Then:*

```
|U| ≥ ∏(kⱼ + 1) / h(K)
```

*where `h(K)` is the class number of K. Moreover, `Q⁻² ⊆ D⁻¹𝒪_K` for a computable integer D.*

**Proof sketch:** Consider the `∏(kⱼ+1)` ideals `∏ⱼ Pⱼ^{aⱼ} P̄ⱼ^{kⱼ - aⱼ}` for `0 ≤ aⱼ ≤ kⱼ`. By pigeonhole, at least `∏(kⱼ+1)/h(K)` of these land in the same ideal class. Taking ratios of pairs in the same class gives elements `u = α/ᾱ` with `|u| = 1` and `u ∈ Q⁻²`. ∎

---

## 5. The Golod-Shafarevich Theorem

This is the deepest ingredient — it guarantees the number fields we need actually exist.

### 5.1 Statement

Let `G` be a pro-p group with `d = d(G)` generators and `r = r(G)` relations. If:

```
r ≤ d²/4
```

then `G` is **infinite**.

### 5.2 Application to Class Field Towers

Let S, T be finite disjoint sets of places of `ℚ` with `∞ ∈ S`. Let `G_T^S` be the Galois group of the maximal pro-2 extension of `ℚ` that is:
- **Unramified outside T** (only primes in T can ramify)
- **Split completely at S** (all primes in S must split completely)

**Generator count:** `d(G_T^S) = |T| - 1` (the 2-rank of the multi-quadratic field unramified outside T).

**Relation count:** `r(G_T^S) ≤ d(G_T^S) + |S| - 1` (each splitting prime adds one relation).

**Condition for infinity:**

```
|T| - 1 + |S| - 1 ≤ (|T| - 1)²/4
```

When this holds, `G_T^S` is infinite, giving an **infinite tower** of number fields of growing degree but bounded root discriminant (since only primes in T ramify, and tamely).

### 5.3 Concrete Parameters

Take:
```
T = {3, 5, 7, 11, 13, 17}     (|T| = 6)
S = {101, ∞}                   (|S| = 2)
```

Then:
- `d(G_T^S) = |T| - 1 = 5`
- `r(G_T^S) ≤ 5 + 2 - 1 = 6`
- Check: `6 ≤ 5²/4 = 6.25` ✓ (just barely!)

So `G_T^S` is infinite. There exist totally real fields `Lⱼ` of degrees `fⱼ → ∞`, unramified outside T, split completely at 101. Set `Kⱼ = Lⱼ(i)` — these are CM fields with:

- Root discriminant ≤ `r = 2·3·5·7·11·13·17 = 510,510`
- 101 splits completely in every `Kⱼ`

---

## 6. Assembling the Proof

### Step 1: Choose parameters

```
r = 2 · 3 · 5 · 7 · 11 · 13 · 17 = 510,510     (root discriminant bound)
k = ⌈18r³/π⌉ - 1                                (exponent for ideals)
p = 101                                          (split prime)
```

### Step 2: Apply Lemma 4.2

In each field `Kⱼ` of degree `2fⱼ` (where `fⱼ = [Lⱼ:ℚ]`), the prime 101 splits into `fⱼ` pairs of conjugate prime ideals. Apply Lemma 4.2 with all `kⱼ = k`:

```
|U| ≥ (k+1)^{fⱼ} / h(Kⱼ)
```

Using the class number bound `h(K) ≤ |Disc(K)|` (valid for `[K:ℚ] ≥ 4`):

```
|U| ≥ (k+1)^{fⱼ} · r^{-2fⱼ} = ((k+1) · r^{-2})^{fⱼ}
```

So `u = (k+1) · r^{-2}` in Lemma 4.1.

### Step 3: Apply Lemma 4.1

Set `Λ = p^{-2k} · 𝒪_{Kⱼ}` in its Minkowski embedding into `ℂ^{fⱼ}`. Then:

- `δ = p^{-2k} = 101^{-2k}` (minimum spacing)
- `v = r/2` (skewness bound, from root discriminant ≤ r)
- `u = ⌈18r³/π⌉ · r^{-2}` (from Step 2)

Check the key condition `u > 36v/π`:

```
u = ⌈18r³/π⌉ · r^{-2} ≈ 18r/π
36v/π = 36 · (r/2) / π = 18r/π

So u > 36v/π  ✓  (barely, by the ceiling)
```

### Step 4: Extract the exponent

From the ratio in Lemma 4.1:

```
ε = sup_{R≥2}  log(uπR²/(4vδ²))     log(uπ/(36v))
            --------------------- = ---------------
                 log(9R²/δ²)          log(36/δ²)
```

With the concrete parameters:

```
δ = 101^{-2⌈18r³/π⌉}     (astronomically small)
u = ⌈18r³/π⌉ · r^{-2}
v = r/2
r = 510,510
```

The original AI proof gives:

```
ε ≈ 6.24 × 10⁻³⁸
```

### Step 5: Sawin's Improvement

Sawin optimized the Golod-Shafarevich parameters and the number field choice to get:

```
ε = 0.014
```

This is the best **verified** explicit exponent. Subsequent MathOverflow optimizations (Naslund, spiderduckpig) claim up to `ε ≈ 0.0358` but are unverified.

---

## 7. The Full Proof in a Nutshell

```
Golod-Shafarevich theorem
    │
    ▼
Infinite tower of CM fields Kⱼ, deg → ∞, bounded root discriminant
    │
    ▼
Each Kⱼ has a split prime p → fⱼ conjugate prime ideal pairs
    │
    ▼
Pigeonhole on ideal classes (Lemma 4.2)
    │
    ▼
≥ ((k+1)/r²)^f  elements of unit complex absolute value, bounded denominator
    │
    ▼
Minkowski embed 𝒪_{Kⱼ} as lattice in ℂ^f, take bounded window
    │
    ▼
Geometry of numbers (Lemma 4.1): point set with
    ν(𝒫) ≥ |𝒫|^{1+ε}  unit distances
    │
    ▼
Erdős conjecture DISPROVED  ∎
```

---

## 8. Why This Was Hard to Find

From Thomas Bloom's reflection in the companion paper, the proof requires the confluence of four unlikely events:

1. Spending serious time on the unit distance problem
2. Actively trying to **disprove** the conjecture (against the consensus)
3. Believing number fields could beat the grid (which experts had dismissed)
4. Knowing enough class field theory to recognize that Golod-Shafarevich provides exactly the right tool

As Bloom writes: *"The AI met all of these criteria, and its success here echoes previous achievements: it often produces the most surprising results by persevering down paths that a human may have dismissed as not worth their time to explore."*

---

## 9. What's Left Open

- **Closing the gap:** The upper bound is still `O(n^{4/3})`. The true exponent `C₈₄ = lim sup log u(n) / log n` lies in `[1.014, 4/3]`.
- **Verifying the MathOverflow improvements:** Claims up to `1.0358` exist but are unverified.
- **Other Erdős problems:** The same number-theoretic construction may apply to related problems in discrete geometry.
- **The "lattice + pigeonhole" ceiling:** Sawin showed this method caps at `1 + 1/4.116 ≈ 1.243`.

## References

1. Erdős, P. (1946). *On sets of distances of n points.* Amer. Math. Monthly 53, 248–250.
2. Spencer, J., Szemerédi, E., Trotter, W. (1984). *Unit distances in the Euclidean plane.*
3. Alon, Bloom, Gowers, Litt, Sawin, Shankar, Tsimerman, Wang, Wood (2026). *Remarks on the disproof of the unit distance conjecture.* arXiv:2605.20695.
4. Sawin, W. (2026). *An explicit lower bound for the unit distance problem.* arXiv:2605.20579.
5. OpenAI (2026). *An OpenAI model has disproved a central conjecture in discrete geometry.*
6. Golod, E.S., Shafarevich, I.R. (1964). *On the class field tower.* Izv. Akad. Nauk SSSR 28, 271–272.
7. Hajir, F., Maire, C., Ramakrishna, R. (2021). *Cutting towers of number fields.* Ann. Math. Québec 45, 321–345.
8. Ellenberg, J., Venkatesh, A. (2007). *Reflection principles and bounds for class group torsion.* IMRN 2007.