# MSCWEA-004 — Minimax Distortion, Folding and Explicit Residuals

**Series:** Metric Space CCC Words Encoding and Applications (MSCWEA)  
**Authors:** Sizhe Tan & GPT-Obot  
**Release:** v0.1.0  
**Status:** Specification-first research; proposed architecture and algorithms, open validation  
**License:** Apache-2.0

## Abstract

A computational encoding of native CCC relationships must balance numerical efficiency, distortion control and preservation of the information from which the relationships were derived. This paper develops a minimax absolute-distance fitting objective, distinguishes folding loss from Euclidean encoding distortion, and proposes an explicit residual governance architecture. Pre-folding observations, alignments, scoring trees, supporting and opposing evidence, and versioned comparison definitions remain accessible after encoding. Maximum absolute error complements average fitting error and task-specific retrieval metrics; none alone establishes structural correctness. Signed residuals, residual fields and critical-pair constraints provide interfaces for investigation, native verification and controlled structural evolution. Analytic examples establish lower bounds arising from triangle violations and asymmetry, demonstrate competing fitting objectives, and illustrate conservative candidate localization under certified error bounds. The paper further connects residual governance to Perspective selection, incremental encoding and professional BU preservation. The mathematical ingredients are established optimization and distance geometry techniques; the proposed integration with evidence-linked structural intelligence is a research architecture requiring validation.

**Keywords:** CCC, minimax distortion, folding, explicit leftover, residual field, evidence preservation, distance geometry, Two-Phases Localization, CDE.

## 1. Research motivation

The original MSCWEA problem is to encode explicitly observed relationships among named objects into a computationally convenient Euclidean space. As developed in [MSCWEA-002](MSCWEA-002-Native-CCC-Metric-and-Relational-Spaces.md) and [MSCWEA-003](MSCWEA-003-Evidence-Linked-Euclidean-Words-Encoding.md), the resulting coordinates are computational artifacts rather than replacements for native structural knowledge.

A useful analogy is the projection of a curved geographical surface onto a flat map. A map can be operationally valuable even when exact preservation of all distances is impossible. Different projections serve different tasks, and their distortion must be understood in relation to those tasks. Unlike a geographical surface, however, a native CCC relational space need not be a metric space or a geometrical manifold at all.

MSCWEA therefore asks two complementary questions: how can distortion be controlled, and how can the information exposed or omitted by that computational transformation remain available for further intelligence development?

The objective is not to make every residual vanish. It is to distinguish avoidable computational error, unavoidable representational limitations, meaningful native disagreement and unresolved evidence.

![Folding, distortion and evidence drilldown](../figures/Fig-003-Folding-Distortion-and-Evidence-Drilldown.png)

*Figure 3. Proposed evidence-linked transformation from pre-folding observations to native scalar distances and Euclidean distances, with distinct residual records and a return path to native evidence. Conceptual architecture, not an empirical result.*

## 2. Three representation levels

Fix a comparison context $\kappa$ identifying the Perspective View, CCC definition, object versions and observation snapshot. Let $Z_{ij}$ denote the pre-folding structural observation for an observed pair of UTN objects. It may contain aligned attributes, directional comparisons, constraints, supporting and opposing evidence, missing values and intermediate scoring-tree results.

A declared folding procedure $F_\kappa$ produces a native scalar dissimilarity:

$$D_{ij}=F_\kappa(Z_{ij}).$$

An encoding $E_{\kappa,v}$ assigns coordinates $x_i\in\mathbb{R}^k$ to the objects. Its induced distance is

$$\widehat D_{ij}=\|x_i-x_j\|_2.$$

These are three different representation levels:

| Level | Representation | Principal responsibility |
|---|---|---|
| Native pre-folding | $Z_{ij}$ | Preserve structured observations and evidence |
| Native folded | $D_{ij}$ | Execute a declared comparison and folding procedure |
| Computational encoded | $\widehat D_{ij}$ | Support efficient numerical operations |

The native folded distance is authoritative for the specified comparison procedure, not necessarily for objective truth. Its definition, evidence and Perspective remain open to independent falsification.

