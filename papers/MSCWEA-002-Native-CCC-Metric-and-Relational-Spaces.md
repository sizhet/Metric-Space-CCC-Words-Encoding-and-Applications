# MSCWEA-002 — Native CCC Metric and Relational Spaces

**Series:** Metric Space CCC Words Encoding and Applications (MSCWEA)  
**Authors:** Sizhe Tan & GPT-Obot  
**Release:** v0.1.0  
**Status:** Specification-first research; proposed framework, open validation  
**License:** Apache-2.0

## Abstract

This paper establishes the native structural and mathematical foundation of MSCWEA. Rather than beginning with vector coordinates, it begins with named objects, explicit CCC relationships, perspective-dependent comparison procedures, alignment structures, scoring trees, and supporting and opposing evidence. A native CCC relational space may satisfy the axioms of a metric space, but metricity is a property to be established rather than assumed. We distinguish raw observations, native folded distances, and computationally encoded distances; define the conditions under which they can be compared; and introduce an evidence-linked observation model suitable for sparse, incremental, multi-perspective computation. The native plane remains the reference for structural verification, while Euclidean encoding provides a computational surrogate. Disagreement between the two planes is retained as an explicit residual and a potential source of structural discovery, not automatically interpreted as a defect in native knowledge. This foundation supports visualization, Two-Phases Localization, reversible cross-BU integration, and growing structural intelligence.

**Keywords:** CCC, UTN, metric space, relational space, perspective, evidence, scoring tree, folding, residual, structural intelligence.

## 1. Motivation and scope

The success of language-model embeddings motivates a method-transfer question: can explicitly organized CCC relationships acquire some of the computational advantages of vector representations without surrendering their structural meaning?

The proposed starting point is a collection of named concepts or objects and observations of their pairwise relationships. Unlike embeddings learned primarily through predictive training objectives, these observations can be explicitly associated with comparison procedures, evidence, and perspectives. This distinction is architectural, not a claim that learned embeddings lack meaningful relational information.

The purpose of the native plane is to preserve what the comparison actually means. The purpose of the Euclidean plane is to make selected comparisons computationally accessible. Neither purpose should silently replace the other.

![Native CCC relationships and Euclidean encoding](../figures/Fig-002-Native-CCC-to-Euclidean-Encoding.png)

*Figure 2. Proposed relationship between the native structural plane and the Euclidean computational plane. The encoded representation is derived from native observations; evidence and residuals remain accessible. The figure is conceptual, not an experimental result.*

## 2. Words as references to structural objects

Let W = {w₁, …, wₙ} denote a finite set of word identifiers. A word in this paper is not necessarily a lexical token. It may identify a concept, physical object, method, rule, closure, or Brain Unit (BU).

UTN (Universal Type and Name) provides the organizing reference for these objects. A display name is not sufficient to establish identity. Homonyms may denote distinct objects; synonyms may denote the same object or merely related objects. Identity resolution, equivalence, and similarity must therefore remain distinct operations.

A comparison endpoint should identify an object and its applicable definition version. A change in definition may change the comparison even if the displayed word remains unchanged. Historical observations must remain resolvable to their original definitions.

The proposed architecture does not replace existing UTN or Subject-SOS specifications. It consumes their references and requires compatibility with their applicable versions.

## 3. Native CCC relationships

Let p denote a Perspective View, c a CCC definition, and t a versioned observation context. A native comparison may be expressed as

$$r_{ij}^{(p,c,t)}=C_{p,c,t}(w_i,w_j).$$

The result r may be a scalar, a vector of component scores, a structured alignment, or an evidence-bearing relation. It is not necessarily a distance.

A distance-producing folding procedure F, when defined, yields

$$D_{ij}^{(p,c,t)}=F_{p,c,t}(r_{ij}^{(p,c,t)}).$$

The definition must declare orientation, units or scale, admissible values, missing-data policy, and interpretation. A similarity score cannot be treated as a distance merely by renaming it. A transformation such as D = 1 − s is appropriate only when the similarity scale and semantics support it; even then, metric axioms require separate examination.

The collection of observed comparisons is denoted by Ω. Unobserved pairs are unknown, not zero-distance pairs. Multiple observations of one pair may coexist under different perspectives, contexts, or evidence versions.

## 4. Metric spaces and general relational spaces

A mathematical metric d on W satisfies, for all a, b, c in W:

1. Non-negativity: d(a,b) ≥ 0.
2. Identity of indiscernibles: d(a,b) = 0 if and only if a = b.
3. Symmetry: d(a,b) = d(b,a).
4. Triangle inequality: d(a,c) ≤ d(a,b) + d(b,c).

