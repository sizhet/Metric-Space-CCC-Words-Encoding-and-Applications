# MSCWEA-007 — Encoding Residual-Driven Structural Evolution

**Metric Space CCC Words Encoding and Applications (MSCWEA)**  
**Authors:** Sizhe Tan & GPT-Obot  
**Release:** v0.1.0  
**Status:** Proposed research architecture and analytical examples; runtime validation pending  
**License:** Apache-2.0

## Abstract

Euclidean encoding of native CCC relationships creates a computationally efficient representation, but generally cannot preserve every native relationship exactly. Conventional embedding optimization treats discrepancies primarily as errors to reduce. MSCWEA proposes a complementary use: retain, localize, and investigate encoding residuals as potential sources of structural intelligence. A discrepancy may expose insufficient embedding capacity, inconsistent observations, immature concept definitions, missing evidence, inappropriate folding, or a mixture of incompatible perspectives. It may consequently initiate a controlled investigation into merging, branching, refinement, evidence acquisition, or changes to the encoding itself. This paper develops Encoding Residual-Driven Structural Evolution (ERDSE), an evidence-linked architecture connecting residual fields, native CCC verification, Two-Ways CCC, and Constrained Delta Evolution (CDE). The central principle is that residuals authorize investigation, not structural modification. Analytical examples and a falsifiable bottom-up validation program distinguish useful structural discoveries from artifacts of representation and optimization.

**Keywords:** CCC, encoding residual, structural evolution, UTN, residual localization, Two-Ways CCC, CDE, merge, branching, perspective, method learning.

## 1. Research positioning

The preceding papers establish native CCC relational spaces, evidence-linked Euclidean encoding, minimax distortion, graph operations, and two-phases localization. This paper asks what can be learned from the relationships that an encoding fails to preserve.

A map can be useful without being exact. Its failures may reveal limitations of the map, but they may also direct attention toward poorly understood properties of the mapped objects. The distinction is fundamental: improving a map is not necessarily improving the world represented by it.

ERDSE is a proposed research architecture, not a claim that embedding residuals reliably identify conceptual errors. Its novelty target is the integration of residual diagnosis with explicit native evidence, perspective governance, and reversible structural evolution, rather than a new mathematical embedding algorithm.

![Proposed encoding residual-driven structural evolution architecture](../figures/Fig-005-Encoding-Residual-Driven-Structural-Evolution.png)

*Figure 5. Residual detection, localization, candidate evolution, native verification, and controlled re-encoding. The feedback loop is a proposed architecture, not an experimentally established result.*

## 2. Native observations and signed residuals

Let $W$ be a set of UTN-identified objects or words, $p$ a versioned perspective, and $\Omega_p$ the set of observed pairs under that perspective. For the initial symmetric scalar MVP, let

$$D_{ij}^{(p)} = d_{CCC}(w_i,w_j\mid p),\qquad \widehat D_{ij}^{(p)}=\|x_i^{(p)}-x_j^{(p)}\|_2.$$

Define the signed encoding residual as

$$r_{ij}^{(p)}=D_{ij}^{(p)}-\widehat D_{ij}^{(p)}.$$

Positive residuals indicate compression: the encoded distance is smaller than the native folded distance. Negative residuals indicate stretching. The magnitude measures absolute discrepancy in the chosen distance units, not the probability that a native relationship is wrong.

Each residual must reference the native observation, CCC definition, alignment, scoring tree, pre-folding evidence, perspective version, encoding version, and optimization configuration. Unknown distances remain unknown; missing observations are not zero distances.

If a pre-folding scalar $D_{raw}$ exists on the same scale, the total discrepancy decomposes as

$$D_{raw}-\widehat D=(D_{raw}-D)+(D-\widehat D).$$

The first term is folding residual and the second encoding residual. If pre-folding information is a vector, tree, or heterogeneous evidence collection, retain it as structured explicit leftover instead of manufacturing a scalar subtraction. This distinction follows [MSCWEA-004](MSCWEA-004-Minimax-Distortion-Folding-and-Explicit-Residuals.md).

## 3. Residuals as calling signals

A residual becomes an intelligence resource when it generates a useful, testable question. It does not become evidence merely because it is large.

