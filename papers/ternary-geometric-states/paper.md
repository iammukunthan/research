# A Ternary Framework for Axis-Aligned Geometric States: Boundary Structure, Duality, and Connection

**Mukunthan Pathmanesan**

*March 2, 2026*

## Abstract

We introduce a classification framework for axis-aligned geometric configurations in which each coordinate axis carries two boundary parameters a₁ and a₂ taking values in the extended non-negative reals [0,∞]. From these parameters three fundamental states emerge naturally — Free (F), Bound (B), and Confined (C) — together with transitional and mirror configurations forming a complete picture of seven distinct axis configurations on the compactified half-line. The framework unifies equations, inequalities, and free variables as the same parameter structure at different values. In three dimensions the 27 possible state triples drawn from the three fundamental states, encoded in base 3 with F=0, B=1, C=2, form a ternary state space with complement duality: every state s satisfies s + D(s) = 26, with the fully Bound state BBB = 13 at the unique self-complementary center. The state space carries the structure of a finite distributive lattice isomorphic to the threefold product of the 3-chain, and its automorphism group as a labeled combinatorial structure is S₃ × S₃ — axis permutations combined with the dihedral group acting on trit values. Under axis-permutation symmetry the 27 states reduce to exactly 10 fundamental shape classes. The Bound state BBB is the unique configuration in which all three geometric regions — interior, body, and ambient — simultaneously exist, providing a necessary and sufficient criterion for sealed interior. The confinement level distribution is given by the trinomial coefficients of (1+x+x²)³, symmetric about its center by the complement duality. We state and partially prove the Connection Dimension Conjecture — that the dimension of the connection structure generated among generic elements in a homogeneous region equals the state value — and identify its precise open cases. A spiral representation organizes all 27 states by dimension, confinement level, and state purity. The framework situates naturally within cubical complex theory, ternary coding theory, and distributive lattice combinatorics.

---

## 1. Motivation and Foundational Observation

A point at signed coordinates (p, q, r) in standard Euclidean space is completely described by those three numbers. They give its position. They do not encode how the point arose, what it implies about surrounding space, or how it connects structurally to other elements.

Consider three situations each producing a point at the same location (p, q, r).

**Situation A.** Three coordinate values are assigned independently with no relationship between them or to surrounding structure. The point exists in isolation.

**Situation B.** A three-dimensional bounded region shrinks progressively — all boundaries converging inward — until it collapses to a single point. The point is the limit of an enclosing solid.

**Situation C.** Three independent constraint equations, one per axis, are simultaneously satisfied at exactly this location. The point is the intersection of three level sets.

Standard coordinates record (p, q, r) in all three cases without distinction. The framework proposed here encodes these distinctions directly. Each axis carries two boundary parameters from which a state emerges, and from the state, the geometric character of the object — what it encloses, what surrounds it, how it connects to other elements — follows without additional specification. These three situations correspond to states FFF, BBB (in the limit of collapse), and CCC respectively, as developed in Section 7.1.

This framework does not introduce new geometric objects. The objects classified are products of coordinate intervals and their degenerate cases, well-studied as cubical complexes and rectangular polyhedra in topology. The contribution is the systematic encoding, the duality structure it reveals, the lattice and symmetry theory of the resulting state space, and the conjectured connection between algebraic state and geometric connectivity.

---

## 2. Single-Axis Structure

### 2.1 The Parameter Pair

For a single coordinate axis, define two boundary parameters taking values in the extended non-negative reals:

```
a₁ ∈ [0,∞]    the inner boundary parameter
a₂ ∈ [0,∞]    the outer boundary parameter
subject to  a₁ ≤ a₂
```

These parameters measure the inner and outer extent of a geometric object from the axis origin. The signed position of an object in ℝ is given by a separate translation parameter; a₁ and a₂ describe the object's boundary structure independently of its location. To place an object at signed position x₀ ∈ ℝ, the body occupies [x₀ + a₁, x₀ + a₂].

Allowing a₁ and a₂ to take the value ∞ is not a notational convenience but a structural necessity: 0 and ∞ are the two endpoints of the compactified half-line, symmetric under the compactification map defined below, and configurations at infinity are genuine mirror images of configurations at the origin rather than degenerate limits to be discarded.

**Compactification.** Define φ: [0,∞] → [0,1] by φ(x) = x/(1+x), with φ(∞) = 1. Under φ the extended parameter space [0,∞] maps bijectively onto [0,1], and 0 and ∞ map to the two endpoints 0 and 1 of the unit interval. These endpoints are symmetric peers: neither is more fundamental than the other.

### 2.2 Three Natural Regions

For any valid (a₁, a₂), three regions emerge automatically:

```
0 ─────────────── a₁ ─────────────── a₂ ──────────────────── ∞

      INTERIOR            BODY                AMBIENT
      [0, a₁)           [a₁, a₂]             (a₂, ∞)
```

**Interior [0, a₁):** The region between the axis origin and the inner boundary. Defined relative to the origin-based parameterization; it is not the topological interior of the body set in ℝ but an auxiliary region whose existence and extent are determined solely by a₁.

**Body [a₁, a₂]:** The geometric object itself, between inner and outer boundaries.

**Ambient (a₂, ∞):** The open space beyond the outer boundary, extending toward ∞.

Each region's existence depends solely on parameter values:

```
Interior exists  ⟺  a₁ > 0        (inner boundary is above the origin)
Body exists      ⟺  a₁ < a₂       (boundaries are distinct)
Ambient exists   ⟺  a₂ < ∞        (outer boundary is below infinity)
```

**Partition Identity.** Under φ the three regions partition [0,1] completely — their images are disjoint up to boundary points of measure zero, and their union covers all of [0,1]. This holds for all valid (a₁, a₂) including the cases a₁=0, a₂=∞, and a₁=a₂=∞. When a region is empty its normalized measure is zero.

For Config 7 (a₁=a₂=∞): φ(interior) = [0,1), φ(body) = {1}, φ(ambient) = ∅. These are disjoint and union to [0,1]. The Partition Identity holds.

### 2.3 The Seven Parameter Configurations