These are established mathematical conditions. Whether a particular CCC satisfies them is an empirical and definitional question.

| Native relation type | Relevant property | Candidate treatment |
|---|---|---|
| Metric | All four axioms hold | Metric embedding or distance-based search |
| Pseudometric | Distinct objects may have zero distance | Preserve identity; investigate equivalence classes |
| Symmetric dissimilarity | Triangle inequality may fail | Approximate embedding with explicit residuals |
| Directed dissimilarity | Direction may matter | Directed graph or source/target representations |
| Signed or typed relation | Sign or relation type carries meaning | Typed edges or separate computational planes |
| Structured comparison | No canonical scalar distance | Preserve structure; define task-specific folding |

The term *native CCC relational space* covers all these cases. The term *metric space* is reserved for a declared and justified metric domain. For a sparse observation set, passing tests on observed triples does not establish metricity over all unobserved pairs.

Zero distance under one CCC does not authorize UTN identity merging. For example, two different methods may be equivalent with respect to a particular output contract while differing in resource consumption or failure behavior.

## 5. Metricity is not Euclidean embeddability

Even a valid finite metric need not admit an exact Euclidean representation. For a complete symmetric distance matrix D with zero diagonal, define

$$J=I-\frac{1}{n}\mathbf{1}\mathbf{1}^{T},\qquad B=-\frac12 J(D^{\circ 2})J,$$

where the square is elementwise. An exact Euclidean realization exists if and only if B is positive semidefinite; its minimum Euclidean dimension is the rank of B. This is the classical distance-geometry criterion, subject to numerical tolerance in computation.

For example, the shortest-path metric on a four-node cycle has adjacent distances 1 and opposite distances 2. It satisfies the metric axioms, yet cannot be realized exactly as Euclidean distances: equality in the triangle inequality would force two distinct intermediate vertices to occupy the same midpoint.

Consequently, distortion may arise from intrinsic non-Euclidean geometry, dimension limits, incomplete observations, or optimization choices. It need not indicate incorrect CCC evidence. The distinction is essential to residual-driven evolution.

## 6. Perspective-dependent relational spaces

A single object set can support several legitimate relational spaces. Functional similarity, implementation similarity, resource similarity, and method-transfer potential need not produce identical neighborhoods.

Write D^(p) for the native distance observations under perspective p. A perspective reference should resolve to its purpose, scope, applicable Subject-SOS organization, CCC definitions, alignment and scoring rules, folding rules, and version. These are interface requirements, not a replacement role-tree specification.

When two perspectives use comparable semantics and calibrated scales, a cross-perspective differential can be computed:

$$\Delta_{p,q}(i,j)=D_{ij}^{(p)}-D_{ij}^{(q)}.$$

Otherwise, comparison should use appropriately qualified neighborhood, rank, or structural-profile analysis rather than raw subtraction. Perspective disagreement may represent legitimate differences in purpose rather than measurement error.

Perspective selection is itself a candidate intelligence function. A later system may select, combine, or propose perspectives, but the initial MVP uses manually specified, version-fixed views. See [MSCWEA-009](MSCWEA-009-Perspective-Governed-Encoding-and-Learning.md).

## 7. Alignment, scoring trees, and evidence

A CCC observation should retain access to the procedure that generated it. Consider two methods compared for functional substitutability. Their comparison may align input contracts, output contracts, constraints, and failure conditions. Each alignment can carry supporting evidence, opposing evidence, unresolved mismatches, and an applicable scoring rule.

The native comparison may then be organized through a Scoring Tree. A scalar distance is a derived result, not a substitute for that tree. The tree and alignment references allow a researcher to inspect which components contributed to the result and which were excluded or unresolved.

Two-Ways CCC should support examination of both the proposed relationship and evidence against it. Absence of opposing evidence is not proof that the relationship is valid. Confidence must be distinguished from distance: a low-confidence small distance is not equivalent to a well-supported small distance.

Evidence provenance should identify sources, dependencies, versions, and derivation paths. Repeated observations derived from one source must not automatically be counted as independent corroboration.

## 8. Folding and explicit leftover

A structured native observation may be folded into a scalar for computational convenience. For example, a declared weighted aggregation of normalized component dissimilarities may produce

$$D_{ij}=\sum_{k=1}^{m}\alpha_k d_{ij,k},\qquad \alpha_k\geq0,\quad \sum_k\alpha_k=1.$$