| Observation | Candidate investigation | Competing explanation |
|---|---|---|
| Strong compression | Hidden commonality; merge investigation | Low dimension; crowded embedding; underestimated weights |
| Strong stretching | Hidden distinction; branch investigation | Incompatible neighboring constraints; optimization failure |
| Mixed signs around one object | Definition or alignment review | Poorly located anchor; sparse observations |
| Persistent cross-closure residuals | Bridge or perspective investigation | Different scales or insufficient cross-closure data |
| Widespread distortion | Encoding or perspective redesign | Non-Euclidean native geometry |

The sign is a directional clue, not an operator selection rule. Compression can occur between genuinely distinct concepts; stretching can occur between genuinely equivalent concepts. Neither justifies automatic merging or splitting.

A calling signal should carry a question, competing hypotheses, the evidence required to distinguish them, and an investigation budget. A low-confidence but consequential relationship may deserve investigation even if its residual is small.

## 4. Pairwise CCC and collective relational evidence

A pair may have a direct native distance that differs from the relationship suggested by its broader neighborhood. Let $L$ be a shared set of observed landmarks, with nonnegative weights $a_k$ summing to one. Define a relational-profile discrepancy:

$$d_{profile}(i,j)=\sqrt{\sum_{k\in L}a_k(D_{ik}-D_{jk})^2}.$$

This is a separate candidate CCC perspective, not a replacement for the direct CCC. Comparisons require compatible definitions, units, and landmark coverage. Missing landmark distances must be explicitly handled, and the coverage used for each comparison must be reported.

For example, two objects may be directly distant but have similar functional relationships to several shared tools. This can motivate a search for a common functional abstraction without establishing identity. Conversely, objects with similar names may have substantially different operational relationships.

Even for a true metric, two distant objects can have identical distances to an insufficient landmark set. In a metric space, the reverse triangle inequality gives $|D_{ik}-D_{jk}|\le D_{ij}$, so small profile discrepancy alone supplies no useful upper bound on direct distance. Landmark selection and independent evidence remain essential.

The distinction between direct and collective relational evidence opens a research path toward Collective CCC, including higher-order structural patterns and method transfer. It should not be conflated with the statistical dependence of residuals produced by a shared embedding objective.

## 5. Residual fields and localization

A residual field is a versioned collection of observed pair discrepancies and their structural associations. It can be represented as a signed weighted graph over UTN objects, with links to native evidence. It is not necessarily a continuous physical field.

For object $i$, define an incident residual magnitude over observed neighbors $N_i$:

$$s_i=\sqrt{\frac{\sum_{j\in N_i}q_{ij}r_{ij}^2}{\sum_{j\in N_i}q_{ij}}},$$

where $q_{ij}\ge0$ are declared diagnostic weights and the denominator must be positive. Also report observed degree, signed mean, maximum absolute residual, and coverage. A node with no observations has an undefined score, not a zero score.

For closures $A$ and $B$, aggregate residuals over explicitly observed cross-closure pairs. For overlapping closures, declare whether shared members and duplicate pairs are included. Preserve internal distributions and extreme observations rather than relying on a mean alone.

Candidate localization patterns include:

- Single-center radiation: inspect a shared object definition, anchor, or evidence source.
- Local concentration: inspect a neighborhood, closure, or shared scoring subtree.
- Cross-closure concentration: inspect bridge definitions and perspective compatibility.
- Global distortion: inspect dimensionality, objective, optimization, or native geometry.
- Temporal concentration: inspect changed observations, perspective versions, and encoding drift.

These patterns are hypotheses about causes. Residuals sharing an object or constraint are correlated; counting them as independent corroboration can inflate confidence. Evidence lineage must be inspected before aggregation.

## 6. Differential diagnosis before structural evolution

ERDSE separates at least five candidate sources of discrepancy.

| Source | Diagnostic action |
|---|---|
| Encoding capacity or optimization | Increase dimension, restart optimization, compare objectives and baselines |
| Observation quality | Inspect measurement provenance, uncertainty, missingness, and repeated evidence |
| Native structural definition | Inspect UTN identity, CCC alignment, scoring trees, and counterexamples |
| Folding policy | Revisit retained pre-folding components and explicit leftover |
| Perspective selection or mixture | Compare compatible alternative perspectives and task outcomes |