Allowing both parameters to range over all of [0,∞] subject to a₁ ≤ a₂, the distinct region structures are organized in a natural grid: whether a₁ is 0, a finite positive value, or ∞; and whether a₂ is finite or ∞; plus the degenerate case a₁ = a₂.

```
               a₂ = ∞                    a₂ = q < ∞
               (no outer boundary)        (outer boundary present)
────────────────────────────────────────────────────────────────────
a₁ = 0:        Config 1: Free            Config 2: Half-Open-Out
a₁ = p > 0:    Config 3: Half-Open-In   Config 4: Bounded
a₁ = ∞:        Config 7: Retracted      (impossible: a₁ > a₂)
a₁ = a₂:       Config 7 (when ∞)        Config 5/6: Confined (finite p)
```

**Config 1 — Free (F,F): a₁ = 0, a₂ = ∞**
No boundaries. Body occupies the entire axis. Interior empty (a₁=0). Ambient empty (a₂=∞). In normalized coordinates: body=1, interior=0, ambient=0. Body takes everything.

**Config 2 — Half-Open-Out (F,B): a₁ = 0, a₂ = q**
Outer boundary present at q. Body from 0 to q. No interior (a₁=0). Ambient exists beyond q. Transitional: has ambient but no interior.

**Config 3 — Half-Open-In (B,F): a₁ = p, a₂ = ∞**
Inner boundary present at p. Body from p to ∞. Interior [0,p) exists. No ambient (a₂=∞). Transitional: has interior but no ambient.

**Config 4 — Bounded (B,B): a₁ = p, a₂ = q, with 0 < p < q < ∞**
Both boundaries finite and distinct. All three regions exist simultaneously with positive measure. The only configuration where interior, body, and ambient all coexist.

**Config 5 — Half-Confined (B,C): a₁ = p, a₂ → p⁺**
Boundaries converging from above. Body shrinks toward zero. Interior exists. Records a degeneration path in parameter space rather than a distinct subset of ℝ; as a point set identical to Config 6.

**Config 6 — Confined (C,C): a₁ = a₂ = p, with 0 < p < ∞**
Boundaries coincide at a finite point p. Body has zero thickness. Interior [0,p) exists. Ambient (p,∞) exists. In normalized coordinates: body=0, interior>0, ambient>0.

**Config 7 — Retracted (∞,∞): a₁ = a₂ = ∞**
Both boundaries at infinity. Body is the single point {∞} — zero measure at any finite scale. Interior occupies the entire axis [0,∞). Ambient is empty. In normalized coordinates: interior=1, body=0, ambient=0. Interior takes everything.

**Config 7 is the compactified mirror of Config 1.** Under φ:

```
Config 1 (Free):      body=[0,1),     interior=∅,    ambient=∅    → body takes all
Config 7 (Retracted): interior=[0,1), body={1},      ambient=∅    → interior takes all
```

These are related by the exchange body ↔ interior. Just as Config 1 has body everywhere and no boundaries, Config 7 has interior everywhere and no body at any finite scale. Neither is more fundamental: they are the two endpoints of the parameter grid, symmetric under φ.

Config 7 is also the natural limit of Config 3 as p → ∞ — the inner boundary retreating to infinity — in exact parallel with how Config 6 is the natural limit of Config 4 as the body collapses:

```
Config 4 (Bounded)      → Config 6 (Confined):   body collapses as a₂ → a₁
Config 3 (Half-Open-In) → Config 7 (Retracted):  body retreats as a₁ → ∞
```

**Complete table of all seven configurations:**

```
Config    a₁    a₂     Interior      Body        Ambient   Character
────────────────────────────────────────────────────────────────────────────
1 (F,F)   0     ∞      empty         all         empty     Free — body everywhere
2 (F,B)   0     q      empty         [0,q]       yes       Half-Open-Out
3 (B,F)   p     ∞      [0,p)         [p,∞)       empty     Half-Open-In
4 (B,B)   p     q      [0,p)         [p,q]       yes       Bounded — all three exist
5 (B,C)   p     p↑     [0,p)         zero↑       yes       Half-Confined (limit of 4)
6 (C,C)   p     p      [0,p)*        {p}         yes       Confined — equation
7 (∞,∞)   ∞     ∞      [0,∞) = all   {∞}†        empty     Retracted — interior everywhere
────────────────────────────────────────────────────────────────────────────
* Interior exists but is not sealed (no body of positive thickness at finite scale).
† Body exists only as the point at infinity; zero measure at every finite scale.
  Configs 5 and 6 are identical as point sets; they differ in origin.
  Config 7 is the compactified mirror of Config 1 under body ↔ interior exchange.
```

**Region existence across all seven configurations:**

```
Config     Interior         Body      Ambient
─────────────────────────────────────────────────────
(F,F)      no               yes       no          body = all
(F,B)      no               yes       yes
(B,F)      yes, [0,p)       yes       no
(B,B)      yes, [0,p)       yes       yes         ← only one with all three
(B,C)      yes              zero↑     yes
(C,C)      yes*             zero      yes
(∞,∞)      yes, [0,∞)=all  zero†     no          interior = all
─────────────────────────────────────────────────────
* Interior exists but not sealed.
† Body = {∞}, zero measure at any finite scale.
```

**The three fundamental region exchanges.** The three region types — interior, body, ambient — admit three pairwise exchange symmetries, one for each pair:

```
Body ↔ Ambient:    maps Config 1 (Free) ↔ Config 6 (Confined)
                   realized by complement D: F ↔ C within the trit encoding

Body ↔ Interior:   maps Config 1 (Free) ↔ Config 7 (Retracted)
                   the new symmetry revealed by treating ∞ as a genuine value

Interior ↔ Ambient: maps Config 7 (Retracted) ↔ Config 6 (Confined)
                    the composition of the first two exchanges
```

These three involutions, each exchanging two of the three region types while fixing the third, generate a group isomorphic to S₃ acting on the set {interior, body, ambient}. The ternary encoding captures the first exchange (D: F↔C, fixing B). The second and third exchanges involve Config 7 and point toward the extended framework of Problem 2.

**Paths through parameter space.** The seven configurations are connected by natural directed paths:

```
Free (1) → Half-Open-Out (2) → Bounded (4) → Confined (6)
Free (1) → Half-Open-In  (3) → Bounded (4) → Confined (6)
Free (1) → Half-Open-In  (3) → Retracted (7)
```

There are two paths from Free to Bounded — introduce the outer boundary first, or the inner boundary first — and one path from Bounded to Confined (body collapses). Config 3 also leads to Retracted as its boundary retreats to infinity. Configs 5 and 6 share the same point set; they differ in the path by which they are reached.

### 2.4 The Three Fundamental States

The ternary encoding used throughout this paper focuses on three fundamental configurations — those where each parameter is at a natural extreme or both are equal at a finite value:

**Free (F) — Config 1.** a₁=0, a₂=∞. Body occupies the entire axis. No interior, no ambient.

**Bound (B) — Config 4.** 0 < a₁ < a₂ < ∞. All three regions coexist with positive measure.

**Confined (C) — Config 6.** a₁=a₂=p, finite p. Body has zero measure. Interior and ambient both exist.

The Retracted configuration (Config 7) and the transitional configurations (Configs 2 and 3) are not part of the ternary encoding. Config 7 is the compactified mirror of Free under body-interior exchange and is the principal subject of Problem 2. The transitional configurations are intermediate between Free and Bound and are discussed alongside Config 7 in Problem 2.

The three fundamental states stand in a precise structural relationship:

```
State F:   body = 1,  interior = 0,  ambient = 0    (body takes everything)
State B:   body > 0,  interior > 0,  ambient > 0    (all three coexist)
State C:   body = 0,  interior > 0,  ambient > 0    (body has nothing)
```

Free and Confined are complements under D (Section 3.5). Bound is self-complementary. Retracted is the mirror of Free under body-interior exchange — a distinct structural relationship not captured by D within the three-state encoding.

---

## 3. The Ternary State Space

### 3.1 Encoding and Scope

In three dimensions each axis independently carries a fundamental state from {F, B, C}. Assign integer values:

```
F = 0,    B = 1,    C = 2
```

The geometric configuration is encoded as a state triple (x-state, y-state, z-state) read as a base-3 integer:

```
s = 9·(x-state) + 3·(y-state) + (z-state)
```

This gives 27 states from 000₃ = 0 (FFF) to 222₃ = 26 (CCC). The individual axis states are recovered directly:

```
z-state = s mod 3
y-state = ⌊s/3⌋ mod 3
x-state = ⌊s/9⌋
```

**Scope.** The 27-state ternary space classifies configurations where each axis is in one of the three fundamental states: Free, Bound, or Confined. The other four configurations — Half-Open-Out (Config 2), Half-Open-In (Config 3), Half-Confined (Config 5), and Retracted (Config 7) — are not part of this encoding. Two natural extensions arise: (a) including Config 7 (Retracted) as a fourth fundamental state gives a 4-state system with 4³=64 states in three dimensions; (b) additionally including the two transitional configurations (Configs 2 and 3) gives a 5-state system with 5³=125 states. Both extensions are described in Problem 2 of Section 11. All theorems and results in the remainder of this paper apply to the 27-state ternary space.

### 3.2 Dimension

**Definition.** The dimension of state s is:

```
dim(s) = 3 − #{axes in state C}
```

An axis in state C contributes zero body thickness and zero dimension. Axes in states F or B each contribute one dimension.

```
0 C axes → 3D:  8 states   (2³ combinations of F and B)
1 C axis → 2D:  12 states  (4 combinations of F,B on two axes × 3 positions for C)
2 C axes → 1D:  6 states   (2 combinations on one axis × 3 positions)
3 C axes → 0D:  1 state    (CCC only)
Total:          27  ✓
```

### 3.3 The Ten Fundamental Shape Classes

Under the axis-permutation group S₃, the 27 states collapse to exactly 10 equivalence classes determined by the multiset of trit values:

```
Class       Trit multiset    Members   Dim   Description
────────────────────────────────────────────────────────────────────────
{F,F,F}     {0,0,0}             1      3D    Undifferentiated space
{F,F,B}     {0,0,1}             3      3D    Infinite slab
{F,B,B}     {0,1,1}             3      3D    Infinite column
{B,B,B}     {1,1,1}             1      3D    Sealed solid — unique
{F,F,C}     {0,0,2}             3      2D    Infinite plane
{F,B,C}     {0,1,2}             6      2D    Half-plane / infinite strip
{B,B,C}     {1,1,2}             3      2D    Finite rectangle
{F,C,C}     {0,2,2}             3      1D    Infinite line
{B,C,C}     {1,2,2}             3      1D    Finite line segment
{C,C,C}     {2,2,2}             1      0D    Equation point
────────────────────────────────────────────────────────────────────────
Total: 1+3+3+1+3+6+3+3+3+1 = 27  ✓
```

The class {B,B,B} has exactly one member. The class {F,B,C} has 6 members — the 3! permutations of three distinct trit values.

### 3.4 Confinement Level

**Definition.** The confinement level of state s = (t₁, t₂, t₃) is ℓ(s) = t₁ + t₂ + t₃, ranging from 0 (FFF) to 6 (CCC).

**Proposition.** The number of states at confinement level k equals the coefficient of xᵏ in (1 + x + x²)³.

*Proof.* Each axis independently contributes 0, 1, or 2 to the total level. The generating function for one axis is (1 + x + x²), and since the three axes are independent the joint generating function is (1 + x + x²)³. The coefficient of xᵏ counts triples (t₁, t₂, t₃) with t₁ + t₂ + t₃ = k. □

```
Level    0   1   2   3   4   5   6
Count    1   3   6   7   6   3   1
```

The distribution is symmetric about level 3. The extra count at level 3 (7 rather than 6) is BBB — the unique self-complementary state. These are the trinomial coefficients T(3,k), satisfying T(n,k) = T(n−1,k) + T(n−1,k−1) + T(n−1,k−2).

Confinement level and dimension are orthogonal: level measures total constraint, dimension measures spatial extent. BBB has dimension 3 and level 3; CCC has dimension 0 and level 6.