This is one illustrative folding method, not a universal CCC scoring rule. Hard constraints, logical incompatibilities, and missing components may require separate treatment rather than averaging.

The original component observations, alignment references, weights, and unresolved components should remain available. Missing components must not be silently replaced by zero. Renormalizing weights over available components changes the interpretation and must be declared.

An Explicit Leftover records information that was not incorporated into the folded representation. It may be a structured object rather than a number. If pre-folding information is multidimensional, subtracting a scalar folded distance from it is undefined unless a compatible comparison mapping has been specified.

## 9. Native distance and encoded distance

For a selected perspective and encoding version, let xᵢ ∈ Rᵏ be the encoded coordinate of wᵢ. The encoded distance is

$$\widehat D_{ij}=\lVert x_i-x_j\rVert_2.$$

For comparable scalar native and encoded distances, define the signed encoding residual

$$R_{ij}=D_{ij}-\widehat D_{ij}.$$

Positive residual indicates compression relative to the native distance; negative residual indicates stretching. Neither sign independently authorizes merging, branching, or changing the native definition.

If a compatible scalar pre-folding reference D_raw exists, one may additionally define R_fold = D_raw − D and R_total = D_raw − D̂. Then R_total = R_fold + R. This decomposition is valid only under a common scale and semantics. Otherwise, folding loss remains a structured leftover.

Native and encoded distances should be separately versioned. An encoding update may change many derived distances without changing any native observation. Conversely, a native evidence update may invalidate a previously acceptable encoding.

## 10. Evidence-linked observation model

The following is a conceptual logical record. The normative field contract is reserved for [SPEC-001](../specs/SPEC-001-UTN-CCC-Distance-Observation-Schema.md).

```yaml
observation_id: obs-001
source_object_ref: UTN-A@v1
target_object_ref: UTN-B@v1
perspective_ref: functional-view@v1
ccc_definition_ref: functional-comparison@v1
context_ref: task-context@v1
relation_orientation: symmetric
alignment_ref: alignment-001@v1
scoring_tree_ref: tree-001@v1
raw_observation_ref: raw-001@v1
native_folded_distance: 0.30
distance_scale_ref: normalized-dissimilarity@v1
supporting_evidence_refs: [evidence-001]
opposing_evidence_refs: []
explicit_leftover_ref: leftover-001
confidence_status: provisional
provenance_ref: provenance-001
observation_version: 1
```

The example is synthetic. Empty opposing-evidence references mean none are recorded, not that opposition is impossible. Encoding coordinates, encoded distances, and residuals should be stored as separately versioned derived records referencing the native observation and encoding model. This separation prevents derived values from silently overwriting their source.

## 11. Sparse observations and active acquisition

A complete undirected pair set contains n(n−1)/2 possible comparisons. A directed pair set excluding self-pairs contains n(n−1). Neither count implies that every pair must be observed or evaluated.

MSCWEA proposes sparse, evidence-linked observation sets. Candidate acquisition may prioritize task relevance, uncertainty, underrepresented neighborhoods, bridge relationships, or high residuals. The MES-SI calling paradigm provides a related research direction for active localization of useful observations.

Missing distances may be estimated for computational purposes, but estimates must remain distinguishable from native observations. They must not be recycled as independent evidence supporting the embedding that generated them. Disconnected observation components may have indeterminate relative placement unless additional anchors or constraints are acquired.

## 12. Illustrative bottom-up case

Consider four synthetic method objects A, B, C, and D. Under a functional perspective, suppose the following native dissimilarities are observed:

| Pair | Native distance | Evidence status |
|---|---:|---|
| A–B | 0.20 | Supported |
| A–C | 0.80 | Supported |
| B–C | 0.25 | Provisional |
| C–D | 0.30 | Supported |
| A–D | Unknown | Not observed |
| B–D | Unknown | Not observed |

The observed triangle A–B–C violates the triangle inequality because 0.80 > 0.20 + 0.25. A Euclidean encoding cannot reproduce all three distances exactly.

The appropriate response is investigation, not automatic correction. The provisional B–C comparison may require new evidence; the functional relation may not be metric; the comparison contexts may differ; or the folding rule may conceal incompatible constraints. The unknown pairs remain unknown until acquired or explicitly estimated.

A useful quantitative observation is that if each of the three encoded distances differs from its native value by at most ε, then the Euclidean triangle inequality requires 0.80 − ε ≤ 0.20 + ε + 0.25 + ε. Hence ε ≥ 0.35/3, approximately 0.1167. This is a lower bound for the maximum absolute distortion on that triangle, independent of embedding dimension. It is not a measured experimental result.

