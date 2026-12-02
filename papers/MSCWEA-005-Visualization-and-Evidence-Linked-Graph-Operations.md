# MSCWEA-005 — Visualization and Evidence-Linked Graph Operations

**Metric Space CCC Words Encoding and Applications (MSCWEA)**  
**Authors:** Sizhe Tan & GPT-Obot  
**Version:** v0.1.0  
**Status:** Specification-first research; proposed architecture and unexecuted validation plan  
**License:** Apache-2.0

## Abstract

Euclidean encoding of explicitly defined CCC relationships offers a computationally convenient representation of a native structural or relational space. A conventional visualization, however, exposes coordinates and proximity without necessarily preserving the evidence, alignment, perspective, and folding decisions responsible for those relationships. This paper proposes an evidence-linked graph interface in which visual entities resolve to versioned native objects and observations, and visual operations can initiate controlled structural investigations. The architecture distinguishes display geometry, computational geometry, and native relational authority. It supports neighborhood exploration, evidence drilldown, residual localization, closure exploration, perspective comparison, and candidate merge and branching operations. A visual observation is treated as a calling signal rather than a structural verdict. Proposed operations are governed by native verification, Two-Ways CCC, explicit leftovers, and reversible CDE transactions. The paper defines candidate interfaces, analytical examples, and a bottom-up validation roadmap. No runtime performance or empirical superiority is claimed.

**Keywords:** CCC, UTN, Euclidean encoding, evidence-linked visualization, graph operations, residual localization, Scoring Tree, Perspective View, CDE, structural intelligence.

## 1. From a map to an intelligence interface

The preceding papers establish native CCC observations, Euclidean encoding, and distortion governance. The present paper asks what becomes possible when a user or a Brain Unit can operate on the encoded representation without losing access to the underlying structure.

A conventional scatter plot can show that two words are close. It cannot, by geometry alone, explain which native comparisons support their proximity, which comparisons oppose it, whether their definitions are compatible, or whether the proximity is an artifact of projection. MSCWEA therefore proposes an interface with two distinct responsibilities: efficient exploration of computational representations and resolution of selected observations into native structural evidence.

The term *word* denotes a UTN-addressable concept or object name in this framework, not necessarily a linguistic token. Multiple names may refer to one object, and identical surface strings may refer to distinct objects. Identity resolution precedes structural conclusions.

![Folding, distortion and evidence drilldown](../figures/Fig-003-Folding-Distortion-and-Evidence-Drilldown.png)

*Figure 003. Proposed relationship between pre-folding observations, native distances, encoded distances, and evidence drilldown. The figure is a conceptual architecture, not an experimental result.*

## 2. Three representations and their authority

Let $W$ be a set of UTN-addressable objects, $p$ a versioned Perspective View, and $\Omega_p$ the set of observed pairs under that perspective. A native observation supplies a folded scalar dissimilarity $D_{ij}^{p}$ when such a scalar is defined. An encoding $E_{p,v}$ assigns computational coordinates $x_i\in\mathbb{R}^k$. A display projection $P_u$ produces $z_i=P_u(x_i)\in\mathbb{R}^2$ or $\mathbb{R}^3$ for a display configuration $u$.

The native, computational, and display representations serve different purposes:

| Representation | Primary purpose | Authority |
|---|---|---|
| Native structural graph | Definitions, CCC, evidence, constraints | Governs native evaluation under the specified perspective |
| Computational encoding | Candidate search and numerical operations | Approximation within a declared scope |
| Display projection | Human exploration and interaction | Visual suggestion only |

For Euclidean computational distance $d^E_{ij}=\lVert x_i-x_j\rVert_2$ and display distance $d^V_{ij}=\lVert z_i-z_j\rVert_2$, define

$$r^E_{ij}=D_{ij}^{p}-d^E_{ij},\qquad r^V_{ij}=d^E_{ij}-d^V_{ij}.$$

