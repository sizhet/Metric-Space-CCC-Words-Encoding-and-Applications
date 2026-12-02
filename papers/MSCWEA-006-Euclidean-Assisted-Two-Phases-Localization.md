# MSCWEA-006 --- Euclidean-Assisted Two-Phases Localization

**Metric Space CCC Words Encoding and Applications (MSCWEA)**\
**Authors:** Sizhe Tan & GPT-Obot\
**Version:** v0.1.0\
**Status:** Specification-first research; proposed architecture and analytical examples; empirical validation pending.

## Abstract

Native CCC evaluation may require object resolution, alignment, scoring-tree traversal, evidence acquisition, and perspective-dependent folding. Repeating these operations across a large collection of candidate objects can be expensive. This paper proposes a Two-Phases Localization architecture in which an evidence-linked Euclidean encoding provides inexpensive candidate localization, while native CCC evaluation retains authority over the final structural judgment. The architecture separates candidate recall from final precision, introduces conditional distortion-based screening guarantees, and explicitly preserves unresolved candidates and evidence. It further investigates perspective selection, multi-BU search, incremental index maintenance, and residual-driven improvement. The proposal uses established numerical and retrieval methods rather than claiming a new nearest-neighbor algorithm. Its research contribution is their integration with native structural evidence, controlled evolution, and explicit residual governance.

**Keywords:** CCC, UTN, Two-Phases Localization, Euclidean encoding, candidate recall, minimax distortion, native verification, perspective, residual, incremental indexing.

## 1. Motivation and research boundary

A CCC relationship may be inexpensive to retrieve when a valid observation is cached, yet expensive to calculate when its evidence, alignment, or scoring context must be reconstructed. A practical search system should distinguish these cases. The motivation for Euclidean-assisted localization is not that every native distance is expensive, but that a reusable computational representation may reduce repeated expensive native evaluations across many tasks.

The original structural space remains authoritative for the specified task and perspective. An encoding is a computational surrogate, not a replacement for the underlying object, evidence, or comparison procedure. A short Euclidean distance can suggest a useful comparison without proving equivalence, membership, merge eligibility, or causal connection.

This distinction also prevents an overly narrow interpretation of localization as nearest-neighbor retrieval. Localization may identify candidate concepts, relevant evidence, possible structural contradictions, methods, or Brain Units (BUs). Each application requires its own native acceptance criteria.

The paper builds on [MSCWEA-002](MSCWEA-002-Native-CCC-Metric-and-Relational-Spaces.md), [MSCWEA-003](MSCWEA-003-Evidence-Linked-Euclidean-Words-Encoding.md), [MSCWEA-004](MSCWEA-004-Minimax-Distortion-Folding-and-Explicit-Residuals.md), and [MSCWEA-005](MSCWEA-005-Visualization-and-Evidence-Linked-Graph-Operations.md).

## 2. Native task and computational surrogate

Let $W$ denote a versioned collection of UTN-resolved objects, and let $p$ denote a selected Perspective View. For a query object $q$ and candidate $w_i$, write

$$D_i=d_{CCC}(q,w_i\mid p,v),$$

where $v$ identifies the relevant native snapshot. The scalar distance is assumed nonnegative, with smaller values preferred for the particular localization task. A general CCC relationship need not be symmetric or metric; the initial MVP restricts the encoding target to compatible symmetric scalar observations. Directional or multidimensional relationships require explicit additional representations or native handling.

An encoding $E_{p,v}$ maps supported objects to points in $\mathbb R^k$. Define

$$\widehat D_i=\|E_{p,v}(q)-E_{p,v}(w_i)\|_2.$$

The query must have a valid representation in the same coordinate system. An unseen query requires a separately validated out-of-sample insertion procedure, anchor observations, or a native fallback. A generic language embedding is not automatically compatible with a CCC-derived coordinate system.

For a native threshold $\tau$, the reference target set is

$$T_\tau(q)=\{w_i\in W:D_i\leq\tau\}.$$

For a native top-$K$ task, the reference set is the first $K$ objects ordered by native distance, with a declared deterministic tie policy. Native eligibility constraints may further restrict either target. Missing or unresolved native observations are not assigned fabricated distances; they are tracked separately.

## 3. Architecture: two phases, one native authority

![Figure 004 --- Euclidean-assisted Two-Phases Localization](../figures/Fig-004-Euclidean-Assisted-Two-Phases-Localization.png)

