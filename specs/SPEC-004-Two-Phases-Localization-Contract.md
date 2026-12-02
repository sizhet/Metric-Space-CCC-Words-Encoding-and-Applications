# SPEC-004 — Two-Phases Localization Contract

**Series:** Metric Space CCC Words Encoding and Applications (MSCWEA)  
**Authors:** Sizhe Tan & GPT-Obot  
**Release:** v0.1.0  
**Status:** Proposed specification; conformance and runtime validation pending  
**License:** Apache-2.0

## 1. Purpose and normative scope

This specification operationalizes [MSCWEA-006](../papers/MSCWEA-006-Euclidean-Assisted-Two-Phases-Localization.md). It defines a computational candidate localization phase followed by native CCC verification, with optional perspective localization before both phases. Its primary engineering objective is to reduce expensive native comparisons without silently sacrificing qualified answers.

MUST and SHALL indicate requirements of this proposed contract; SHOULD indicates a recommended default; MAY indicates an optional capability. No implementation conformance is asserted. SPEC-001 governs native observations, SPEC-002 governs encoding and distortion qualification, and SPEC-003 governs evidence-linked graph operations. This specification introduces logical adapter fields rather than amendments to UTN or Subject-SOS.

![Euclidean-assisted two-phases localization](../figures/Fig-004-Euclidean-Assisted-Two-Phases-Localization.png)

*Conceptual architecture, not a measured performance result.*

## 2. Task and comparison scope

A request MUST pin a query identity or explicitly qualified query object, a finite eligible universe $U$, a native snapshot, comparison context, perspective revision, CCC definition, alignment and folding policy, distance scale, and task type. The MVP uses comparable nonnegative symmetric scalar distances with smaller values preferred. A native score with the opposite ordering requires an explicit adapter. Directional and multi-criteria tasks require separate qualification; they MUST NOT be silently reduced to symmetric distances.

Supported tasks are inclusive threshold retrieval ($D(q,i)\le T$) and native top-$K$ retrieval. The query's own identity is excluded by default, not all distinct identities at zero distance. Eligibility restrictions MUST be recorded before candidate generation. Unknown native comparisons are not negative matches.

For exactness, the universe and native evaluator must be sufficiently defined to determine the requested result. An exact result is exact relative to this declared task, not a claim of objective semantic truth.

## 3. Phase 0 — Optional Perspective Localization

A caller MAY supply a fixed qualified perspective. Otherwise Phase 0 selects, proposes or calls candidate perspectives using the task, subject and scope. Each selected perspective MUST have an independent context and version. Experimental perspectives MUST remain labeled as such.

Multi-perspective retrieval MAY union candidates by UTN identity while preserving every originating context. Native scores from incomparable contexts MUST NOT be pooled into a single ranking without a qualified combination policy. Unsearched perspectives and selection uncertainty MUST remain explicit leftovers. Perspective selection is governed by [SPEC-006](SPEC-006-Perspective-View-Lifecycle-and-Rollback.md), not by proximity alone.

## 4. Phase 1 — Computational candidate localization

Phase 1 consumes a qualified computational encoding and compatible search index. Display projections MUST NOT substitute for computational coordinates. For a query coordinate $x_q$ and object coordinate $x_i$,

$$\widehat D(q,i)=\lVert x_q-x_i\rVert_2.$$

An out-of-sample query requires a declared insertion or query encoding procedure. Bounds established for training pairs MUST NOT be inherited automatically by new queries. Missing coordinates, disconnected components without qualified relative placement, stale indexes and incompatible frames MUST trigger fallback or explicit unresolved status.

Candidate generation MAY use exact vector scanning, range search, ANN, graph traversal, cross-BU calling or combinations. The candidate set $C\subseteq U$ MUST be deduplicated by identity, retaining provenance. The system MUST distinguish generated candidates, certified exclusions and unresolved omissions. An ANN result is not a certificate that omitted objects are outside a radius.

## 5. Distortion qualification and safe threshold exclusion

For a valid deterministic pair bound $\epsilon_i\ge0$ satisfying

$$|D(q,i)-\widehat D(q,i)|\le\epsilon_i,$$

define

$$L_i=\max(0,\widehat D(q,i)-\epsilon_i),\qquad H_i=\widehat D(q,i)+\epsilon_i.$$