### 3.5 The Complement Duality

**Definition.** The complement operation D acts by D(t) = 2 − t on trit values: D(F) = C, D(B) = B, D(C) = F. Applied componentwise: D(t₁, t₂, t₃) = (2−t₁, 2−t₂, 2−t₃).

**Theorem (Complement Duality).** For every state s ∈ {0,...,26}, s + D(s) = 26.

*Proof.* Write s = 9t₁ + 3t₂ + t₃. Then D(s) = 9(2−t₁) + 3(2−t₂) + (2−t₃) = 18+6+2−s = 26−s. □

**Corollary.** ℓ(s) + ℓ(D(s)) = 6 for every state s, confirming the symmetry of the level distribution about level 3.

The 13 complementary pairs plus the unique center:

```
0 ↔ 26    FFF ↔ CCC         9 ↔ 17    BFF ↔ BCC
1 ↔ 25    FFB ↔ CCB        10 ↔ 16    BFB ↔ BCB
2 ↔ 24    FFC ↔ CCF        11 ↔ 15    BFC ↔ BCF
3 ↔ 23    FBF ↔ CBC        12 ↔ 14    BBF ↔ BBC
4 ↔ 22    FBB ↔ CBB                13    BBB  (self)
5 ↔ 21    FBC ↔ CBF
6 ↔ 20    FCF ↔ CFC
7 ↔ 19    FCB ↔ CFB
8 ↔ 18    FCC ↔ CFF
```

**BBB = 13 = 26/2** is the exact center and the unique self-complementary state: D(1,1,1) = (1,1,1).

**Geometric meaning.** D replaces every Free axis with Confined and every Confined axis with Free, while preserving Bound axes. Examples:

```
FFC = 2    Infinite plane  (dim 2)  ↔  CCF = 24   Infinite line    (dim 1)   2+24=26
FFB = 1    Infinite slab   (dim 3)  ↔  CCB = 25   Line segment     (dim 1)   1+25=26
FBB = 4    Infinite column (dim 3)  ↔  CBB = 22   Finite rect.     (dim 2)   4+22=26
FFF = 0    Undiff. space   (dim 3)  ↔  CCC = 26   Equation point   (dim 0)   0+26=26
```

In each pair, freedom and confinement exchange roles exactly while Bound structure is preserved.

**Relationship to the three region exchanges.** The complement D realizes the Body ↔ Ambient exchange in the trit encoding (Free has body=1 and Confined has ambient dominant; D swaps them). The Body ↔ Interior exchange — mapping Config 1 (Free) to Config 7 (Retracted) — acts outside the three-state encoding and requires the extended framework of Problem 2. The Interior ↔ Ambient exchange — mapping Config 7 (Retracted) to Config 6 (Confined) — is the composition of the first two.

### 3.6 Symmetries of the State Space

**Axis permutation (group S₃, order 6).** Permuting the three coordinate axes permutes the trit positions.

**Complement involution D (order 2).** The map tᵢ ↦ 2−tᵢ is an involution with unique fixed point BBB=(1,1,1). Swaps Free and Confined, preserves Bound.

**Cyclic trit rotation R (order 3).** The map tᵢ ↦ (tᵢ+1) mod 3 cycles F→B→C→F on each trit. On pure states: R(FFF)=BBB, R(BBB)=CCC, R(CCC)=FFF. Together D and R generate a group of order 6 on trit values isomorphic to S₃, since D is an involution, R has order 3, and DRD = R⁻¹.

**Automorphism group.** The full automorphism group of the labeled combinatorial state space {0,1,2}³ — preserving the ternary digit structure, the confinement-level stratification, and the partial order — is S₃ × S₃, where the first factor permutes the three axis positions and the second (generated by D and R) acts on trit values. This characterizes the symmetry of the combinatorial encoding; it is not a statement about symmetries of the geometric shapes themselves.

**Lattice structure.** The coordinatewise partial order s ≤ t (sᵢ ≤ tᵢ for all i) makes the state space a finite distributive lattice isomorphic to the threefold product of the 3-chain {0 < 1 < 2}. Increasing order means increasing constraint. D is the unique order-reversing involution of this lattice fixing the central element BBB.

---

## 4. Geometric Properties

### 4.1 The Three Pure States and Their Nesting

**(F,F,F) = 0 — Undifferentiated Space.** a₁=0, a₂=∞ on every axis. Body encompasses all of 3D space. No interior, no ambient. Three-dimensional but entirely undifferentiated — no boundaries exist.

**(B,B,B) = 13 — Fully Structured Solid.** 0 < a₁ < a₂ < ∞ on every axis. All three regions exist simultaneously on every axis. Decimal 13, exactly half of 26. Unique self-complementary state.

**(C,C,C) = 26 — Equation Point.** a₁=a₂ on every axis. Body has zero thickness. Zero-dimensional. Complement of FFF (0+26=26).

**The nested relationship:**

```
(C,C,C)  equation point
              sits inside
(B,B,B)  interior of the solid
              sits inside
(F,F,F)  undifferentiated surrounding space
```

Moving from FFF toward BBB by replacing F axes with B axes progressively introduces boundaries. Moving from BBB toward CCC by replacing B axes with C axes progressively collapses the body to zero thickness. The cyclic rotation R provides the algebraic path FFF → BBB → CCC in two steps.

**The mirror of FFF.** The Retracted configuration (∞,∞,∞) — all axes at Config 7 — is the compactified mirror of FFF under body-interior exchange. Where FFF has body everywhere and no interior, (∞,∞,∞) has interior everywhere and no body at any finite scale. In the extended framework of Problem 2 this configuration completes the symmetric picture: three pure states on the axis (the Free pole, the Bound center, the Confined pole) together with the Retracted mirror at the ∞-pole. The three pairwise region exchanges then act symmetrically among all four pole states.

### 4.2 The Sealed Interior Theorem

**Theorem.** An axis-aligned product shape has genuinely sealed interior — interior that cannot be reached from the ambient region without crossing a body of positive thickness — if and only if all three axes are in state B.