When all three distances share comparable units, $D_{ij}^{p}-d^V_{ij}=r^E_{ij}+r^V_{ij}$. Arbitrarily rescaled layouts, nonlinear display transformations, and pixel distances do not automatically satisfy this interpretation. A projection-specific diagnostic must then replace the scalar subtraction.

Native authority does not imply that native observations are infallible. It means that changes to native claims must be justified by native evidence and explicit validation, rather than by visual convenience.

## 3. Evidence-linked graph model

Define a logical graph $G=(V,E)$ with typed vertices and edges. The graph need not be stored in a graph database; relational tables with stable identifiers can implement the same contract.

| Vertex type | Meaning |
|---|---|
| Object | UTN identity, definition and version |
| Observation | Versioned CCC pair observation |
| Evidence | Source, provenance, scope and status |
| Alignment | Comparison correspondence and unmatched elements |
| Scoring Tree | Native scoring structure and component references |
| Perspective | Versioned comparison context and policy |
| Encoding | Model, coordinates, objective and scope |
| Closure | Explicit membership and boundary specification |
| Delta | Proposed or committed structural change |

Typed edges include `observes-source`, `observes-target`, `supports`, `opposes`, `uses-alignment`, `uses-scoring-tree`, `evaluated-under`, `encoded-by`, `member-of`, and `derived-from`. These are proposed interface names, not replacements for established SI schemas.

An observed pair is represented as an addressable observation object rather than merely as a line between two points. Multiple observations of the same pair may coexist under different perspectives, versions, evidence sets, or directions. An absent observation is not a zero distance, a negative relation, or proof of independence.

A coordinate record must reference its object identity, encoding version, perspective, and source snapshot. Derived residual records must reference both the native observation and the encoding version used in their calculation. Stale or incompatible records must be identified before they are combined.

## 4. Visual grammar and uncertainty

The display should communicate which information is observed, derived, inferred, or unknown. The following visual grammar is proposed as a configurable baseline.

| Visual element | Interpretation |
|---|---|
| Point | Addressable object, not an identity equivalence class |
| Solid edge | Selected observed native relationship |
| Dashed edge | Candidate or inferred relationship, explicitly labeled |
| Arrow | Directional relationship where applicable |
| Edge annotation | Native distance, encoded distance, or signed residual, with units |
| Boundary | Declared closure or explicitly labeled exploratory cluster |
| Residual overlay | Selected distortion diagnostic |
| Uncertainty marker | Missing, disputed, low-confidence, or stale observation |

Color and shape should have documented meanings; color alone should not be required to distinguish evidence status. Point size must not silently imply confidence or importance. Dense graphs should use filtering, aggregation, and progressive disclosure rather than rendering every possible edge. A filter must disclose its selection policy and retain access to omitted records where permitted.

Two-dimensional display neighborhoods must not be substituted for high-dimensional computational neighborhoods. A user should be able to request either and see which representation generated the result.

## 5. Evidence drilldown and granularity relay

A selected point resolves to a UTN object record and its applicable definitions. A selected edge resolves to one or more native pair observations. The interface then permits progressive expansion:

```text
Display selection
  -> Encoding snapshot and computational coordinates
  -> Native CCC observation and perspective
  -> Pre-folding component observations
  -> Alignment correspondences and unmatched elements
  -> Scoring Tree nodes and folding rules
  -> Supporting and opposing evidence
  -> Source provenance and explicit leftovers
```

The drilldown is not an inverse mathematical mapping from coordinates to a unique word or native relationship. It is an identity- and provenance-based resolution operation. Coincident points can refer to different objects; an arbitrary coordinate may resolve only to a candidate neighborhood.

A granularity relay may expand a high-level score into lower-level comparisons or collapse a detailed investigation into a summary. The summary must retain references to the detailed structure and indicate information lost by folding. If pre-folding observations are heterogeneous, they remain structured records rather than being forced into an invalid scalar residual.

## 6. Graph operation families

The proposed operations are divided into read-only exploration, investigation, and controlled mutation. This separation prevents a visual gesture from silently changing native intelligence.