Then $L_i\le D(q,i)\le H_i$. For an inclusive threshold $T$, exclusion is safe only when $L_i>T$. Equality MUST remain eligible. If $H_i\le T$, the object is a certified distance match under the bound, but the native evidence resolution required by this contract still occurs in Phase 2.

With a common certified bound $\epsilon$, a complete vector range query of radius $T+\epsilon$ contains all native threshold matches in its qualified coverage. Objects outside coverage MUST be evaluated separately or marked unresolved. Floating-point errors MUST be accounted for by conservative outward rounding or a documented numerical margin.

SPEC-002 distinguishes observed maximum, empirical estimate, statistical bound and certified bound. Only a valid certified bound with matching scope, query, context and revisions supports deterministic exclusion. Statistical guarantees MAY support a separately labeled probabilistic mode with declared assumptions and joint failure probability; marginal confidence levels alone do not certify a whole result set.

## 6. Adaptive native top-K localization

Let $K>0$. After verifying at least $K$ eligible objects, let $\tau$ be the $K$th smallest verified native distance. A remaining object can be safely excluded when its certified lower bound satisfies $L_i>\tau$. Objects with $L_i=\tau$ MUST be evaluated unless a qualified tie-breaking proof establishes that they cannot change the answer.

Before $K$ verified distances exist, no finite cutoff is justified by the incumbent ranking. The controller SHOULD prioritize low lower bounds, expanding candidates adaptively. Objects lacking a bound are treated as having lower bound zero for the nonnegative MVP, not as having infinite distance.

Exact termination requires every remaining object to be certified excluded or otherwise resolved under the task contract. If $K$ exceeds the number of eligible objects, return all resolved eligible objects and report unresolved objects separately. A deterministic tie policy, such as stable UTN identifier order, MUST be pinned. ANN top-$K$ alone does not establish native top-$K$.

## 7. Phase 2 — Native CCC verification

For each candidate, the verifier MUST resolve the native observation or invoke the authorized native evaluator under the pinned comparison context. It MUST return distance or explicit missing/conflict status, observation revision, pre-folding reference, alignment and scoring-tree references where applicable, evidence provenance, confidence and uncertainty. Evidence unavailable to the caller MUST be labeled as restricted or unavailable, not fabricated.

Native evaluation can include supporting and opposing evidence under Two-Ways CCC. The evaluator MUST NOT change native observations merely to agree with vector proximity. New observations or structural corrections require a separately governed Delta. A computational candidate may be rejected, accepted under the task policy, or deferred. An unavailable comparison is deferred rather than silently rejected.

A result with native-verified candidates can still be incomplete: verification quality and candidate coverage are independent properties.

## 8. Request and result schema

The following YAML is a proposed logical adapter fixture, not an executed request or measured output. References are illustrative.

```yaml
schema_version: '0.1.0'
request_id: loc:demo:001
query_ref: utn:demo:q
universe_ref: universe:demo:001
native_snapshot_ref: snapshot:demo:001
context_ref: context:demo:001
perspective_ref: perspective:demo:001@1
task:
  type: threshold
  threshold: 0.5
  inclusive: true
  exclude_query_identity: true
  distance_unit: normalized_ccc_unit
phase_1:
  encoding_ref: enc:demo:001@1
  index_ref: index:demo:001@1
  bound_ref: bound:demo:001@1
  strategy: complete_range
  fallback: native_scan
phase_2:
  evaluator_ref: evaluator:demo:001@1
  evidence_policy_ref: policy:demo:001
execution:
  requested_guarantee: deterministic_complete
  native_call_budget: 100
  on_budget_exhaustion: return_partial
```

```yaml
request_id: loc:demo:001
execution_status: not_run
achieved_guarantee: not_assessed
snapshot_ref: snapshot:demo:001
candidate_manifest_ref: null
verified_matches_ref: null
verified_nonmatches_ref: null
certified_exclusions_ref: null
unresolved_manifest_ref: null
bound_qualification_ref: null
native_verification_log_ref: null
residual_log_ref: null
cost_report_ref: null
```

A completed execution MUST replace null manifests with resolvable references or explicit empty collections. Every exclusion certificate MUST record the object or covered partition, bound reference, numerical lower bound, cutoff, and revision dependencies. Candidate records MUST identify generation strategy and native verification state.