*Proof.* For a single axis, two conditions must hold simultaneously: (1) a₁ > 0 (interior exists); (2) a₁ < a₂ (body has positive thickness). State F fails condition (1) since a₁=0. State C fails condition (2) since a₁=a₂. State B satisfies both. For a three-dimensional product shape the body is [a₁¹,a₂¹] × [a₁²,a₂²] × [a₁³,a₂³] and the interior (in the sense of Section 2.2) is (0,a₁¹) × (0,a₁²) × (0,a₁³). A path from the ambient region to the interior must cross the body in at least one axis direction. This is sealed in all directions if and only if every axis satisfies both conditions simultaneously. Therefore all three axes must be in state B. □

**Corollary.** No shape of dimension 0, 1, or 2 has sealed interior. Such shapes always have at least one C axis with zero body thickness.

Among the 27 states, BBB = 13 is the unique state with sealed interior. It is also the unique self-complementary state — complete in itself, requiring no complement to be whole.

### 4.3 Lattice Operations on State Types

These operations act on types — the trit classification — not on specific parameter values. Whether a specific geometric intersection is non-empty depends on the actual values of a₁ and a₂, which the type encoding does not track.

**Type of intersection.** The type of a non-empty intersection lies at or above the lattice join s ∨ t (coordinatewise max), since intersection can only impose additional constraints. The intersection type may be strictly above s ∨ t: two Bounded intervals on the same axis (each type B) may intersect in a single point (type C), strictly above B in the lattice. Whether the intersection is non-empty at all depends on specific parameter values.

**Cartesian product (state concatenation).** The Cartesian product of shapes in complementary coordinate subspaces concatenates their state vectors. This gives the state encoding the structure of a graded monoid under Cartesian product, graded by dimension.

**Boundary operator.** The face operation Fᵢ replaces a B-trit at position i with a C-trit: tᵢ: 1→2. This decreases dimension by 1 and increases confinement level by 1. The full boundary ∂s collects all states obtained by applying Fᵢ for each position i with tᵢ=1. This corresponds to the walls of a box or endpoints of a segment, and corresponds directly to the cubical boundary operator: ∂ maps n-chains to (n−1)-chains by replacing B-trits with C-trits one position at a time.

---

## 5. The Connection Dimension Conjecture

### 5.1 Motivation

In a **Free (F) region** — no boundaries anywhere — elements inhabit undifferentiated space with no structural connection imposed by the state. Three points in a Free region are three isolated locations. Connection dimension: 0.

In a **Bound (B) region** — finite boundaries on every axis — two generic points are connected by the line segment between them, lying within the convex region. Three generic points generate pairwise line segments: a 1-dimensional connection structure. Connection dimension: 1.

In a **Confined (C) region** — all axes equation-defined — three non-collinear points in general position (with linear constraints) span a unique plane: a 2-dimensional affine subspace. Connection dimension: 2.

### 5.2 Statement

**Conjecture (Connection Dimension Principle).** Let R be a homogeneous region with all axes carrying the same state value v ∈ {0,1,2}. For generic finite sets of elements contained in R, the dimension of the minimal connection structure generated by those elements within R equals v:

```
State 0 (Free):     connection dimension 0  — elements independent, no connection
State 1 (Bound):    connection dimension 1  — pairwise line segments
State 2 (Confined): connection dimension 2  — collective surface through elements
```

A formal definition of connection structure requires specifying a map from finite subsets of regions to geometric complexes with dimension measured topologically or via Hausdorff dimension; this formalization is left for Problem 1.

### 5.3 Partial Results

**Bound case (v=1), established.** Two generic points in a convex Bound region are connected by a unique line segment (dimension 1) lying within the region. Three points generate a triangle skeleton — a 1-dimensional complex. Matches the conjecture.

**Confined case (v=2), established for linear constraints.** Three non-collinear points on a common affine subspace (a Confined region defined by linear equations) span a unique plane — a 2-dimensional affine subspace. Classical linear algebra confirms the conjecture for linear Confined regions.

**Free case (v=0), degenerate.** No connection imposed by the state. Each point stands alone. Matches the conjecture vacuously.

### 5.4 Open Cases

**Nonlinear Confined regions.** Three generic points on a nonlinear surface locally lie on a 2-dimensional manifold, but the global minimal connection structure may differ depending on the geometry.

**Mixed-state regions.** The conjecture applies to homogeneous regions. For regions with different states on different axes the effective connection dimension requires a separate definition.

**k > 3 elements.** For k generic elements in a Confined region of dimension d, the connection structure may have dimension greater than 2 when k is large relative to d.

**Formal definition.** The fundamental gap is that connection structure and its dimension are not formally defined. A rigorous formulation requires specifying a map from finite subsets of regions to geometric complexes and defining dimension via topological or Hausdorff dimension of that complex.

---

## 6. Complete Classification Table

```
Dec  State  Dim   Interior    Body    Ambient   Shape
──────────────────────────────────────────────────────────────────────
26   CCC    0D    —           none    yes       Equation point
──────────────────────────────────────────────────────────────────────
24   CCF    1D    —           yes     yes       Infinite line
25   CCB    1D    —           yes     yes       Line segment
20   CFC    1D    —           yes     yes       Infinite line
23   CBC    1D    —           yes     yes       Line segment
8    FCC    1D    —           yes     yes       Infinite line
17   BCC    1D    —           yes     yes       Line segment
──────────────────────────────────────────────────────────────────────
18   CFF    2D    —           yes     yes       Infinite plane
19   CFB    2D    —           yes     yes       Half-plane
21   CBF    2D    —           yes     yes       Half-plane
22   CBB    2D    —           yes     yes       Finite rectangle
6    FCF    2D    —           yes     yes       Infinite plane
5    FBC    2D    —           yes     yes       Infinite strip
11   BFC    2D    —           yes     yes       Infinite strip
16   BCB    2D    —           yes     yes       Finite rectangle
7    FCB    2D    —           yes     yes       Half-plane
15   BCF    2D    —           yes     yes       Half-plane
2    FFC    2D    —           yes     yes       Infinite plane
14   BBC    2D    —           yes     yes       Finite rectangle
──────────────────────────────────────────────────────────────────────
0    FFF    3D    —           yes     none      Undifferentiated space
1    FFB    3D    —           yes     partial   Infinite slab
3    FBF    3D    —           yes     partial   Infinite slab
9    BFF    3D    —           yes     partial   Infinite slab
4    FBB    3D    —           yes     partial   Infinite column
10   BFB    3D    —           yes     partial   Infinite column
12   BBF    3D    —           yes     partial   Infinite column
13   BBB    3D    SEALED      yes     yes       Full solid — unique
──────────────────────────────────────────────────────────────────────
Interior: SEALED = enclosed on all sides by body of positive thickness
          (origin-based interior per Section 2.2, not topological interior of body).
          — = no sealed interior: at least one axis has zero body thickness or a₁=0.
Partial ambient: ambient exists on bounded axes, absent on free axes (a₂=∞).
Table scope: all 27 states use only {F,B,C} per axis.
The Retracted config (∞,∞) and transitional configs (F,B),(B,F) are
outside this encoding; see Sections 2.3, 3.1, and Problems 2–3.
```