| Operation | Output | Mutation authority |
|---|---|---|
| ResolveObject | UTN identity and version | None |
| ResolvePair | Applicable native observations | None |
| Neighbors | Ranked candidates and search scope | None |
| ExpandEvidence | Alignment, scoring and evidence references | None |
| InspectResidual | Signed residuals and diagnostic context | None |
| ExploreClosure | Membership, internal and external relations | None |
| ComparePerspectives | Comparable differences and unmatched scope | None |
| ProposeMerge / ProposeBranch | Candidate structural Delta | Proposal only |
| ProposeObservation | Candidate evidence acquisition or correction | Proposal only |
| ValidateDelta | Validation report and disposition | No direct commit |
| CommitDelta / Rollback | Versioned transaction outcome | Authorized CDE gate only |

Every operation carries a context specifying perspective, native snapshot, encoding snapshot, scope, granularity, and applicable access policy. Operations that depend on an approximate index additionally report search parameters and known limitations. Missing evidence is returned as an explicit state rather than fabricated.

## 7. Neighborhood and pair investigation

For a query object $i$, a computational neighborhood may be defined as the top-$K$ objects under $d^E_{ij}$, or as objects within a declared radius. A native neighborhood is defined separately under the native CCC and perspective. The two need not coincide.

For a native threshold $\tau$, a certified uniform bound $|D_{ij}^{p}-d^E_{ij}|\leq\epsilon$ over the relevant search universe implies that any native neighbor with $D_{ij}^{p}\leq\tau$ lies within encoded radius $\tau+\epsilon$. This statement requires exhaustive retrieval within that radius or a separately justified retrieval guarantee. An empirical maximum over observed training pairs is not a certificate for unobserved pairs.

Without such a bound, vector search remains a candidate generator whose recall must be measured. Native verification evaluates candidates using the original CCC, supporting and opposing evidence, and relevant constraints. The system may expand the candidate budget, call another perspective, or fall back to native search when uncertainty is unacceptable.

A graph interface can expose both the candidate neighborhood and the verified neighborhood, including exclusions and unresolved candidates. This provides a practical diagnostic interface for [MSCWEA-006](MSCWEA-006-Euclidean-Assisted-Two-Phases-Localization.md).

## 8. Residual fields as calling interfaces

For an observed pair, a positive $r^E_{ij}$ indicates compression relative to its native distance, and a negative value indicates stretching. Neither sign determines the correct structural operation.

A residual field can be summarized over a selected observed edge set $S$ using

$$R_{\max}(S)=\max_{(i,j)\in S}|r^E_{ij}|,$$

$$R_{\mathrm{RMS}}(S)=\sqrt{\frac{\sum_{(i,j)\in S}q_{ij}(r^E_{ij})^2}{\sum_{(i,j)\in S}q_{ij}}},$$

where weights are nonnegative and their sum is positive. Empty sets return an undefined diagnostic, not zero. The interface also reports observation coverage, sign distribution, and the largest individual residuals. Averages must not hide critical pairs.

Concentrated residuals may suggest an immature object definition, incompatible perspective, sparse evidence, inappropriate folding, insufficient embedding dimension, or optimization failure. A residual localization operation should therefore generate alternative explanations and targeted evidence calls before proposing a structural change.

The important research hypothesis is that an evidence-linked residual field may reveal valuable structural investigations that would otherwise be expensive to localize. This hypothesis is distinct from the established mathematical fact that a distance approximation can have nonzero error.

## 9. Merge, branch, and refinement as investigations

Visual proximity may trigger a merge investigation, but a merge requires identity and definition compatibility, relevant constraints, and native supporting and opposing evidence. Two distinct concepts can be very close without being interchangeable.

Similarly, visual separation or stretching may trigger a branch investigation. The proposed branch may concern an object definition, a CCC specification, a Perspective View, or the encoding space itself. These are different operations with different downstream consequences.

A candidate Delta should include its trigger, affected objects and dependencies, proposed change, supporting and opposing evidence, validation scope, preservation requirements, and rollback reference. Native structural changes and encoding changes must be recorded separately.

