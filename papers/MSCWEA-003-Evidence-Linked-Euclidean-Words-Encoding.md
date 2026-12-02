# MSCWEA-003 — Evidence-Linked Euclidean Words Encoding

**Series:** Metric Space CCC Words Encoding and Applications (MSCWEA)  
**Authors:** Sizhe Tan & GPT-Obot  
**Release:** v0.1.0  
**Status:** Specification-first research; proposed architecture and algorithms, open validation  
**License:** Apache-2.0

## Abstract

This paper proposes an evidence-linked computational encoding of explicitly observed CCC relationships among UTN-identified words and structural objects. The objective is to obtain Euclidean coordinates that support efficient visualization, neighborhood search and candidate localization while retaining the native comparison definitions, pre-folding observations, alignments, scoring trees and evidence from which the coordinates are derived. Classical multidimensional scaling (MDS), weighted distance fitting and minimax distortion optimization provide mathematical starting points rather than claims of new embedding mathematics. We distinguish complete and sparse observations, metric and nonmetric inputs, training distortion and generalization error, and forward encoding and reverse evidence resolution. We further propose incremental insertion, controlled local re-encoding, explicit residual fields and versioned computational artifacts as foundations for professional Encoding Brain Units (BUs). The native structural plane remains authoritative for the specified comparison procedure, subject to independent falsification; the Euclidean plane is a computational surrogate, not a replacement for native knowledge. A bottom-up validation plan defines exact controls, incompatible observations, held-out pairs, retrieval benchmarks and preservation tests. No runtime performance or empirical superiority is claimed in this release.

**Keywords:** CCC, UTN, word-to-vector, multidimensional scaling, evidence-linked encoding, minimax distortion, sparse observations, incremental encoding, structural intelligence.

## 1. Research motivation and scope

Language-model embeddings demonstrate the practical power of representing language-related information in numerical vector spaces. MSCWEA asks whether a related computational strategy can be transferred to explicitly organized structural relationships. The starting point is not necessarily a text corpus or a learned token vocabulary, but a collection of named objects and native CCC observations associated with identifiable comparison procedures.

The transfer is selective. A language-model embedding is typically learned as part of a predictive or other training objective; an MSCWEA encoding is explicitly fitted to selected native relational observations. These approaches may complement one another, but neither is assumed to reproduce the other.

The research question is whether computational efficiency and structural interpretability can coexist through a maintained interface between native and encoded spaces. The proposed contribution is the evidence-linked architecture and its operational and evolutionary contracts, not the invention of MDS or Euclidean distance fitting.

![Native CCC relationships and Euclidean encoding](../figures/Fig-002-Native-CCC-to-Euclidean-Encoding.png)

*Figure 2. Conceptual architecture: native observations feed a computational encoding, while evidence references and residuals preserve the return path. This is a proposed architecture, not an experimental result.*

## 2. Input domain and encoding contract

Let $W=\{w_1,\ldots,w_n\}$ be a finite set of UTN-identified objects. Fix a compatible comparison context $\kappa=(p,c,t)$, where $p$ identifies the Perspective View, $c$ the CCC definition and $t$ the versioned observation context. The definitions and identity requirements follow [MSCWEA-002](MSCWEA-002-Native-CCC-Metric-and-Relational-Spaces.md).

For an observed unordered pair $(i,j)$, let $D_{ij}$ denote the native folded scalar dissimilarity. The MVP assumes finite, nonnegative, symmetric observations, with zero diagonal where applicable. Symmetry is not imposed silently on directional CCC. Missing observations are unknown, not zero. A nonmetric but symmetric dissimilarity may be fitted approximately, provided its status is explicit.

Let $\Omega\subseteq\{(i,j):1\le i<j\le n\}$ be the observed pair set, and let $q_{ij}>0$ denote a declared fitting weight for each included observation. Confidence, task importance and sampling correction may contribute to the weight, but are distinct concepts and should remain separately recorded. Zero-weight observations may be retained for audit without participating in fitting.

The encoding is a versioned map