A practical investigation begins with inexpensive checks, then escalates according to risk and information value. Compare multiple seeds and dimensions; use a suitable exact or relaxed lower bound when available; inspect whether the residual persists across plausible encoding methods. Persistent residuals may still reflect irreducible non-Euclidean geometry rather than defective knowledge.

A useful diagnosis may be that the native structure is correct and the computational plane should be changed. The architecture must preserve this outcome as a first-class result.

## 7. Structural evolution operators

ERDSE proposes the following operator family. All operators produce candidate deltas; none is automatically authorized by residual magnitude.

| Operator | Intended change | Required validation |
|---|---|---|
| Merge | Consolidate redundant UTN identities or compatible structures | Identity criteria, opposing evidence, dependency impact |
| Branch | Separate materially different meanings, functions, or contexts | Distinguishing evidence, membership and migration rules |
| Refine | Improve granularity, definition, or alignment | Task relevance and regression tests |
| Reweight | Change declared scoring priorities | Perspective authority, sensitivity and independent task evidence |
| Relink | Add, remove, or revise native relationships | Provenance, relationship validity, downstream impact |
| Acquire Evidence | Obtain missing observations or counterexamples | Acquisition quality and lineage |
| Plane Split | Maintain separate perspective or computational spaces | Meaningful difference and comparative task performance |
| Encoding Adjustment | Change dimension, objective, or coordinates | Distortion, recall, stability and computational cost |

Object branching, CCC-definition branching, and encoding-plane branching are different operations. A new computational plane does not necessarily require a new UTN identity. Similarly, a UTN merge does not authorize erasing historical observations or aliases.

For a merge candidate, preserve both original identities and mappings until compatibility is validated. For a branch candidate, preserve the parent, explicitly assign or defer affected observations, and avoid duplicating evidence as if it were independent.

## 8. Two-Ways CCC and CDE governance

The proposed evolution loop is:

```text
Native observations + versioned encoding
    -> Residual detection and field construction
    -> Localization and competing causal hypotheses
    -> Candidate operator and bounded Delta
    -> Supporting and opposing CCC investigation
    -> Independent validation and regression checks
    -> Accept / reject / defer / branch
    -> Re-encode affected scope and monitor
    -> Retain residuals, evidence and decision history
```

Two-Ways CCC is used here as a governance principle: actively investigate both support for a candidate change and evidence against it. Its concrete implementation must follow the applicable native CCC specifications; this paper does not redefine the established CCC or Subject-SOS interfaces.

Let $S_v$ be a versioned native state and $\Delta$ a proposed structural change. A candidate state is $S'=S_v\oplus\Delta$. Commit requires conformance to structural constraints, independent evidence or task validation, and preservation of declared critical capabilities. Reduced embedding loss may be a secondary benefit but is not sufficient authorization.

For example, a proposal to merge two concepts solely because their vectors are close must be rejected or deferred. A proposal supported by independent identity evidence may be accepted even if its embedding residual increases.

CDE records the candidate state, dependency scope, validation results, commit authority, and rollback plan. If subsequent monitoring reveals harm, restore the relevant version or apply a validated compensating delta. Downstream changes supported by independent evidence require revalidation rather than automatic deletion.

## 9. Analytical example: unavoidable residual is not a native error

Consider three objects $A,B,C$ with native distances $D_{AB}=1$, $D_{BC}=1$, and $D_{AC}=5$. These are symmetric dissimilarities, not a metric, because the triangle inequality fails.

If all three encoded distances have absolute error at most $\epsilon$, then

$$5-\epsilon\le \widehat D_{AC}\le \widehat D_{AB}+\widehat D_{BC}\le2+2\epsilon.$$

Thus $\epsilon\ge1$. This bound is attained in one dimension by $x_A=0$, $x_B=2$, and $x_C=4$. The residuals are $r_{AB}=-1$, $r_{BC}=-1$, and $r_{AC}=1$.

The positive residual on $AC$ might trigger a merge investigation and the negative residuals might trigger branch investigations. But the geometry alone establishes neither. The native dissimilarities could be valid context-dependent evaluations, and the residuals could be entirely attributable to incompatible Euclidean constraints.