A CDE transaction proceeds from proposal to validation, then to acceptance, rejection, deferral, or revision. Only an accepted and authorized transaction may update the native snapshot. Re-encoding follows as a derived computation. Rollback must account for downstream dependencies; independent later changes cannot automatically be erased.

## 10. Closure and multi-perspective operations

A closure is not simply a visual cluster. It has an explicit membership rule, scope, boundary conditions, and version. Exploratory clusters can suggest candidate closures, but their qualification requires native investigation.

The interface supports intra-closure and inter-closure queries, overlapping memberships, boundary objects, and recursive drilldown. A closure-level point or centroid is a summary, not a complete representation of its internal structure. Distribution, critical relations, and membership references must remain available.

Perspective Views may select different objects, comparisons, alignments, weights, and folding policies. Side-by-side views can reveal meaningful differences rather than forcing a common ranking. A cross-perspective scalar difference is valid only where the quantities have compatible definitions and scales. Otherwise the interface should compare neighborhoods, ranks, membership, or explicit structural correspondences with appropriate caveats.

Coordinate movement across versions is not automatically semantic drift. Rotation, reflection, translation, scaling, and projection changes may alter the display without changing native relationships. Version comparisons require compatible frames or invariant diagnostics. Perspective selection and rollback remain governed by the existing Subject-SOS organization and the proposed lifecycle in [MSCWEA-009](MSCWEA-009-Perspective-Governed-Encoding-and-Learning.md).

## 11. Bottom-up analytical example

Consider three synthetic UTN objects A, B, and C under one perspective. Suppose their observed native dissimilarities are $D_{AB}=1$, $D_{BC}=1$, and $D_{AC}=3$. These observations violate the triangle inequality and cannot be represented exactly by Euclidean distances.

Choose one-dimensional coordinates $x_A=0$, $x_B=4/3$, and $x_C=8/3$. The resulting diagnostic is:

| Pair | Native distance | Encoded distance | Signed residual |
|---|---:|---:|---:|
| A–B | 1 | 4/3 | -1/3 |
| B–C | 1 | 4/3 | -1/3 |
| A–C | 3 | 8/3 | +1/3 |

The maximum absolute distortion is $1/3$. This is minimax optimal: if every error is at most $\epsilon$, the triangle inequality requires $3-\epsilon\leq 2+2\epsilon$, hence $\epsilon\geq1/3$.

Selecting A–C in the interface exposes the compression and the native observation. Selecting the three-edge motif exposes the inconsistent triangle. A hypothetical evidence drilldown might discover that A–B and B–C use functional similarity while A–C uses a stricter identity criterion. If verified, a perspective or CCC separation may be appropriate. Alternatively, all observations may be valid nonmetric dissimilarities; in that case the native graph should remain unchanged and the encoding limitation should be retained.

The distances and possible explanations are synthetic. No actual evidence records or empirical discovery results are asserted. The example demonstrates why a residual motif is a useful calling signal but cannot identify its own cause.

## 12. Implementation architecture and operation contract

A minimal implementation can use a versioned observation table, an object registry, an encoding table, a residual table, and an evidence-reference graph. A small CPU-based Python implementation can compute distances and produce a scatter plot with selectable points and edges. A later interactive client can resolve selections through an API.

Illustrative request and response (logical contract, not a finalized wire format):

```json
{
  "operation": "InspectResidual",
  "pair": ["A", "C"],
  "perspective": "P1:v1",
  "native_snapshot": "N1",
  "encoding_snapshot": "E1"
}
```

```json
{
  "status": "observed",
  "native_distance": 3.0,
  "encoded_distance": 2.6666666667,
  "signed_residual": 0.3333333333,
  "observation_ref": "OBS-AC",
  "evidence_status": "synthetic_example",
  "disposition": "investigate_only"
}
```

The runtime should distinguish unavailable references, stale snapshots, incompatible perspectives, unobserved pairs, and access-denied evidence. Derived caches must be invalidated or marked stale when their source dependencies change. Evidence access policies apply equally to drilldown, export, and aggregated views. Large-scale graph rendering and approximate search are optional optimizations rather than prerequisites for the first MVP.