$$E_{\kappa,v}:W\rightarrow\mathbb{R}^k,\qquad E_{\kappa,v}(w_i)=x_i.$$

The induced computational distance is $\widehat D_{ij}=\|x_i-x_j\|_2$. The signed encoding residual is

$$R_{ij}=D_{ij}-\widehat D_{ij},\qquad (i,j)\in\Omega.$$

Positive residual denotes compression; negative residual denotes stretching. An unobserved pair has no measured encoding residual until a compatible native observation becomes available. The map is not necessarily injective, isometric or uniquely identifiable. Its coordinate axes have no intrinsic semantic interpretation unless separately established.

The encoding contract records the source snapshot, observation mask, weights, dimension, objective, optimizer, initialization, stopping conditions, numerical precision, residual statistics and applicable validation scope. A changed Perspective or native comparison definition may require a new encoding version rather than a silent update.

## 3. Evidence-linked data architecture

A Word Pair Observation and an Encoding Artifact are separate objects. The former preserves the native comparison; the latter records a computational derivation. The following is a logical interface sketch, not a finalized serialization specification.

```text
NativeObservation
  observation_id
  source_utn, target_utn
  endpoint_definition_versions
  perspective_ref, ccc_definition_ref, context_version
  pre_folding_observation_refs
  alignment_ref, scoring_tree_ref
  folding_rule_ref, native_folded_distance
  supporting_evidence_refs, opposing_evidence_refs
  confidence, provenance, observation_version

EncodingArtifact
  encoding_id, encoding_version
  native_snapshot_ref, perspective_ref
  observation_mask_ref, fitting_weight_policy_ref
  dimension, objective, optimizer_configuration
  coordinates_by_utn
  residual_report_ref, validation_report_ref
  parent_encoding_ref, dependency_manifest

DerivedPairEvaluation
  encoding_id, encoding_version
  source_utn, target_utn
  native_observation_ref (optional)
  encoded_distance
  signed_encoding_residual (optional)
  comparison_status
```

Native records must not be overwritten by encoded distances. Multiple artifacts may refer to the same observation, and each may yield a different residual. Raw evidence can remain in its native store rather than being duplicated for every vector. A reference must resolve to the applicable version or return an explicit unavailable status.

Pre-folding observations may be structured or multidimensional. They cannot generally be reconstructed from a folded scalar, and a scalar subtraction from a vector is not a meaningful folding residual without a declared comparison operator. Encoding residuals are calculated against compatible native folded distances. Folding losses and unresolved alignments remain independently accessible as described in [MSCWEA-004](MSCWEA-004-Minimax-Distortion-Folding-and-Explicit-Residuals.md).

## 4. Classical multidimensional scaling as a mathematical baseline

For a complete symmetric distance matrix $D$ with zero diagonal, classical MDS constructs a centered Gram matrix. Define $J=I-\mathbf{1}\mathbf{1}^{T}/n$ and let $D^{\circ 2}$ denote elementwise squared distances. Then

$$B=-\tfrac12 JD^{\circ 2}J.$$

For exact Euclidean distances, $B$ is positive semidefinite. If $B=V\Lambda V^T$ and its positive rank is at most $k$, coordinates formed from the positive eigenpairs reproduce the distances up to numerical tolerance:

$$X=V_k\Lambda_k^{1/2}.$$

Here only positive eigenvalues are used; zero columns may be appended if needed. Centering removes translation freedom, but rotations and reflections remain equivalent. Negative eigenvalues beyond numerical tolerance indicate that the complete matrix is not exactly Euclidean. Even a valid metric can have this property. Truncating positive eigenvalues or dropping negative ones yields an approximation, not a repair of the native data.

Classical MDS is a useful diagnostic and initialization baseline. Its spectral approximation minimizes a Gram-matrix reconstruction criterion under the relevant rank and positivity restrictions; it does not in general minimize raw distance stress or maximum absolute distance error. A complete dense matrix also has quadratic storage cost, and a full eigendecomposition can be expensive. Sparse observation fitting therefore requires a different path rather than zero-filling missing entries.