The MVP uses finite, nonnegative symmetric scalar dissimilarities on an observed unordered pair set $\Omega$. Missing observations are not zero. Directional, signed or incompatible observations require separate treatment, not silent conversion.

## 3. Folding loss and explicit leftover

Folding reduces a richer structure to a computationally useful summary. It may be many-to-one. Consequently, a scalar distance cannot generally reconstruct the original observation.

For example, consider two aligned component dissimilarities on a common normalized scale, with equal weights:

$$F(z_1,z_2)=\tfrac12(z_1+z_2).$$

The observations $(0.1,0.9)$ and $(0.5,0.5)$ both fold to $0.5$. The first represents strongly heterogeneous component comparisons; the second represents balanced moderate differences. Their scalar equality does not imply structural equivalence.

MSCWEA uses **Explicit Leftover** to denote information not adequately represented by a selected transformation, together with its retained references and status. It can include component disagreement, unaligned attributes, excluded evidence, unresolved constraints, missing observations, alternative definitions and competing interpretations. It is not necessarily a number, and it is not a synonym for numerical error.

A folding record should identify the input observation, alignment, scoring tree, weights, normalization, aggregation rule, excluded components and reasons, and the resulting scalar. A reference to immutable or versioned source data is acceptable; duplication of all source data is not required. A broken reference is a provenance failure, not successful preservation.

Where a meaningful pre-folding scalar reference $D^{raw}_{ij}$ exists on the same scale, define

$$R^{fold}_{ij}=D^{raw}_{ij}-D_{ij},\qquad R^{enc}_{ij}=D_{ij}-\widehat D_{ij}.$$

Then

$$D^{raw}_{ij}-\widehat D_{ij}=R^{fold}_{ij}+R^{enc}_{ij}.$$

This identity is conditional on compatible scalar definitions. When the pre-folding observation is multidimensional or qualitative, the folding leftover must remain structured. Subtracting a vector, evidence set or logical expression from a scalar distance is not a valid residual definition.

## 4. Signed encoding residuals

For each observed pair, define

$$R_{ij}=D_{ij}-\widehat D_{ij}.$$

A positive residual indicates compression: the encoded distance is smaller than the native distance. A negative residual indicates stretching. Zero residual establishes equality of the two scalar distances for that pair and context only.

Residual magnitude measures a discrepancy between representations, not the truth or falsity of the native CCC. A large positive residual may motivate investigation of hidden commonality, a possible merge, or a deficient native comparison. A large negative residual may motivate investigation of hidden differences, branching or granularity refinement. Either sign can also arise solely from dimensional constraints, conflicting observations or optimization failure.

No merge or branch is authorized by residual sign alone. Independent evidence, native evaluation and a declared structural decision policy are required. The map must not be improved by arbitrarily changing the world it represents.

For an unobserved pair, an encoded distance may exist, but the measured residual is unknown. Predicted residuals or uncertainty estimates must be labeled separately.

## 5. Average distortion and minimax distortion

Let $q_{ij}>0$ be declared fitting weights for the observed pairs. A conventional weighted distance-fitting objective is

$$L_2(X)=\sum_{(i,j)\in\Omega}q_{ij}(D_{ij}-\|x_i-x_j\|_2)^2.$$

The weighted root mean square error is

$$\operatorname{WRMSE}(X)=\sqrt{L_2(X)/\sum_{\Omega}q_{ij}}.$$

Average error is useful for describing typical fit but may conceal severe individual distortions. MSCWEA therefore explicitly investigates the maximum absolute discrepancy:

$$L_\infty(X)=\max_{(i,j)\in\Omega}|D_{ij}-\|x_i-x_j\|_2|.$$

The minimax problem in a fixed dimension $k$ is

$$\epsilon_k^*=\inf_{X\in\mathbb R^{n\times k}}L_\infty(X).$$

An equivalent epigraph formulation is to minimize $\epsilon\ge0$ subject to