## 13. Validation and falsification plan

The following experiments are proposed, not executed.

| Experiment | Baseline or control | Primary measurement |
|---|---|---|
| Evidence resolution | Direct native record lookup | Correct identity and provenance resolution rate |
| Projection separation | High-dimensional exact distances | Display versus computational neighborhood overlap |
| Candidate localization | Exhaustive native search | Recall, latency, index and verification cost |
| Residual investigation | Random or magnitude-only selection | Recovery of planted structural issues per investigation cost |
| False merge prevention | Proximity-only candidate policy | Incorrect merge acceptance rate |
| Closure exploration | Native membership query | Membership and boundary resolution accuracy |
| Perspective rollback | Saved reference snapshot | Restoration of declared state and dependent diagnostics |
| Incremental update | Full recomputation | Staleness detection, critical-pair distortion and update cost |

Synthetic datasets should contain known identity conflicts, nonmetric relations, missing observations, incompatible perspectives, and projection artifacts. Independent validation should distinguish genuine native defects from encoding defects. Report negative results, including cases where visualization increases investigation cost or misleads users. Human-interface experiments, if undertaken, should measure task accuracy and time rather than relying solely on visual appeal.

A successful MVP must resolve every displayed observed edge to its declared native record, distinguish unknown from zero, expose the relevant snapshot, and prevent read-only interactions from committing native changes. Performance targets should be declared before comparative experiments and evaluated with the full computation and maintenance costs.

## 14. Related work and research boundary

Multidimensional scaling, graph visualization, visual analytics, provenance systems, and interactive dimensionality reduction provide established foundations. MSCWEA does not claim to invent these techniques. Its proposed contribution is their integration into a native-evidence-preserving CCC interface with explicit residuals, perspective governance, and controlled structural evolution.

Initial reading references (not a comprehensive or independently verified literature review):

- Borg, I., and Groenen, P. J. F. (2005). *Modern Multidimensional Scaling: Theory and Applications*. Springer.
- Munzner, T. (2014). *Visualization Analysis and Design*. CRC Press.
- Shneiderman, B. (1996). The Eyes Have It: A Task by Data Type Taxonomy for Information Visualizations. *Proceedings of the IEEE Symposium on Visual Languages*.
- W3C (2013). *PROV-DM: The PROV Data Model*. W3C Recommendation. https://www.w3.org/TR/prov-dm/

The comparative novelty and effectiveness of the proposed integration remain open research questions.

## 15. Conclusion and repository connections

Evidence-linked visualization turns an encoded map into a candidate interface for structural exploration. Its value lies not in treating geometry as truth, but in connecting efficient numerical operations to native comparisons, evidence, uncertainty, and controlled learning. The interface should support both human investigation and machine-callable graph operations under the same identity and provenance contract.

Related repository documents:

- [MSCWEA-002 — Native CCC Metric and Relational Spaces](MSCWEA-002-Native-CCC-Metric-and-Relational-Spaces.md)
- [MSCWEA-003 — Evidence-Linked Euclidean Words Encoding](MSCWEA-003-Evidence-Linked-Euclidean-Words-Encoding.md)
- [MSCWEA-004 — Minimax Distortion, Folding and Explicit Residuals](MSCWEA-004-Minimax-Distortion-Folding-and-Explicit-Residuals.md)
- [MSCWEA-007 — Encoding Residual-Driven Structural Evolution](MSCWEA-007-Encoding-Residual-Driven-Structural-Evolution.md)
- [SPEC-003 — Evidence-Linked Graph Operations](../specs/SPEC-003-Evidence-Linked-Graph-Operations.md)
- [EX-002 — Minimax Distortion and Evidence Drilldown Lab](../examples/EX-002-Minimax-Distortion-and-Evidence-Drilldown-Lab.md)
- [MVP Validation Roadmap](../research/MVP-VALIDATION-ROADMAP.md)

Forward references are planned repository assets and become active when those assets are added.

> Visualize for discovery. Resolve for understanding. Verify before evolution.