## 5. Weighted distance fitting

A natural direct objective is weighted raw stress:

$$L_{\mathrm{stress}}(X)=\sum_{(i,j)\in\Omega}q_{ij}\big(D_{ij}-\|x_i-x_j\|_2\big)^2.$$

A comparable reporting measure for a fixed evaluation set is weighted RMSE:

$$\mathrm{WRMSE}=\sqrt{\frac{L_{\mathrm{stress}}(X)}{\sum_{(i,j)\in\Omega}q_{ij}}}.$$

Weighted MDS, stress majorization and numerical optimization are candidate implementations. The coordinate objective is generally nonconvex. Initialization, dimension and observation topology can affect the solution; convergence of an optimizer is not a proof of global optimality. Multiple initializations and recorded random seeds are appropriate controls. Coincident coordinates require care in gradient-based methods because the Euclidean norm is nondifferentiable at zero.

Weights express the declared purpose of the encoding. A high-confidence native observation need not be task-critical; a task-critical relation need not be high-confidence. Weighting must not hide low-confidence contradictions or exclude inconvenient residuals from audit. Report unweighted errors and critical-subset errors alongside weighted metrics.

Nonmetric MDS, which fits monotone transformations or ordinal relationships, may be explored when only rank information is justified. Its fitted distances must not be treated as calibrated native scalar distances without an explicit calibration contract.

## 6. Minimax distortion and critical-pair preservation

Average stress may conceal a small number of severely distorted relationships. A complementary objective is

$$\min_X\;\max_{(i,j)\in\Omega}|D_{ij}-\|x_i-x_j\|_2|.$$

An equivalent epigraph formulation minimizes $z$ subject to

$$-z\le D_{ij}-\|x_i-x_j\|_2\le z,\qquad (i,j)\in\Omega.$$

The constraints are generally nonconvex in the coordinates. A numerical candidate solution is an upper bound on the optimal objective, not a certificate of global optimality. Analytical lower bounds, where available, help assess the gap.

For example, if three native observations satisfy $D_{ac}>D_{ab}+D_{bc}$, the Euclidean triangle inequality implies

$$z\ge (D_{ac}-D_{ab}-D_{bc})/3.$$

This follows because $D_{ac}-z\le\widehat D_{ac}\le\widehat D_{ab}+\widehat D_{bc}\le D_{ab}+D_{bc}+2z$. No increase in Euclidean dimension can remove that particular inconsistency exactly.

A practical candidate policy is to minimize weighted stress subject to a declared critical-pair distortion budget, or to minimize maximum error first and use stress as a secondary criterion. If the budget is infeasible or cannot be established, report that status; do not silently weaken it. Robust losses can reduce the influence of noisy observations, but they must not erase the original evidence or replace explicit residual reporting.

Minimax error on fitted pairs is not a certified bound on unobserved pairs. Any retrieval guarantee based on a distortion bound must identify the domain and evidence supporting that bound.

## 7. Sparse observations and active acquisition

A complete unordered pair set grows as $n(n-1)/2$. Native comparisons may be substantially more expensive than Euclidean distance evaluations, making full observation acquisition impractical. MSCWEA therefore treats the observation set as an evolving graph with edges carrying native CCC evidence.

A sparse fit constrains only observed edges. Disconnected components have unconstrained relative placement; even connected graphs may admit multiple noncongruent realizations. Graph connectivity is necessary for globally related placement but not sufficient for geometric identifiability. Apparent proximity between unconstrained components must not be presented as established similarity.

A proposed active acquisition loop is:

```text
Fit current observations
  -> identify uncertain or task-critical neighborhoods
  -> propose missing native comparisons
  -> prioritize under a comparison budget
  -> acquire native evidence and update observations
  -> refit or incrementally update
  -> evaluate held-out performance and residuals
```

Candidate selection can combine coverage, task relevance, anchor diversity, disagreement between candidate embeddings and residual patterns. Random acquisition, degree-based acquisition and fixed landmark selection provide comparison baselines. Uncertainty scores derived from optimizer ensembles are heuristics unless calibrated. A native pair should not be acquired solely because a current map makes it look interesting; exploration outside the current neighborhood is needed to reduce self-confirming sampling bias.