*Figure 004. Proposed computational architecture. Phase 1 localizes candidates; Phase 2 resolves native evidence and verifies the task. The figure is conceptual, not an experimental performance result.*

### 3.1 Phase 1 --- computational localization

Phase 1 resolves the query identity, checks encoding and index compatibility, and obtains a candidate set using exact vector scanning, radius search, approximate nearest-neighbor (ANN) retrieval, or a combination of these methods. It may add candidates from explicit structural links, residual alerts, alternative perspectives, and external BUs.

The output is a candidate collection with retrieval provenance, surrogate scores, applicable error-bound information, and an explicit coverage status. Candidate selection is a proposal operation, not a structural commit.

### 3.2 Phase 2 --- native verification

Phase 2 resolves each candidate against the specified native snapshot. It checks task eligibility, alignment, scoring-tree dependencies, supporting and opposing evidence, confidence, and the native comparison result. The resulting candidates may be accepted, rejected, deferred, or returned for further investigation.

A native threshold result can be sound for verified candidates while remaining incomplete if Phase 1 missed other candidates. Soundness and completeness must therefore be reported separately. A native top-$K$ ranking over a restricted candidate set is not necessarily the global native top-$K$ ranking.

### 3.3 Optional Phase 0 --- perspective localization

When the task does not specify a unique perspective, a preceding control operation may select, combine, or propose candidate perspectives. This is a separate method-selection problem and does not redefine the original two phases. Each selected perspective carries its own native semantics, encoding version, and evaluation policy. Cross-perspective aggregation requires a declared task-level rule; raw distances must not be mixed merely because they are numerical.

## 4. Candidate generation and recall

Let $C(q)$ be the Phase 1 candidate set and $T(q)$ the native reference set. Define

$$\operatorname{Recall}_{cand}(q)=\frac{|C(q)\cap T(q)|}{|T(q)|},$$

for nonempty $T(q)$. Empty-target queries are reported separately rather than silently assigned a favorable score. Candidate precision is $|C\cap T|/|C|$ for nonempty $C$.

Candidate recall is especially important because Phase 2 cannot recover a target that it never receives. Candidate precision still matters because false candidates consume native computation. The engineering objective is to reduce the cost of verification while meeting a task-specific recall requirement.

Candidate policies include fixed top-$L$ retrieval, radius retrieval, adaptive expansion, and union with structural or residual-based candidates. Here $L$ is the Phase 1 budget and may exceed the requested final $K$. No fixed oversampling ratio guarantees native recall without additional assumptions.

For ANN retrieval, distinguish the ANN recall against exact vector neighbors from the end-to-end candidate recall against native targets. Excellent ANN recall does not repair a poor encoding; excellent encoding does not repair an index that omits required candidates.

## 5. Distortion-aware threshold localization

Define the signed encoding residual as

$$r_i=D_i-\widehat D_i.$$

Suppose a valid absolute error bound $|r_i|\leq\epsilon_i$ is available for the actual query-candidate pair, native snapshot, and encoding version. Then

$$\max(0,\widehat D_i-\epsilon_i)\leq D_i\leq\widehat D_i+\epsilon_i.$$

Define the lower and upper bounds $\ell_i$ and $u_i$ accordingly. For a threshold $\tau$:

-   If $\ell_i>\tau$, the candidate can be safely excluded on distance grounds.
-   If $u_i\leq\tau$, the candidate satisfies the distance threshold under the stated bound, but may still require native evidence and eligibility checks.
-   Otherwise the candidate is ambiguous and requires native verification.

With a uniform certified bound $\epsilon$, exact radius retrieval at $\tau+\epsilon$ contains every native threshold target, since $D_i\leq\tau$ implies $\widehat D_i\leq\tau+\epsilon$.

This is a conditional mathematical guarantee. A maximum residual measured on training observations is not a certified bound for unobserved pairs, future versions, or newly inserted queries. A probabilistic calibration interval must be labeled probabilistic; it does not authorize deterministic exclusion. If no valid bound exists, radius or top-$L$ retrieval is heuristic, and the system must report that coverage is unverified or use a native fallback.

Pair-specific bounds can improve screening, but computing them for every object may itself be expensive. A conservative global or partition-level bound may be useful when supported by the underlying model. Approximate radius search does not automatically inherit the completeness of exact radius search.

## 6. Distortion-aware native top-K localization