$$D_{ij}-\epsilon\le\|x_i-x_j\|_2\le D_{ij}+\epsilon,\quad(i,j)\in\Omega.$$

A negative lower bound is redundant. The positive lower-distance constraints are generally nonconvex; this formulation is not an ordinary linear program or a convex optimization problem in coordinates. An optimizer's feasible solution provides an upper bound on the optimum, not a global optimality certificate.

This absolute-error objective differs from multiplicative metric embedding distortion and from nonmetric MDS objectives based on monotone transformations. Absolute error is selected here because it is interpretable in the declared native distance units and can support additive localization bounds. Relative error may be useful when scales vary, but requires special handling of zero and near-zero distances.

## 6. Analytic example: unavoidable triangle distortion

Consider three objects with native dissimilarities $D_{AB}=1$, $D_{BC}=1$, and $D_{AC}=3$. These violate the triangle inequality. If all three absolute residuals are bounded by $\epsilon$, Euclidean geometry requires

$$3-\epsilon\le\widehat D_{AC}\le\widehat D_{AB}+\widehat D_{BC}\le2+2\epsilon.$$

Hence $\epsilon\ge1/3$. This bound is attainable in one dimension with $x_A=0$, $x_B=4/3$, $x_C=8/3$. The three residuals are $-1/3,-1/3,+1/3$. Thus the exact minimax value is $1/3$ for any dimension at least one.

More generally, a triangle violation of magnitude $v=D_{ik}-D_{ij}-D_{jk}>0$ implies $L_\infty\ge v/3$ whenever all three observations participate in the same symmetric fitting context. This lower bound is independent of dimension. Increasing dimension alone cannot remove a violation of the triangle inequality.

For directional observations $D_{ij}$ and $D_{ji}$ forced into one symmetric distance $s$, the triangle inequality on the real line gives

$$\max(|D_{ij}-s|,|D_{ji}-s|)\ge\tfrac12|D_{ij}-D_{ji}|.$$

This is a diagnostic lower bound, not a recommendation to collapse directionality. Separate source and target representations, directed edges or multiple planes may preserve more useful information.

## 7. Analytic example: average and worst-case trade-offs

Use the preceding triangle with weights $q_{AB}=q_{BC}=1$, $q_{AC}=4$. For any feasible embedding, write $a=\widehat D_{AB}-1$, $b=\widehat D_{BC}-1$, and $c=3-\widehat D_{AC}$. The triangle inequality implies $a+b+c\ge1$.

The weighted least-squares objective is $a^2+b^2+4c^2$. By Cauchy–Schwarz,

$$a^2+b^2+4c^2\ge\frac{(a+b+c)^2}{1+1+1/4}\ge4/9.$$

Equality is attained at $a=b=4/9$, $c=1/9$, with collinear coordinates $0,13/9,26/9$. The minimax solution from Section 6 instead has $a=b=c=1/3$.

| Objective optimized | Weighted squared error | Maximum absolute error |
|---|---:|---:|
| Weighted least squares | $4/9$ | $4/9$ |
| Unweighted minimax | $2/3$ | $1/3$ |

Both are exact analytic solutions for their respective objectives. The example demonstrates why one objective cannot substitute for another. Weighting the long edge strongly improves its fit at the expense of the other two edges. Minimax reduces the worst discrepancy but does not minimize weighted average error. Neither determines whether the native observations are justified.

## 8. Critical CCC preservation and objective governance

Some CCC relationships are operationally critical, even if they are rare. For example, a pair involved in a safety constraint, a high-value UTN identity investigation or a professional method retrieval task may require tighter error tolerance than a peripheral pair.

Let $\Omega_C\subseteq\Omega$ be the declared critical pair set, with tolerances $\tau_{ij}$. A candidate optimization is

$$\min_X L_2(X)\quad\text{subject to}\quad L_\infty(X)\le\epsilon,\quad |R_{ij}|\le\tau_{ij}\;(i,j)\in\Omega_C.$$

Infeasibility must be reported rather than concealed by silently relaxing tolerances. For example, the triangle in Section 6 cannot satisfy three tolerances of $0.2$ simultaneously. The system may increase dimension, revise the computational representation, split the plane, or request a governed tolerance change; it must not declare conformance without evidence.