Shortest-path completion is an optional modeling assumption, not a native observation. Any imputed distance must be marked as such and evaluated separately. The MES-SI active Calling approach is a candidate method-transfer source for selecting which native comparisons to request.

## 8. Forward encoding and reverse evidence resolution

Word-to-Vector is a forward computational operation on an identified object within an encoding version. Vector-to-Word is not its mathematical inverse. An arbitrary query vector may have several nearby objects, no reliable match, or no valid native comparison procedure.

The proposed reverse interface is therefore a family of resolution operations:

| Operation | Output and boundary |
|---|---|
| EncodeWord(UTN, version) | Coordinate or explicit out-of-vocabulary status |
| ResolveVector(query, version, K) | Ranked candidate UTNs with encoded distances; not identity proof |
| ResolvePairEvidence(UTN-A, UTN-B, context) | Native observation, alignment, scoring tree and evidence, or missing status |
| EvaluatePair(UTN-A, UTN-B, version) | Encoded distance and compatible measured residual when available |
| RequestNativeComparison(pair, context) | Native comparison request; result must retain provenance |

For a query that is not an existing word, a separate out-of-sample placement procedure or query encoder is required. A query vector from an unrelated model must not be assumed compatible merely because its dimension matches.

A visualization can expose nodes, observed edges, estimated relations and residual overlays. Selecting a pair should resolve its original evidence and calculation alignments at the available granularity. The interface must distinguish observed relations from computationally inferred proximity. A short distance is a Calling Signal for investigation, not an authorization to merge UTNs or accept a logical proposition.

## 9. Visualization versus computational encoding

A two-dimensional map is useful for human exploration but may sacrifice distances needed for reliable retrieval. A higher-dimensional representation may provide better fitting or retrieval at greater storage and search cost. The two artifacts should have separate identifiers, objectives and validation reports.

A display projection of a high-dimensional encoding introduces another transformation. Its visual distortion should not be confused with the distortion between the native space and the computational encoding. Where both are measured on compatible scales, report them separately.

Methods such as t-SNE and UMAP may be useful exploratory visualization baselines, but their displayed distances are not automatically calibrated native CCC distances. Visual clusters are hypotheses about structure. A closure requires its own membership rules, boundaries and evidence; it is not defined merely by a visually dense region.

## 10. Incremental insertion and controlled re-encoding

Suppose an existing encoding contains anchors $x_i$ and a new object $w_*$ has native observations $d_{*i}$ to a subset $A$ of those anchors. A fixed-base insertion candidate is

$$x_*\in\arg\min_{x\in\mathbb{R}^k}\sum_{i\in A}q_{*i}(d_{*i}-\|x-x_i\|_2)^2.$$

The old coordinates remain unchanged. In an exact $k$-dimensional setting, distances to $k+1$ affinely independent anchors determine at most one location, provided the distances are consistent. Sparse, noisy or poorly distributed anchors may yield ambiguous or unstable placement. Report anchor geometry and insertion residuals; do not declare a new word reliably located solely because an optimizer returns coordinates.

When insertion is inadequate, local re-encoding can allow an affected subset of old coordinates to move while keeping other coordinates fixed. A candidate objective is

$$L(X)=L_{\mathrm{stress}}(X)+\mu\sum_{i\in W_{\mathrm{old}}}a_i\|x_i-x_i^{\mathrm{old}}\|_2^2.$$

The second term is a coordinate preservation penalty in a common frame; $a_i$ identifies preservation importance. If frames differ, align compatible anchors before evaluating coordinate drift. Coordinate stability alone does not guarantee native task performance. Critical distances, neighborhoods and retrieval recall require independent preservation tests.

If local updates cannot satisfy declared constraints, evaluate a separate perspective, a professional BU branch, or controlled global re-encoding. A new artifact should be validated before replacing an operational version. Historical coordinate systems and dependency manifests support rollback. Reusing native observations does not imply that the numerical embedding update is always local or inexpensive.