The correct outcome may be to retain all native observations and explicitly record the unavoidable distortion. This is a negative-control case for any residual-driven evolution system.

## 10. Analytical example: competing relational explanations

Suppose two UTN objects have direct native dissimilarity $0.8$ on a declared normalized scale. Their observed distances to three shared landmarks are $(0.2,0.5,0.7)$ and $(0.2,0.5,0.7)$. The equal-weight profile discrepancy is zero.

This does not establish equivalence. Candidate explanations include shared functionality, inadequate landmarks, incompatible direct and profile perspectives, or an erroneous direct observation. The next step is to acquire discriminating observations, inspect native scoring trees, and test an independent task that requires distinguishing the objects.

If both objects perform the same role but have distinct identities, a shared functional closure may be appropriate while preserving both UTNs. If independent evidence establishes duplicate identity, a reversible merge may be appropriate. If additional landmarks distinguish them, retain the difference and improve the profile method.

The numbers are constructed examples, not measured data. They demonstrate why a residual-driven system needs multiple candidate operators and an explicit no-change disposition.

## 11. Perspective and incremental evolution

Residuals are conditioned on the perspective, observation version, and encoding configuration. A difference between two perspectives is not automatically an encoding error. Direct numerical comparisons require compatible scales and definitions; otherwise compare neighborhoods, ranks, or task-specific outcomes.

When a new observation arrives, the preferred engineering policy is to reuse valid native observations and test fixed-base insertion or local re-encoding before global reconstruction. This is a candidate cost-saving policy, not a guarantee of local coordinate effects. A globally coupled embedding can require widespread changes after a small native delta.

Monitor critical native relationships, candidate recall, and coordinate stability after alignment. Rigid rotations and translations must not be mistaken for structural drift. Persistent residuals may justify a new perspective, a specialized BU, or a global re-encoding. The decision should be driven by evidence and measured trade-offs, not by an unconditional preference for incremental updates.

See [MSCWEA-009](MSCWEA-009-Perspective-Governed-Encoding-and-Learning.md) and [MSCWEA-013](MSCWEA-013-Incremental-Encoding-Long-Tail-and-Intelligence-Preservation.md).

## 12. Residual-driven method learning and active calling

The architecture can learn not only which objects need investigation, but which diagnostic paths are effective. Record the residual pattern, proposed cause, selected investigation, evidence acquired, operator, outcome, cost, and remaining uncertainty.

A reusable method may take the form: when a residual cluster persists across seeds but disappears under a compatible higher-dimensional encoding, investigate capacity before changing native concepts. Another method may recommend acquiring a discriminating landmark when direct and profile CCC disagree.

These are candidate conditional methods, not universal rules. Their scope, failure cases, and validation history should accompany any relay to another BU. The method-learning objective is to improve investigation yield under a fixed budget, not simply to maximize the number of structural changes.

An active calling policy may prioritize observations by estimated information value, task criticality, uncertainty, and acquisition cost. Such estimates require calibration. Preserve some exploration capacity to avoid overlooking low-residual errors and reinforcing the current perspective.

This connects ERDSE to the broader MET, DGML-IFL, and MES-SI research directions: method transfer, iterative falsification and localization, and selective calling across organizational planes.

## 13. Candidate implementation contract

```text
ResidualInvestigationRecord
  investigation_id
  native_snapshot_id
  perspective_version
  encoding_version
  observed_pair_ids
  signed_residuals_and_coverage
  diagnostic_method_version
  candidate_causes
  supporting_evidence_refs
  opposing_evidence_refs
  candidate_operator_and_delta_ref
  independent_validation_ref
  preservation_gate_results
  decision: accept | reject | defer | no_change | branch
  cost_and_dependency_scope
  rollback_reference
  remaining_uncertainty
```

The record is a proposed logical schema, not an implemented API. Derived residuals must be recomputable from referenced versions. Evidence references must distinguish independent sources from repeated or distilled copies. A rejected proposal remains available for method learning without becoming an operational native assertion.

A minimal implementation can compute residuals from a small distance matrix, display the highest-priority observed pairs, attach evidence references, and record manually reviewed candidate deltas. Automated operator proposal and autonomous commit are outside the first MVP.