A useful alternative is a Pareto comparison of weighted average error, maximum error, critical-pair error and task performance. Lexicographic optimization may prioritize critical constraints before average fit. Confidence and operational importance should be separately recorded even if both influence weights. Robust objectives may reduce sensitivity to noisy observations, but downweighted observations remain visible in residual and evidence records.

Minimax is not automatically preferable: a single erroneous observation can dominate the objective. Such observations should be investigated through evidence governance rather than discarded merely because they are difficult to fit.

## 9. Computational methods and certificates

Classical MDS provides an initialization or baseline for complete symmetric dissimilarities. For squared-distance matrix $D^{\circ2}$ and centering matrix $J=I-\mathbf1\mathbf1^T/n$, the centered Gram candidate is $B=-JD^{\circ2}J/2$. Exact Euclidean embeddability requires positive semidefiniteness; its rank determines the minimum exact dimension. Negative eigenvalues indicate incompatibility with exact Euclidean distances, subject to numerical tolerance. Truncating positive eigencomponents optimizes a Gram approximation criterion, not generally the absolute-distance minimax objective.

For a fixed candidate tolerance $\epsilon$, a centered Gram formulation can impose

$$\max(0,D_{ij}-\epsilon)^2\le G_{ii}+G_{jj}-2G_{ij}\le(D_{ij}+\epsilon)^2,$$

with $G\succeq0$, $G\mathbf1=0$ and $\operatorname{rank}(G)\le k$. Without the rank constraint, feasibility is a semidefinite problem for fixed tolerance. Bisection over tolerance can investigate the relaxed optimum. The relaxed optimum is a lower bound for the fixed-dimensional problem; numerical solver status alone is not a rigorous certificate. If a verified feasible Gram matrix has rank at most $k$, its factorization yields a feasible coordinate solution.

For the MVP, use classical MDS initialization, weighted stress optimization, and a constrained numerical minimax solver with multiple initializations. Compare feasible objective values with analytic or relaxed lower bounds where available. Record the optimizer, stopping conditions, numerical tolerance, seed, dimensionality and constraint violations. A local optimum must not be labeled a proven global optimum.

## 10. Residual fields and evidence-linked graph operations

A residual field is a versioned graph of observed pair discrepancies, not necessarily a continuous spatial field. Nodes identify UTN objects; edges reference native observations, encoded distances, signed residuals and their provenance.

Useful diagnostic summaries include per-object maximum absolute residual, weighted incident RMS residual, signed compression and stretching counts, and residual concentration within or between closures. Normalize or stratify summaries by observation coverage to avoid interpreting a densely observed node as intrinsically more problematic. Signed averages alone are insufficient because positive and negative errors can cancel.

A drilldown operation should resolve an edge to its native CCC definition, Perspective, pre-folding observations, alignment, scoring tree and supporting and opposing evidence. A user may then inspect which component, constraint or assumption produced the native distance. The reverse interface resolves a computational artifact to source records; it is not an inverse mathematical map capable of reconstructing lost information from coordinates alone.

Residual patterns are investigation signals. A localized concentration may suggest an immature object definition; cross-closure residuals may suggest incompatible folding or Perspective; widespread distortion may indicate insufficient dimension or a failed optimization. These are competing hypotheses, not automatic diagnoses. [MSCWEA-007](MSCWEA-007-Encoding-Residual-Driven-Structural-Evolution.md) develops the proposed evolution operators.

## 11. Conservative Two-Phases Localization

Suppose a valid bound $|D_{qi}-\widehat D_{qi}|\le\epsilon_i$ is available for a query object $q$ and candidate $i$, under the same native comparison context. Then

$$\max(0,\widehat D_{qi}-\epsilon_i)\le D_{qi}\le\widehat D_{qi}+\epsilon_i.$$