**Three structural observations.**

First: BBB=13 is the unique state with sealed interior across all 27 states and all dimensions.

Second: No shape of dimension 0, 1, or 2 has sealed interior — lower-dimensional shapes always have at least one C axis with zero body thickness.

Third: Complementary pairs are dimensionally dual. CFF=18 (plane, dim 2) ↔ FCC=8 (line, dim 1): 18+8=26. FFB=1 (slab, dim 3) ↔ CCB=25 (segment, dim 1): 1+25=26. FBB=4 (column, dim 3) ↔ CBB=22 (rectangle, dim 2): 4+22=26. Freedom and confinement exchange roles exactly in each pair.

---

## 7. Examples

### 7.1 Three Geometrically Distinct Points at the Same Location

Three points at identical signed coordinates (p, q, r) in ℝ³, distinguished by their states:

**Free Point — FFF = 0.** Coordinate values assigned independently with no surrounding structure. Three such points are three isolated, unconnected locations.

**Bound Point — BBB = 13** (in the limit of collapse). Arrived by converging boundaries on all three axes. Carries the record of having been surrounded by sealed interior. Three such points share bounding character and naturally generate pairwise line connections.

**Confined Point — CCC = 26.** Three independent equations simultaneously satisfied. Three such confined points in general position (with linear constraints) collectively determine a unique plane — a connection structure of dimension 2.

Standard coordinates record (p,q,r) identically in all three cases. The framework records FFF=0, BBB=13, CCC=26 — evenly spaced through the state space. Free and Confined are complements (0+26=26). Bound is the self-complementary center (13+13=26). The arithmetic encodes the geometry.

### 7.2 Lines and Their Complements

**Infinite Line — CCF = 24.** Two axes confined, one free. Dimension 1.
Complement: D(CCF) = FFC = 2, infinite plane (dim 2). Sum: 24+2 = 26. ✓

**Line Segment — CCB = 25.** Two axes confined, one bounded. Dimension 1.
Complement: D(CCB) = FFB = 1, infinite slab (dim 3). Sum: 25+1 = 26. ✓

### 7.3 Planes and Their Complements

**Infinite Plane — CFF = 18.** One axis confined, two free. No interior (a₁=0 on free axes). Dimension 2.
Complement: D(CFF) = FCC = 8, infinite line (dim 1). Sum: 18+8 = 26. ✓

**Finite Rectangle — CBB = 22.** One axis confined, two bounded. No sealed interior — C axis has zero body thickness. Dimension 2.
Complement: D(CBB) = FBB = 4, infinite column (dim 3). Sum: 22+4 = 26. ✓

### 7.4 The Solid Box — BBB = 13

```
x: a₁ = p₁, a₂ = p₂     y: a₁ = q₁, a₂ = q₂     z: a₁ = r₁, a₂ = r₂
```

Interior: (0,p₁)×(0,q₁)×(0,r₁) — genuinely sealed on all sides.
Body: solid box from (p₁,q₁,r₁) to (p₂,q₂,r₂).
Ambient: all space beyond outer boundaries.
Dimension: 3D. Decimal: 13. Self-complementary.

### 7.5 Curved Shapes: A Conceptual Extension

The core framework handles axis-aligned shapes through independent axis parameters. Curved shapes require a conceptual extension beyond the formal framework: mutual bounds, where axes are coupled through a shared equation rather than constrained independently. This section is heuristic and suggests a direction for future development; it is not part of the formal results.

A hollow spherical shell with inner radius r₁ and outer radius r₂ satisfies r₁ ≤ √(x²+y²+z²) ≤ r₂. Conceptually, all three axes are mutually Bound — state (B,B,B) — with bounds coupled through the spherical equation. The three-region structure carries over:

```
Interior:  hollow cavity inside r₁ — genuinely sealed
Body:      shell material between r₁ and r₂ — positive thickness
Ambient:   all space outside r₂
```

Developing this extension into a complete theory — covering all surface types and connecting to manifolds with boundary — is the subject of Problem 5.

---

## 8. The Spiral Representation

The 27-state space admits a natural embedding in cylindrical coordinates (θ, h, r), each derived from a distinct property of the state.

**Angle θ — encodes dimension:**

```
θ = 90° × (number of C axes)

3D (0 C axes):  θ = 0°
2D (1 C axis):  θ = 90°
1D (2 C axes):  θ = 180°
0D (3 C axes):  θ = 270°
```

**Height h — encodes confinement level:**

```
h = t₁ + t₂ + t₃,   ranging from 0 (FFF) to 6 (CCC)
```

**Radius r — encodes state purity:**

```
r = variance of (t₁, t₂, t₃)

r = 0:    pure states (all trits equal): FFF, BBB, CCC  — on central axis
r > 0:    mixed states — displaced outward
r = max:  maximally mixed (all trits distinct): FBC and its 5 permutations
```

```
State   Dec   θ       h   r         Character
────────────────────────────────────────────────────────────
FFF     0     0°      0   0         Base of central axis, 3D
BBB     13    0°      3   0         Center of central axis, 3D, sealed
CCC     26    270°    6   0         Apex of spiral, 0D
FBC     5     90°     3   max       Maximum radius, 2D, level-balanced
────────────────────────────────────────────────────────────
```