## 14. Bottom-up validation and falsification

Use controlled synthetic datasets before real-world UTN or humanistic applications. Establish independent ground truth for planted defects and retain clean controls. Compare equal investigation budgets and report both successful discoveries and harmful proposals.

| Experiment | Design and measurement |
|---|---|
| E1: Geometry control | Clean non-Euclidean dissimilarities; measure false native-change proposals |
| E2: Planted observation defects | Corrupt selected distances; compare localization precision and recall against random and uncertainty-based inspection |
| E3: Definition defects | Plant duplicate identities and mixed concepts with independent labels; measure merge/branch discovery and false positives |
| E4: Perspective mixture | Mix incompatible but individually valid views; test whether diagnosis preserves meaningful differences |
| E5: Capacity and optimizer | Vary dimension, initialization, and objective; distinguish unstable artifacts from persistent discrepancies |
| E6: Controlled evolution | Compare ungated residual minimization with evidence-gated CDE; measure native task performance and rollback success |
| E7: Active acquisition | Compare residual-driven, random, and uncertainty-driven calling at equal observation budgets |
| E8: Incremental growth | Introduce new observations and words; compare local update, plane branching, and full reconstruction costs and preservation |

Report distortion (mean and maximum), native task accuracy, candidate recall, diagnostic precision and recall, false-change rate, investigation cost, critical relationship preservation, and rollback integrity. Report uncertainty across repeated seeds where applicable. Separate embedding training observations from held-out native observations and independent task evidence to avoid circular evaluation.

The principal hypothesis is that evidence-linked residual investigation improves useful structural discovery per unit cost relative to appropriate baselines, without increasing harmful native changes beyond a predefined tolerance. It is weakened or falsified in a tested scope if residual ranking provides no incremental discovery value, if diagnostic gates cannot distinguish geometric artifacts from structural defects, or if investigation costs exceed the benefits. A result that residuals help only with encoding repair is still informative and must be reported.

No experiments are claimed to have been executed in this release.

## 15. Conclusion and research relay

ERDSE treats encoding as both a computational instrument and a potential instrument of inquiry. Its value does not depend on every residual being reducible or every discrepancy yielding a structural discovery. The architecture instead preserves discrepancies, asks what caused them, and allows independently validated changes to improve native structures, computational representations, perspectives, or investigation methods.

The central research boundary is the separation between map optimization and native intelligence evolution. A better fit is not proof of a better concept system. A persistent mismatch is not proof of a defective native observation. The capacity to distinguish these cases is itself a candidate intelligence capability.

**Detect the residual. Localize its source. Investigate both directions. Validate the Delta. Preserve what remains unresolved.**

### Repository navigation

- Previous: [MSCWEA-006 — Euclidean-Assisted Two-Phases Localization](MSCWEA-006-Euclidean-Assisted-Two-Phases-Localization.md)
- Next: [MSCWEA-008 — Recursive Multi-Closure Structural Intelligence](MSCWEA-008-Recursive-Multi-Closure-Structural-Intelligence.md)
- Specification: [SPEC-005 — Residual Localization and CDE Operators](../specs/SPEC-005-Residual-Localization-and-CDE-Operators.md)
- Laboratory: [EX-003 — UTN Merge and Branch Investigation Lab](../examples/EX-003-UTN-Merge-and-Branch-Investigation-Lab.md)
- Research: [Testable Hypotheses](../research/TESTABLE-HYPOTHESES.md), [Falsification and Negative Results](../research/FALSIFICATION-AND-NEGATIVE-RESULTS.md)

### Preliminary related-work entry points

- Kruskal, J. B. (1964). Multidimensional scaling by optimizing goodness of fit to a nonmetric hypothesis. *Psychometrika*, 29, 1–27.
- Borg, I., & Groenen, P. J. F. (2005). *Modern Multidimensional Scaling: Theory and Applications*, 2nd ed. Springer.
- Settles, B. (2009). *Active Learning Literature Survey*. University of Wisconsin–Madison, Computer Sciences Technical Report 1648.

These are preliminary mathematical and methodological reference points, not a comprehensive literature review or evidence validating ERDSE. Repository cross-references target planned v0.1.0 assets and may not resolve until the release is assembled.