## 9. Execution controller and stopping rules

```text
localize(request):
    pin_and_validate_scope(request)
    select_or_resolve_perspective_if_needed()
    qualify_encoding_index_and_bounds()
    partition_universe_by_coverage()
    C = generate_initial_candidates()
    verify_native(C, within_budget=True)
    while unresolved_objects_exist():
        cutoff = threshold_or_verified_kth_distance()
        certify_exclusions_where_valid(cutoff)
        if no_unresolved_objects(): break
        if budget_exhausted(): break
        batch = choose_next_unresolved_batch()
        verify_native(batch, within_budget=True)
    return audited_result_with_achieved_guarantee()
```

The controller MUST make progress or terminate explicitly. In deterministic mode, heuristic generation MAY prioritize work but MUST NOT replace complete coverage accounting. A native scan is the correctness fallback when qualified exclusion is unavailable, provided the evaluator and budget permit it. A stale dependency discovered during execution MUST invalidate affected certificates or restart against a coherent snapshot; results from different revisions MUST NOT be mixed silently.

## 10. Coverage, recall and lifecycle economics

Let $G$ be the native ground-truth answer set for an independently evaluated benchmark, and $C$ the Phase 1 candidate set. Define

$$\mathrm{CandidateRecall}=\frac{|C\cap G|}{|G|},\qquad
\mathrm{CandidatePrecision}=\frac{|C\cap G|}{|C|}.$$

Zero denominators MUST be reported as not applicable, with empty-set counts separately recorded. Final answer recall and precision MUST be measured independently. Ground truth MUST NOT be inferred from the same approximate index being evaluated. Benchmark reports SHOULD stratify by perspective, long-tail membership, query novelty and residual magnitude.

A lifecycle comparison SHOULD include index construction, encoding, updates, query encoding, vector search, native verification, evidence resolution, fallback and maintenance. For $Q$ queries, a simple accounting model is

$$C_{two}=C_{build}+C_{update}+\sum_{q=1}^{Q}(C_{query,q}+C_{search,q}+C_{verify,q}+C_{audit,q}).$$

Compare against the same tasks and quality requirements under native-only evaluation. A speedup at lower recall is not evidence of equivalent-quality acceleration. Report latency distributions, native calls, memory, coverage and amortization horizon.

## 11. Residual learning and incremental maintenance

For verified pairs with compatible vector estimates, record $R_i=D(q,i)-\widehat D(q,i)$ under SPEC-002. Missed candidates found by independent audit SHOULD generate residual investigation records. A miss may originate in encoding distortion, index approximation, query insertion, stale dependencies, perspective selection or native evidence gaps. These causes MUST remain distinguishable.

Residuals MAY trigger active evidence acquisition, candidate expansion policy learning, local re-encoding, BU branching or perspective review under [SPEC-005](SPEC-005-Residual-Localization-and-CDE-Operators.md). They MUST NOT automatically authorize native structural changes.

Incremental insertion or revision MUST invalidate affected indexes, coverage manifests and bound certificates until requalified. Cross-BU results MUST retain source context and bridge provenance; a foreign coordinate distance is not a native score in the receiving BU. A shared identity alone does not establish coordinate compatibility.

## 12. API and failure semantics

| Operation | Contract |
|---|---|
| `prepare_localization` | Resolve scope and dependencies; return qualification report. |
| `generate_candidates` | Return candidates, strategy and coverage manifest. |
| `verify_candidates` | Return native results and evidence references. |
| `expand_candidates` | Continue from an immutable execution checkpoint. |
| `certify_exclusions` | Produce scope-qualified certificates only. |
| `finalize_localization` | Return results, unresolved set and achieved guarantee. |
| `audit_localization` | Compare against independently evaluated native benchmark. |

Proposed failure codes include `CONTEXT_MISMATCH`, `STALE_INDEX`, `BOUND_NOT_QUALIFIED`, `QUERY_NOT_ENCODED`, `NATIVE_EVIDENCE_UNAVAILABLE`, `BUDGET_EXHAUSTED`, `PERSPECTIVE_UNRESOLVED`, and `SNAPSHOT_CONFLICT`. Failures MUST include affected scope and permitted recovery. A missing bound is not necessarily fatal: native fallback remains available. An achieved guarantee is one of deterministic complete, qualified probabilistic, heuristic partial, or not assessed. Execution status is separate from guarantee. No partial response may be labeled complete merely because its budget was consumed.