## 11. Residual fields and structural discovery

Residuals are both optimization diagnostics and potential Calling Signals. A concentrated field of positive residuals may indicate incompatible local distances, inadequate dimension, a missing perspective or a structural hypothesis worth investigating. Negative residuals may expose different constraints. Neither sign identifies a unique cause.

A residual-driven investigation should first check data integrity, units, comparison compatibility, numerical convergence and geometric limitations. It may then request native evidence, alternative CCC alignments or a competing Perspective. A candidate merge, branch or definition change requires independent structural justification through the applicable CDE and Two-Ways CCC processes.

The objective is not to modify native knowledge until the map becomes attractive. It is to discover why the native and computational descriptions disagree and choose an appropriate response. Sometimes the correct response is to preserve the native relation and accept an explicit encoding limitation.

## 12. Perspective and cross-BU boundaries

Every artifact is conditional on a declared Perspective and native comparison context. Two spaces with the same UTN vocabulary can encode different legitimate relationships. Their distances are not automatically comparable. Cross-perspective differences may carry intelligence rather than error.

Professional BUs may independently maintain specialized encodings. Common UTN anchors and compatible cross-BU CCC observations can support alignment, but shared names alone do not establish compatible geometry. A guest BU can instead transfer evidence-linked native observations to a base BU, which validates and encodes them in its own frame. This avoids requiring a full coordinate merge before useful collaboration.

These are interfaces to later research in Perspective Governance, reversible merge and Base–Guest Distillation, not requirements that every first-stage encoder implement a complete BU ecology.

## 13. Bottom-up numerical controls

The following examples are analytical controls, not reported runtime experiments.

### 13.1 Exact Euclidean control

Consider three words with native distances $D_{ab}=3$, $D_{ac}=4$, and $D_{bc}=5$. Coordinates $x_a=(0,0)$, $x_b=(3,0)$ and $x_c=(0,4)$ reproduce all distances exactly. The maximum absolute residual and WRMSE are zero in exact arithmetic. A two-dimensional solver should reproduce these distances within a declared numerical tolerance, without needing to reproduce the same orientation.

### 13.2 Incompatible triangle control

Let $D_{ab}=1$, $D_{bc}=1$, and $D_{ac}=5$. The minimax lower bound is $(5-1-1)/3=1$. Coordinates on a line at $0,2,4$ attain this bound: encoded distances are $2,2,4$, and residuals are $-1,-1,+1$. The minimax optimum is therefore exactly 1 for this example, in any positive Euclidean dimension. The native inconsistency is preserved, not silently repaired.

### 13.3 Fixed-base insertion control

Using the anchors in Section 13.1, suppose a new word has native distances $\sqrt{2}$, $\sqrt{5}$ and $\sqrt{10}$ to $a,b,c$, respectively. The point $(1,1)$ satisfies all three constraints. Removing the third anchor leaves two mirror-image candidates $(1,1)$ and $(1,-1)$. This illustrates why a successful fit to sparse observations need not establish unique placement.

## 14. Proposed implementation and validation roadmap

A CPU-based first implementation can use NumPy and SciPy for spectral and numerical baselines, with an established MDS implementation as an additional comparison. No LLM is required to run the numerical controls. Native observations can initially be synthetic, with explicitly versioned evidence fixtures.

```text
validate native snapshot and comparison context
partition observed pairs into fitting and evaluation sets
select dimension, weights and objective
initialize coordinates (spectral when applicable, or seeded alternatives)
fit coordinates and record solver diagnostics
compute observed residuals and held-out errors separately
build versioned coordinate and evidence-resolution artifacts
run retrieval, preservation and provenance checks
publish candidate artifact only under its declared validation scope
```

Held-out splits should avoid leaking evaluation distances into fitting, weight tuning or model selection. Include both held-out pairs among known words and separate out-of-sample word tests. Ensure the fitting graph remains adequately constrained or report the resulting ambiguity. Compare dimensions and objectives on identical evaluation sets.