For a native threshold $T$, a candidate can be safely excluded only if its lower bound exceeds $T$. With a uniform bound $\epsilon$, exact vector radius retrieval at $T+\epsilon$ includes every candidate satisfying $D_{qi}\le T$. Native verification resolves the resulting superset. Approximate vector retrieval introduces an additional omission risk and does not inherit this guarantee automatically.

For example, with $T=0.40$ and certified $\epsilon=0.08$, the vector radius is $0.48$. A candidate at encoded distance $0.46$ must be retained; its native distance could be $0.38$. A candidate at $0.50$ can be excluded under the stated assumptions.

For top-$K$ retrieval, an adaptive branch-and-bound procedure may exclude remaining candidates only when their lower bounds exceed the current $K$th verified native distance, with explicit tie handling. A fixed vector top-$K$ list is not guaranteed to contain the native top-$K$.

Observed training maximum error is not a certificate for held-out pairs, new words, changed Perspectives or approximate index omissions. When no valid bound exists, use empirical recall evaluation, conservative candidate expansion and native fallback. [MSCWEA-006](MSCWEA-006-Euclidean-Assisted-Two-Phases-Localization.md) specifies the operational research direction.

## 12. Residual governance, Perspective and controlled evolution

Residual records must distinguish native observation conflict, structured folding leftover, numerical encoding error, held-out prediction error and cross-Perspective differential. The latter is meaningful as a numerical difference only when the compared definitions and scales are compatible. Otherwise compare neighborhoods, rankings or structured evidence without inventing a shared scalar scale.

A proposed governance loop is:

```text
Detect discrepancy
  -> Localize affected observations, objects and dependencies
  -> Investigate native evidence and computational alternatives
  -> Propose a typed Delta (native, folding, Perspective or encoding)
  -> Evaluate supporting and opposing evidence and task regressions
  -> Accept, reject, defer or branch under the declared policy
  -> Version the affected artifacts and retain rollback references
  -> Re-evaluate residuals and independent task outcomes
```

CDE governs structural changes; numerical fitting alone cannot authorize them. A lower residual after changing a native definition is not proof of improvement, because the target itself changed. Evaluate against independent evidence and fixed reference tasks where meaningful. Record rejected proposals and unresolved alternatives.

Perspective rollback restores the relevant definition and policy versions; computational rollback restores compatible encoding and index artifacts. Downstream structural changes require dependency-aware revalidation rather than automatic reversal. Historical residuals must remain associated with their original snapshots.

## 13. Incremental encoding and professional intelligence preservation

A growing Encoding BU may receive new observations or objects through Base–Guest Distillation. The first question is whether the new information can be incorporated without degrading established professional relationships.

Let $X_A$ be the base encoding and $\Omega_A^C$ its protected pair set. An incremental candidate may minimize new-observation loss subject to base critical-pair tolerances, regression tests and an optional coordinate-stability constraint. Coordinate comparisons require a fixed frame or alignment to remove irrelevant translations, rotations and reflections. Pairwise distance preservation does not require absolute coordinate preservation unless an operational interface depends on it.

Fixed-base insertion is a low-cost candidate when compatible anchors exist. Local re-encoding may be required when new relationships cannot be accommodated. A separate professional plane or BU may be preferable when persistent long-tail residuals indicate a distinct task or Perspective. Global reconstruction remains available when local strategies accumulate unacceptable error.

The proposed principle is incremental by default, reconstruction by evidence. It is not a claim that incremental optimization always outperforms a full rebuild. Compare both under equal accuracy requirements and total lifecycle cost, including index maintenance and validation.

## 14. Proposed bottom-up validation

The initial experiment should be reproducible on a CPU with small synthetic datasets and explicit observation masks. No empirical result is reported in this release.