## 13. Analytical conformance fixtures

### A. Inclusive threshold and uncovered object

Let $T=0.5$ and a certified error bound of $0.1$ apply to A, B and C only.

| Object | Vector distance | Native distance (fixture oracle) | Required action |
|---|---:|---:|---|
| A | 0.40 | 0.45 | Verify; match |
| B | 0.60 | 0.50 | Verify; boundary match |
| C | 0.72 | 0.65 | Certified exclusion |
| D | 0.90 | 0.30 | Native fallback; match |

D is deliberately outside bound coverage. A complete range search of radius 0.60 over the covered set plus native fallback for D returns A, B and D. Excluding D using the bound would be incorrect. Native distances in the table are synthetic oracle values, not information available to Phase 1.

### B. Adaptive top-K and ranking inversion

Let $K=1$ and certified error $0.2$. A has vector distance 0.30 and native distance 0.48; B has 0.40 and 0.25; C has 0.70 and 0.60. Verifying A establishes cutoff 0.48. B has lower bound 0.20 and cannot be excluded. After verifying B, cutoff becomes 0.25. C has lower bound 0.50 and can be excluded. B is the native nearest neighbor despite A being the vector nearest neighbor.

## 14. Bottom-up conformance tests

All tests below are proposed, not executed. Fixtures MUST pin their snapshots and expected outcomes.

| ID | Test | Expected outcome |
|---|---|---|
| CT-01 | Exact threshold boundary | Retain equality at the expanded radius. |
| CT-02 | Certified exclusion | Exclude only when lower bound strictly exceeds cutoff. |
| CT-03 | Observed maximum used as certificate | Reject deterministic exclusion. |
| CT-04 | ANN misses a radius member | Do not certify completeness without recovery. |
| CT-05 | Query outside bound coverage | Fallback or explicit unresolved status. |
| CT-06 | Missing coordinate | Preserve eligible object in coverage ledger. |
| CT-07 | Native comparison unavailable | Defer; do not label nonmatch. |
| CT-08 | Ranking inversion | Recover B in fixture B. |
| CT-09 | Top-K ties | Resolve under pinned tie policy. |
| CT-10 | Fewer than K eligible objects | Return available verified objects with coverage status. |
| CT-11 | Budget exhausted | Return partial and unresolved manifest. |
| CT-12 | Stale index or changed folding | Invalidate affected certificates. |
| CT-13 | Incomparable perspectives | Preserve separate native rankings. |
| CT-14 | Display coordinates substituted | Reject computational qualification. |
| CT-15 | Empty oracle answer set | Report recall as not applicable. |
| CT-16 | Distinct UTNs at zero distance | Preserve both identities. |
| CT-17 | Native evidence trace | Resolve observation, alignment and evidence or explicit restriction. |
| CT-18 | Residual-driven correction | Produce investigation, not unauthorized native mutation. |

MVP acceptance requires passing applicable deterministic fixtures before runtime performance claims. The first implementation SHOULD compare exact vector scanning and native-only scanning before introducing ANN, automated perspective selection or distributed BU coordination. [EX-004](../examples/EX-004-Two-Phases-Localization-and-Recall-Lab.md) supplies the planned experimental entry point.

## 15. Conclusion and open validation

Two-Phases Localization separates computational discovery from native structural judgment. Its engineering value depends on maintaining a visible accounting of candidate coverage, qualified exclusion, native verification and unresolved work. The proposed interfaces, failure codes and guarantee labels require formal conformance review with existing SI contracts. No runtime, latency benchmark or empirical recall result is supplied here.

The central contract is:

> Localize rapidly. Preserve candidate recall. Verify natively. Account for every unresolved relationship.

Related specifications: [SPEC-001](SPEC-001-UTN-CCC-Distance-Observation-Schema.md), [SPEC-002](SPEC-002-Euclidean-Encoding-and-Distortion-Contract.md), [SPEC-003](SPEC-003-Evidence-Linked-Graph-Operations.md), and [SPEC-010](SPEC-010-Incremental-Encoding-and-Preservation-Gates.md).

---

*MSCWEA v0.1.0 — Specification-first research · Open validation · Apache-2.0*