| Validation item | Proposed measurement |
|---|---|
| Exact control | Maximum absolute error and numerical tolerance |
| Incompatible control | Residual pattern and gap to analytical lower bound |
| Sparse acquisition | Held-out error versus native comparison budget |
| Critical preservation | Maximum error and neighborhood retention on critical pairs |
| Retrieval | Recall@K against native rankings, with explicit tie policy |
| Incremental update | New-word error, old-word drift, old-task recall and update cost |
| Evidence round trip | Correct versioned resolution of native records and missing status |
| Operational economy | Build, update, search, native verification, storage and maintenance costs |

The retrieval benchmark should compare native exhaustive evaluation, exact vector search and approximate vector search where appropriate. The cost comparison must include encoding and index maintenance, not just query latency. An observed speedup is meaningful only at a stated workload and acceptable recall. An embedding that improves training stress while degrading native candidate recall should not be promoted solely on its fitting score.

The hypothesis is weakened if evidence-linked encoding cannot retain provenance reliably, if useful retrieval requires prohibitively dense native observations, if incremental updates consistently underperform reconstruction under comparable budgets, or if native verification costs eliminate the intended operational benefit. Negative results should be archived in the research governance files.

## 15. Research boundaries and conclusion

The proposed framework separates three questions: whether a native comparison is meaningful, whether it can be encoded with useful distortion, and whether the resulting artifact improves a specific operational task. None implies the others automatically.

Classical MDS and numerical distance fitting are established tools. Evidence-linked artifacts, active observation acquisition, residual-driven evolution and professional BU integration constitute the proposed MSCWEA research architecture. Their combined utility remains to be tested. Directional, signed and multidimensional CCC relations require additional representation strategies beyond a single symmetric Euclidean distance.

**Encode the relationship for computation, preserve its evidence for understanding, and retain its residual for further learning.**

## Related reading and research interfaces

- [MSCWEA-002 — Native CCC Metric and Relational Spaces](MSCWEA-002-Native-CCC-Metric-and-Relational-Spaces.md)
- [MSCWEA-004 — Minimax Distortion, Folding and Explicit Residuals](MSCWEA-004-Minimax-Distortion-Folding-and-Explicit-Residuals.md)
- [MSCWEA-005 — Visualization and Evidence-Linked Graph Operations](MSCWEA-005-Visualization-and-Evidence-Linked-Graph-Operations.md)
- [MSCWEA-006 — Euclidean-Assisted Two-Phases Localization](MSCWEA-006-Euclidean-Assisted-Two-Phases-Localization.md)
- [SPEC-001 — UTN CCC Distance Observation Schema](../specs/SPEC-001-UTN-CCC-Distance-Observation-Schema.md)
- [SPEC-002 — Euclidean Encoding and Distortion Contract](../specs/SPEC-002-Euclidean-Encoding-and-Distortion-Contract.md)
- [EX-001 — Small CCC Distance Matrix Encoding Lab](../examples/EX-001-Small-CCC-Distance-Matrix-Encoding-Lab.md)
- [EX-002 — Minimax Distortion and Evidence Drilldown Lab](../examples/EX-002-Minimax-Distortion-and-Evidence-Drilldown-Lab.md)
- [MES-SI](https://github.com/sizhet/Mountain-Echo-Search-and-Structural-Intelligence)

Preliminary mathematical background (not a completed literature review):

- Torgerson, W. S. (1952). *Multidimensional Scaling: I. Theory and Method*. Psychometrika, 17, 401–419.
- Kruskal, J. B. (1964). *Multidimensional Scaling by Optimizing Goodness of Fit to a Nonmetric Hypothesis*. Psychometrika, 29, 1–27.
- Borg, I., and Groenen, P. J. F. (2005). *Modern Multidimensional Scaling: Theory and Applications*, second edition. Springer.
- Gower, J. C. (1968). *Adding a Point to Vector Diagrams in Multivariate Analysis*. Biometrika, 55, 582–585.

---

*MSCWEA v0.1.0 — Encode for computation. Preserve for understanding. Distill for growth. Evolve without losing diversity.*