Suppose at least $K$ eligible candidates have been natively verified, and let $b$ be the current $K$th smallest verified native distance. An unverified candidate with a certified lower bound $\ell_i>b$ cannot improve the current top-$K$. Equality must be handled according to the tie policy; a conservative implementation verifies boundary ties.

A sufficient stopping condition for exact native top-$K$ is that every unverified eligible or potentially eligible candidate has a valid lower bound strictly greater than $b$, or has otherwise been safely excluded. This condition applies to the entire search universe, not merely the retrieved ANN candidates.

A possible implementation uses exact vector ordering and a uniform bound. Once the next unseen vector distance exceeds $b+\epsilon$, all subsequent objects can be excluded by the same bound. Without a valid bound or complete ordering, adaptive expansion can still improve empirical recall but cannot certify exactness.

This approach connects the minimax objective of MSCWEA-004 to an operational property: a smaller valid worst-case distortion can narrow the ambiguity band and reduce verification work. A small average distortion alone does not imply such a guarantee.

## 7. Analytical examples

### 7.1 Threshold retrieval with certified error

Consider six synthetic candidates under one perspective. Assume, solely for this example, that a valid uniform bound of 0.08 has been established for all six pairs. The native threshold is 0.30.

  Candidate     Encoded distance   Native distance Native target?
  ----------- ------------------ ----------------- ----------------
  A                         0.12              0.15 Yes
  B                         0.24              0.29 Yes
  C                         0.32              0.27 Yes
  D                         0.36              0.40 No
  E                         0.39              0.34 No
  F                         0.65              0.60 No

An unexpanded vector threshold of 0.30 retrieves A and B, missing C. Candidate recall is $2/3$. Exact radius retrieval at 0.38 retrieves A, B, C, and D, achieving recall $3/3$ with candidate precision $3/4$. Native verification removes D. E and F can be safely excluded because their lower bounds exceed 0.30.

This constructed example illustrates the screening theorem, not measured retrieval performance. A real system must establish the bound independently.

### 7.2 Ranking inversion

Suppose two candidates have encoded distances 0.20 and 0.23 but native distances 0.26 and 0.19, respectively. Retrieving only the first encoded neighbor misses the native best candidate. The signed residuals are +0.06 and -0.04. Even modest distortion can reverse a close ranking. Consequently, native top-$K$ retrieval must account for the distance margin near the decision boundary, not just global average error.

## 8. Cost model and break-even conditions

Let $N$ be the number of eligible or potentially eligible objects, $L$ the number of candidates verified, $c_n$ the average native evaluation cost, and $c_v$ the average vector comparison cost. A simplified full native scan costs $Nc_n$. Exact vector scanning followed by native verification costs approximately

$$Nc_v+Lc_n+C_{overhead}.$$

The two-phase method is beneficial under this model when

$$(N-L)c_n>Nc_v+C_{overhead}.$$

For repeated queries, a more complete accounting over $Q$ queries is

$$C_{total}=C_{build}+C_{update}+\sum_{j=1}^{Q}(C_{query,j}+C_{retrieve,j}+C_{verify,j}+C_{fallback,j}).$$

The cost includes native observations used to build the encoding, index construction, query insertion, evidence resolution, maintenance, communication, and fallback. Cached native observations may substantially reduce the native baseline cost. Native indexing or structural pruning may also outperform an exhaustive scan and must be included as stronger baselines.

As an illustrative calculation, assume $N=10,000$, $L=100$, $c_n=1$ ms, and $c_v=0.002$ ms. A native scan takes 10 seconds under the simplified model; vector scanning plus verification takes 0.12 seconds before overhead, a ratio of approximately 83.3. These are assumed costs, not benchmark measurements. If native distances are cached, query encoding is costly, or the required candidate set is large, the advantage can shrink or disappear.

ANN may reduce retrieval work, but its actual latency, memory, recall, and update cost depend on the index, dimensionality, data distribution, and hardware. No universal sublinear complexity or speedup is claimed.

## 9. Evidence-linked localization contract

A proposed logical interface is:

``` text
LocalizationRequest
  query_utn / query_object_reference
  task_id, perspective_reference, native_snapshot
  encoding_version, index_version
  threshold_or_top_k, eligibility_policy
  candidate_budget, recall_requirement
  coverage_policy, fallback_policy

CandidateRecord
  object_utn, encoded_distance, retrieval_source
  bound_value, bound_type, bound_scope
  native_observation_reference (optional)
  residual_reference (optional)
  verification_status

LocalizationResult
  verified_results, rejected_candidates
  unresolved_candidates, coverage_status
  exclusion_certificate (when available)
  native_evidence_references
  timing_and_cost_record, version_manifest
```