**Properties of complementary pairs in the spiral.** Complementary pairs {s, D(s)} share equal radius r, since D maps (t₁,t₂,t₃) to (2−t₁,2−t₂,2−t₃), an affine transformation preserving variance. Heights sum to 6: h(s)+h(D(s)) = 6. Angles satisfy:

```
θ(s) + θ(D(s)) = 90° × (#{C-axes in s} + #{F-axes in s})
               = 90° × (3 − #{B-axes in s})
```

For states with no B axes: angular sum = 270°. One B axis: 180°. Two B axes: 90°. BBB (three B axes): 0°. B-axes are fixed by D and do not contribute to angular displacement between a pair.

**The three pure states on the central axis.** FFF (h=0, θ=0°), BBB (h=3, θ=0°), and CCC (h=6, θ=270°) all lie at r=0. The cyclic rotation R moves FFF→BBB→CCC along the central axis. The surrounding mixed states spiral outward and back, forming the helical structure that gives this representation its name.

**The Retracted configuration and the spiral.** The Retracted configuration (∞,∞,∞) — all axes at Config 7 — is the compactified mirror of FFF. In the extended framework it would sit at h=0, θ=0°, r=0, the same cylinder coordinates as FFF but on the "interior side" of the axis. It is invisible in the 27-state spiral but structurally present as the ∞-endpoint mirror of FFF, completing the symmetric picture of the compactified half-line.

---

## 9. Relationship to Existing Mathematics

**Cubical complexes.** The objects classified in the 27-state space — products of fundamental-state intervals and their degenerate cases — are the cells of cubical complexes as used in cubical homology and topological data analysis. The state encoding assigns a canonical label to each cell type. The boundary operator of Section 4.3 is the standard cubical boundary operator in state language: ∂ replaces B-trits with C-trits one at a time, decreasing dimension by 1.

**Ternary coding theory.** The state space {0,1,2}³ is the codeword space of a length-3 ternary code. The complement D is the all-twos complement, standard in balanced ternary arithmetic. The Hamming distance between any state and its complement is exactly 3 — every trit changes. The confinement level is the weighted Hamming distance from the all-zero codeword.

**Trinomial coefficients.** The level distribution T(n,k) — coefficients of (1+x+x²)ⁿ — are the trinomial coefficients (OEIS A027907). They satisfy a Pascal-like recurrence and appear in combinatorics, lattice path counting, and orthogonal polynomial theory. The present framework gives them a geometric interpretation: T(n,k) counts n-axis fundamental-state configurations with total constraint level k.

**Distributive lattice theory.** The coordinatewise-ordered state space is a finite distributive lattice isomorphic to the threefold product of the 3-chain. D is the unique order-reversing involution fixing BBB, situating the framework within the theory of bounded distributive lattices.

**Unification of equations and inequalities.** Free (a₁ < a₂ with a₁=0, a₂=∞) and Confined (a₁=a₂ finite) are the same parameter structure at different values. The transition from Bounded (Config 4) to Confined (Config 6) is a continuous deformation in parameter space — not a discrete categorical jump.

**The three region exchanges and S₃ symmetry.** The three pairwise exchanges of {interior, body, ambient} — body↔ambient (complement D), body↔interior (Free↔Retracted), and interior↔ambient (the composition) — form three involutions generating a group isomorphic to S₃ acting on the set of region types. The complement D is the generator currently realized within the 27-state encoding. The full S₃ action on regions connects to the representation theory of S₃ acting on three-element sets, and the complete realization requires the extended framework including Config 7. This provides a deeper algebraic foundation for the framework's symmetry structure.

---

## 10. The n-Dimensional Generalization

The framework extends uniformly to n coordinate axes within the three-fundamental-state encoding.

**State space:** {0,1,2}ⁿ, containing 3ⁿ states.

**Complement duality:** s + D(s) = 3ⁿ−1. Unique self-complementary state: all-B at (3ⁿ−1)/2.

**Dimension:** n − #{C axes}, ranging from 0 to n.

**Confinement level distribution:** Coefficients of (1+x+x²)ⁿ, symmetric about level n. All-B contributes the center extra unit.

**Sealed interior:** Unique to the all-B state. Proof extends without modification.

**Shape classes:** C(n+2,2) = (n+1)(n+2)/2 under Sₙ axis-permutation symmetry.

**Automorphism group:** Sₙ × S₃.

**Boundary operator:** Identical in structure to the cubical boundary operator in n-dimensional cubical homology.

**Trinomial level distributions:**

```
n=1:  1  1  1
n=2:  1  2  3  2  1
n=3:  1  3  6  7  6  3  1
n=4:  1  4  10  16  19  16  10  4  1
```

Each row is symmetric about its center. The center count is always odd, with the all-B state contributing the extra unit.

**The Retracted configuration in n dimensions.** In the extended 4-state framework (Problem 2), each axis can independently carry Free, Bound, Confined, or Retracted state, giving 4ⁿ states. In three dimensions: 64 states. The all-Retracted state (∞,...,∞)ⁿ is the compactified mirror of the all-Free state under body-interior exchange, and would be the unique "anti-Free" pole: interior everywhere, no body at any finite scale. The complement structure of the extended 4ⁿ-state space — and whether an analog of s+D(s)=3ⁿ−1 holds for an extended complement operation — is an open question addressed in Problem 2.

---

## 11. Open Problems

**Problem 1 (Connection Dimension Conjecture).** Provide a formal definition of connection structure and its dimension for finite subsets of homogeneous regions — specifying a map from finite subsets to geometric complexes and defining dimension via topological or Hausdorff dimension. Prove or disprove the conjecture for nonlinear Confined regions, mixed-state regions, and k > 3 generic elements. If proven in appropriate generality, this would give a direct link between the algebraic state encoding and the topological connectivity of geometric regions.

**Problem 2 (Extended state spaces: Retracted and transitional configurations).** The Retracted configuration (Config 7: a₁=a₂=∞) is the compactified mirror of Free under body-interior exchange, and the two transitional configurations (Config 2: Half-Open-Out, Config 3: Half-Open-In) lie between Free and Bound on the two paths through parameter space. Two natural extensions arise:

*(a) 4-state extension (including Retracted):* Adding Retracted as a fourth fundamental state gives 4³=64 states in three dimensions. The three pairwise region exchanges — body↔ambient (complement D), body↔interior (Free↔Retracted), and interior↔ambient (their composition) — generate a group isomorphic to S₃ acting on region types. What is the complement structure of the 64-state space? Does a duality s+D'(s) = 63 hold for some extended map D'? What is the sealed interior criterion in this space?

*(b) 5-state extension (additionally including transitional configs):* Adding all seven configurations gives a 5-state single-axis system (merging Configs 5 and 6 as Confined gives: Free, Half-Open-Out, Bound, Half-Open-In, Confined, Retracted — six types; merging Half-Confined with Confined yields five: F, (F,B), B, (B,F), C with R as sixth, or five if R is deferred) and 5³=125 states in three dimensions in the version excluding Retracted, or 6³=216 in the full picture. Does the complement structure extend? The (B,F) configuration — which has interior but no ambient — and the Retracted configuration together raise fundamental questions about how duality and sealed interior generalize.

**Problem 3 (Stage distinction formalization).** Provide a rigorous mathematical framework in which Config 5 (a degeneration path in parameter space toward the limiting equation) and Config 6 (directly defined by equation) are genuinely distinct objects. Natural settings include synthetic differential geometry, pro-objects in a category of geometric configurations, or filtered chain complexes where filtration records limiting history.

**Problem 4 (Natural metric on state space).** Is there a natural metric on the 27 states such that geometrically similar shapes are nearby, complementary pairs achieve maximum distance, and the metric is compatible with the lattice order? The Hamming metric on {0,1,2}³ is a natural candidate.

**Problem 5 (Mutual bounds and curved geometry).** Extend the framework from independent axis parameters to mutual bounds, where axes are coupled through shared equations as for spheres and other curved surfaces. Characterize which surface types arise and relate this extension to the classification of manifolds with boundary and smooth submanifolds of ℝⁿ.

**Problem 6 (Connection to Gray codes).** Is there a ternary Gray code on {0,1,2}³ — a Hamiltonian path visiting all 27 states by changing one trit by one unit at a time — that respects the geometric structure? For example, a path monotone in confinement level, or one where consecutive states are related by a natural geometric deformation.

---

## 12. Conclusion

This paper introduces a ternary encoding framework for axis-aligned geometric configurations. The parameter pair (a₁, a₂) ∈ [0,∞]² on each axis gives rise to exactly seven qualitatively distinct region configurations, organized symmetrically on the compactified half-line. Three are fundamental — Free, Bound, Confined — two are transitional between Free and Bound, one is a limiting configuration (Half-Confined), and one is the compactified mirror of Free: **Retracted (∞,∞)**, where interior takes everything and body has retreated to the point at infinity.

The 27 state triples formed from the three fundamental states carry the following structure:

**Seven axis configurations** on the compactified half-line, organized in a grid by inner and outer boundary status. The three fundamental states anchor the encoding; the four remaining configurations are addressed in Problems 2 and 3.

**Three fundamental region exchanges** — body↔ambient (complement D), body↔interior (Free↔Retracted), interior↔ambient — generating a group isomorphic to S₃ acting on the three region types. The ternary encoding captures the first exchange; the full S₃ action is the subject of Problem 2.

**Dimension** equals 3 minus the number of Confined axes, ranging from 0 to 3.

**Three natural regions** — interior, body, ambient — partition every axis completely. The interior is defined relative to the origin-based parameterization. Among all seven configurations, only Bounded (Config 4) has all three regions simultaneously with positive measure.

**Ten fundamental shape classes** under axis-permutation symmetry, providing a complete taxonomy within the three-fundamental-state encoding.

**Complement duality** s + D(s) = 26 for every state, with BBB=13 as the unique self-complementary center. The duality realizes the body↔ambient region exchange in the trit encoding.

**Sealed interior** exists if and only if all three axes are in state B — necessary and sufficient, unique to BBB=13 among all 27 states.

**Confinement level distribution** 1, 3, 6, 7, 6, 3, 1, given by trinomial coefficients of (1+x+x²)³, symmetric about level 3.

**Automorphism group** S₃ × S₃ of the labeled combinatorial state space.

**Distributive lattice structure** with coordinatewise order isomorphic to the threefold product of the 3-chain, with boundary operator connecting to cubical homology.

**Connection Dimension Conjecture** established for linear Confined and Bound cases, open for nonlinear and mixed cases.

**n-dimensional generalization** to 3ⁿ states with complement sum 3ⁿ−1, all-B self-complementary center, trinomial level distribution with coefficients of (1+x+x²)ⁿ, shape class count C(n+2,2), and automorphism group Sₙ × S₃.

The 0 and ∞ endpoints of the compactified half-line are symmetric peers. The Free configuration (a₁=0, a₂=∞) and the Retracted configuration (a₁=a₂=∞) stand in exact mirror relationship under the body-interior exchange: where Free has body everywhere, Retracted has interior everywhere. This symmetry, visible only when ∞ is treated as a genuine value rather than a limiting convention, completes the picture of region exchanges and points toward the extended framework of Problem 2 — where all three pairwise region exchanges are realized simultaneously within a single encoding.

---

*The trinomial coefficient sequence appearing in the level distribution is recorded in OEIS A027907. The framework connects to cubical homology through the boundary operator of Section 4.3, to manifolds with boundary through the mutual-bounds conceptual extension of Section 7.5, and to ternary coding theory through the Hamming structure on {0,1,2}ⁿ.*

**Acknowledgements**

The author thanks the AI language model systems Claude (Anthropic), DeepSeek, Gemini (Google), and ChatGPT (OpenAI) for assistance during various stages of this work, including research exploration, mathematical formulation, writing, review, and validation. All intellectual decisions, conceptual contributions, and responsibility for the content of this paper remain solely with the author. AI-assisted tools were used as research and writing aids throughout the development of this work.