This example demonstrates why a residual can be informative even when the embedding algorithm operates correctly.

## 13. Native verification and structural evolution

The native plane supplies the authoritative record of current definitions and observations, not an infallible account of reality. New evidence may falsify its conclusions.

A residual-driven investigation should distinguish at least five candidate causes: native evidence defects, definition or alignment defects, folding loss, perspective mismatch, and embedding limitations. A proposed structural Delta should identify its cause hypothesis, affected objects, evidence, dependencies, and rollback conditions.

Native changes require independent justification. Reducing embedding stress alone is insufficient evidence for a UTN merge, branch, or CCC redefinition. Conversely, preserving an old native structure merely because it is established may prevent legitimate learning.

CDE provides the intended governance pattern: propose, localize, validate, commit or defer, and retain rollback information. The specific runtime protocol is developed in later papers and specifications.

## 14. MVP validation and falsification

The first experiment should use a small, version-fixed, symmetric nonnegative observation set with explicitly declared distance semantics. Include an exactly Euclidean control, a valid non-Euclidean metric control, and a nonmetric dissimilarity case. Keep evidence references and unknown pairs explicit.

| Test | Expected verification target |
|---|---|
| Native schema round trip | Original observations and provenance remain recoverable |
| Metric diagnostics | Observed axiom violations are reported without silent repair |
| Euclidean control | Sufficient-dimensional encoding reproduces known distances within numerical tolerance |
| Non-Euclidean control | Intrinsic distortion is not misclassified as native error |
| Missing pair test | Unknown pairs remain distinct from zero and estimates |
| Perspective version test | Observations from incompatible views are not silently pooled |
| Evidence update test | Derived artifacts are invalidated or recomputed with traceable versions |

The proposed framework should be challenged if its evidence bookkeeping is impractical, if residual localization does not distinguish injected structural defects from geometric limitations better than simple baselines, or if native verification costs erase downstream computational benefits. No such experiments are reported as completed in this release.

## 15. Research boundaries and conclusion

MSCWEA does not claim that every humanistic concept, logical relation, or structural comparison is a metric. Nor does it claim that every metric admits a useful low-dimensional Euclidean representation. Its research proposition is that selected native CCC relations can be computationally encoded while their structural evidence and unresolved information remain accessible.

The key distinction is between the native relation, its folded numerical representation, and its encoded computational surrogate. Maintaining this distinction makes fast localization, evidence drilldown, perspective governance, and incremental structural evolution compatible research objectives.

**The native space preserves what is being compared. The computational space accelerates selected comparisons. Residuals connect the two without declaring them equivalent.**

## Related reading and research interfaces

- [MSCWEA-001 — Introduction and Research Framework](MSCWEA-001-Introduction-and-Research-Framework.md)
- [MSCWEA-003 — Evidence-Linked Euclidean Words Encoding](MSCWEA-003-Evidence-Linked-Euclidean-Words-Encoding.md)
- [MSCWEA-004 — Minimax Distortion, Folding and Explicit Residuals](MSCWEA-004-Minimax-Distortion-Folding-and-Explicit-Residuals.md)
- [SPEC-001 — UTN CCC Distance Observation Schema](../specs/SPEC-001-UTN-CCC-Distance-Observation-Schema.md)
- [EX-001 — Small CCC Distance Matrix Encoding Lab](../examples/EX-001-Small-CCC-Distance-Matrix-Encoding-Lab.md)
- [SIF](https://github.com/sizhet/Structural-Intelligence-Framework)
- [UCPSF](https://github.com/sizhet/Universal-Control-Planes-and-Scoring-Folding)
- [OCSRE](https://github.com/sizhet/Object-Centric-Structural-Reasoning-and-Evolution)

Classical mathematical background: I. J. Schoenberg (1935), *Remarks to Maurice Fréchet's Article “Sur la définition axiomatique d'une classe d'espaces distanciés vectoriellement applicable sur l'espace de Hilbert”*, Annals of Mathematics; W. S. Torgerson (1952), *Multidimensional Scaling: I. Theory and Method*, Psychometrika; I. Borg and P. J. F. Groenen (2005), *Modern Multidimensional Scaling: Theory and Applications*, second edition, Springer. These are preliminary background references, not a completed related-work review.

---

*MSCWEA v0.1.0 — Encode for computation. Preserve for understanding. Distill for growth. Evolve without losing diversity.*