The coverage status distinguishes certified complete, empirically calibrated, heuristic partial, and unresolved coverage. These are proposed interface states, not maturity claims. An exclusion certificate records the applicable bound, search completeness, snapshot, and tie policy. Unvisited objects need not be materialized individually in a large system if the search scope and exclusion rule are reproducibly recorded.

A native observation reference resolves to the applicable CCC definition, alignment, scoring tree, pre-folding observations, evidence, and provenance. A vector score is not itself supporting evidence for a native conclusion. See [SPEC-004](../specs/SPEC-004-Two-Phases-Localization-Contract.md) for the planned normative contract.

## 10. Operational procedure and failure handling

``` text
localize(request):
    resolve query, perspective, and native snapshot
    check encoding and index compatibility
    if incompatible or query representation unavailable:
        use declared native fallback or return unresolved
    retrieve vector candidates under declared coverage policy
    union mandatory structural and residual candidates
    verify candidates against native CCC and evidence
    while coverage requirement is unmet and budget permits:
        expand search or invoke native fallback
        verify newly acquired candidates
    report verified results, unresolved scope, and coverage status
    record residuals and costs for subsequent learning
```

Budget exhaustion must not be represented as successful completeness. A strict coverage request either obtains the required certificate or reports that the requirement could not be met. A best-effort request may return partial results with an explicit limitation.

Version mismatch, unavailable evidence, uncertain UTN resolution, and stale indexes are separate failure categories. A valid cached native result may be reused only when its dependencies remain compatible. Verification should not silently combine observations from incompatible snapshots.

## 11. Residual-driven improvement and perspective governance

A missed native target is a high-value localization residual. Its cause may lie in insufficient encoding dimensions, poor anchor coverage, incompatible perspectives, a stale index, an ANN miss, incorrect native evidence, or an overly restrictive candidate policy. These causes require different remedies.

The proposed learning loop is: detect failure, localize its cause, propose a constrained delta, evaluate against independent native references, and commit or reject under CDE governance. A successful candidate-policy change need not alter native CCC definitions. Conversely, a suspected native defect must be investigated using evidence rather than changed merely to improve vector agreement.

Perspective selection may be learned from task outcomes, but a perspective must not validate itself exclusively using the distances it generated. Independent task outcomes, opposing evidence, and alternative perspectives provide important falsification channels. See [MSCWEA-007](MSCWEA-007-Encoding-Residual-Driven-Structural-Evolution.md) and [MSCWEA-009](MSCWEA-009-Perspective-Governed-Encoding-and-Learning.md).

## 12. Multi-BU and incremental localization

Professional BUs may maintain independent coordinate systems, CCC definitions, and indexes. A query can first localize relevant BUs, then search their local spaces, and finally resolve candidates under a declared native task policy. BU selection is itself a recall-sensitive operation: omitting an entire relevant BU may be more consequential than omitting one word.

Cross-BU candidates should be resolved through UTN identity and compatible evidence or CCC bridges. Coordinates from unrelated spaces cannot be compared directly. A shared coordination space is optional, and its own distortion and coverage must be evaluated.

Incremental encoding can preserve existing computational investments through fixed-base insertion or local re-encoding. However, new observations may invalidate error bounds, alter neighborhoods, or require index updates. A versioned publication protocol should keep native snapshot, encoding, index, and calibration manifest mutually compatible. Local changes require regression tests; global reconstruction remains available when evidence warrants it.

The proposed multi-BU architecture is developed further in MSCWEA-010 through MSCWEA-014. Bidirectional distillation may transfer candidate policies, useful anchors, residual knowledge, or methods without requiring full coordinate-space merge.

## 13. Bottom-up validation roadmap