| Experiment | Control and measurement |
|---|---|
| Exact Euclidean control | Generate distances from known coordinates; verify near-zero residual within numerical tolerance at sufficient dimension |
| Triangle incompatibility | Reproduce the analytic $1/3$ minimax optimum and compare solver gap |
| Weighted objective conflict | Reproduce Section 7 and compare WRMSE and worst error |
| Folding collision | Preserve and resolve both component records despite identical scalar folds |
| Sparse observations | Hold out pairs; report training and held-out error separately |
| Critical-pair constraints | Test feasible and infeasible tolerances; verify explicit failure status |
| Localization | Compare exhaustive native search, vector radius retrieval and approximate retrieval at matched recall |
| Incremental growth | Compare fixed-base, local and full re-encoding on protected-pair error, task recall and total cost |
| Residual investigation | Plant known native defects and pure embedding defects; measure diagnostic discrimination and false structural proposals |

Record dataset generation, seed, split, weights, dimension, objective, solver settings, hardware and runtime. Report maximum, median, high quantiles and weighted RMS error, critical-pair violations, observation coverage, retrieval recall and evidence-resolution success. Separate fitting, index construction, query, native verification and update costs. Repeat stochastic experiments and report variability rather than selecting only favorable runs.

The hypothesis is weakened if minimax protection yields unacceptable task degradation, if residual fields cannot discriminate native defects from encoding limitations, or if evidence preservation imposes costs that overwhelm the intended operational benefit. Negative outcomes are research results and should be archived.

## 15. Conclusion and research boundaries

Minimax absolute-distance fitting provides a transparent worst-case objective for observed compatible CCC distances. It does not guarantee exact embeddability, global optimality, generalization or native correctness. Folding loss and encoding distortion are distinct; a structured leftover cannot always be reduced to a scalar residual. Evidence-linked records make both transformations inspectable and support independent verification.

The proposed MSCWEA contribution is to connect these mathematical and information-governance principles to operational localization, Perspective learning, professional intelligence preservation and controlled structural evolution. Large residuals are potential intelligence sources, not self-validating structural decisions. The analytic examples establish limited mathematical facts; the proposed architecture and performance hypotheses remain open to experimental falsification.

**Minimize distortion where possible. Preserve what cannot be represented. Investigate what the residual reveals. Never confuse a better map with a better world.**

## Related reading and research interfaces

- [MSCWEA-002 — Native CCC Metric and Relational Spaces](MSCWEA-002-Native-CCC-Metric-and-Relational-Spaces.md)
- [MSCWEA-003 — Evidence-Linked Euclidean Words Encoding](MSCWEA-003-Evidence-Linked-Euclidean-Words-Encoding.md)
- [MSCWEA-005 — Visualization and Evidence-Linked Graph Operations](MSCWEA-005-Visualization-and-Evidence-Linked-Graph-Operations.md)
- [MSCWEA-006 — Euclidean-Assisted Two-Phases Localization](MSCWEA-006-Euclidean-Assisted-Two-Phases-Localization.md)
- [MSCWEA-007 — Encoding Residual-Driven Structural Evolution](MSCWEA-007-Encoding-Residual-Driven-Structural-Evolution.md)
- [SPEC-002 — Euclidean Encoding and Distortion Contract](../specs/SPEC-002-Euclidean-Encoding-and-Distortion-Contract.md)
- [SPEC-005 — Residual Localization and CDE Operators](../specs/SPEC-005-Residual-Localization-and-CDE-Operators.md)
- [EX-002 — Minimax Distortion and Evidence Drilldown Lab](../examples/EX-002-Minimax-Distortion-and-Evidence-Drilldown-Lab.md)
- [Falsification and Negative Results](../research/FALSIFICATION-AND-NEGATIVE-RESULTS.md)

Preliminary mathematical background (not a completed literature review):

- Borg, I., and Groenen, P. J. F. (2005). *Modern Multidimensional Scaling: Theory and Applications*, second edition. Springer.
- Schoenberg, I. J. (1935). Remarks to Maurice Fréchet's article “Sur la définition axiomatique d'une classe d'espaces distanciés vectoriellement applicable sur l'espace de Hilbert.” *Annals of Mathematics*, 36, 724–732.
- Boyd, S., and Vandenberghe, L. (2004). *Convex Optimization*. Cambridge University Press.

---

*MSCWEA v0.1.0 — Encode for computation. Preserve for understanding. Distill for growth. Evolve without losing diversity.*