The initial experiment should use a reproducible synthetic native distance dataset with known target sets, followed by a small evidence-linked UTN dataset. Separate observed fitting pairs, calibration pairs, and held-out query tasks. Avoid using held-out native answers to tune the candidate policy. Compare multiple random seeds and report variability.

  ------------------------------------------------------------------------------------------------------------------------------------------------------------------
  Experiment                          Design and measurement
  ----------------------------------- ------------------------------------------------------------------------------------------------------------------------------
  E1 --- Exact baseline               Exhaustive native reference; exact vector retrieval; native reranking. Measure candidate recall and final ranking agreement.

  E2 --- Distortion                   Compare weighted stress and minimax fitting at matched dimension; measure held-out distortion and boundary misses.

  E3 --- Candidate budget             Sweep top-L and radius expansion; report recall versus native evaluation count and latency.

  E4 --- Certified screening          Use constructed cases with known valid bounds; test threshold and top-K completeness, including ties.

  E5 --- ANN                          Compare exact vector retrieval with ANN at matched end-to-end native recall.

  E6 --- Query insertion              Hold out entire query objects; evaluate anchor cost, ambiguity, distortion, and fallback frequency.

  E7 --- Evolution                    Insert new words and change native observations; measure index maintenance, stale-bound detection, and regression.

  E8 --- Perspective and BU           Compare single-view and multi-view routing, including deliberately misrouted tasks and cross-BU misses.
  ------------------------------------------------------------------------------------------------------------------------------------------------------------------

Report candidate recall, final precision and recall, native top-K agreement, worst and percentile distortion, native evaluations, build and update costs, median and tail latency, memory, fallback frequency, and unresolved coverage. For repeated queries, report amortized cost at several query volumes. Include a cached native baseline and, where applicable, a native structural index baseline.

A proposed MVP acceptance policy is to require zero observed misses in the constructed certified-screening tests and to predeclare a task-specific empirical recall target for heuristic retrieval. Zero observed misses is not proof of general completeness. Any speed comparison must hold the required recall and native acceptance policy fixed. The initial numerical targets and sample sizes should be finalized in the experiment specification, not retroactively selected from favorable results.

See [EX-004](../examples/EX-004-Two-Phases-Localization-and-Recall-Lab.md) and the [MVP validation roadmap](../research/MVP-VALIDATION-ROADMAP.md).

## 14. Falsification and research boundaries

The proposal may fail to deliver useful acceleration when native evaluations are cheap, the query is difficult to encode, the native relation is strongly non-Euclidean, the ambiguity band is wide, or index maintenance dominates. High-dimensional geometry may also reduce the usefulness of distance-based indexing. A single global encoding may obscure specialist neighborhoods or introduce long-tail interference.

These outcomes are legitimate research results. A failed encoding can motivate a different dimension, a specialized plane, native structural indexing, or abandonment of the surrogate for a particular task. It does not automatically establish that the native structure is defective.

The principal testable hypothesis is that an evidence-linked computational surrogate can reduce total localization cost at a specified native recall and verification standard for suitable workloads. A second hypothesis is that explicit residual governance can improve this trade-off over repeated evolution cycles. Neither hypothesis has been empirically established in this release.

## 15. Conclusion

Euclidean-assisted Two-Phases Localization provides a candidate bridge between explicit structural intelligence and efficient numerical retrieval. Its value depends not simply on vector speed, but on the ability to preserve native task semantics, maintain candidate recall, resolve evidence, account for total costs, and learn from failures.

The central engineering principle is to use inexpensive computation to decide where expensive structural intelligence should be applied, without granting the inexpensive approximation authority it has not earned.

**Localize rapidly. Preserve candidate recall. Verify natively. Learn from every missed relationship.**

## Selected foundational references

These are preliminary methodological references, not a comprehensive literature review or evidence of MSCWEA performance.

-   Torgerson, W. S. (1952). Multidimensional scaling: I. Theory and method. *Psychometrika*, 17, 401--419.
-   Kruskal, J. B. (1964). Multidimensional scaling by optimizing goodness of fit to a nonmetric hypothesis. *Psychometrika*, 29, 1--27.
-   Indyk, P., & Motwani, R. (1998). Approximate nearest neighbors: Towards removing the curse of dimensionality. *Proceedings of STOC*, 604--613.
-   Malkov, Y. A., & Yashunin, D. A. (2020). Efficient and robust approximate nearest neighbor search using Hierarchical Navigable Small World graphs. *IEEE Transactions on Pattern Analysis and Machine Intelligence*, 42(4), 824--836.

------------------------------------------------------------------------

**Research status:** Proposed architecture, conditional mathematical results, and synthetic analytical examples. No runtime benchmark or empirical validation is claimed.\
**Next paper:** [MSCWEA-007 --- Encoding Residual-Driven Structural Evolution](MSCWEA-007-Encoding-Residual-Driven-Structural-Evolution.md).
