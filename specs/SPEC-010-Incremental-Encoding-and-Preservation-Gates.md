# SPEC-010 — Incremental Encoding and Preservation Gates

**Series:** Metric Space CCC Words Encoding and Applications (MSCWEA)  
**Authors:** Sizhe Tan & GPT-Obot  
**Release:** v0.1.0  
**Status:** Candidate engineering specification; open validation  
**License:** Apache-2.0

## 1. Purpose and scope

This specification defines the controlled evolution of an existing CCC Euclidean Encoding artifact when new UTN objects, native observations, evidence, perspectives, or distilled intelligence become available. It operationalizes [MSCWEA-013](../papers/MSCWEA-013-Incremental-Encoding-Long-Tail-and-Intelligence-Preservation.md) and supports the multi-population scaling hypothesis in [MSCWEA-014](../papers/MSCWEA-014-Multi-Population-Intelligence-Scaling-and-Evolution.md).

The central contract is **Incremental by Default, Reconstruction by Evidence, Preservation Before Commitment**. Incremental operation is a preferred candidate strategy, not a guarantee of optimality. A qualified global reconstruction may outperform incremental maintenance and must remain available as a challenger.

The terms MUST, MUST NOT, SHOULD and MAY express proposed normative requirements within this specification. They do not assert conformance of an existing implementation. Native CCC authority remains with the relevant BU. This contract does not replace existing UTN, Subject-SOS or CDE specifications.

## 2. Evolution input and immutable baseline

An evolution request MUST identify the Base BU, immutable baseline manifest, comparison context, target scope, incoming Delta, provenance, resource budget and preservation policy. Inputs MAY originate from native observation updates, active evidence acquisition, residual investigations, or the Base–Guest protocol in [SPEC-009](SPEC-009-Base-Guest-Distillation-Protocol.md).

The baseline manifest MUST resolve native observations, perspective versions, folding policy, encoding coordinates, residual registry, search index, qualified bounds and protected capability tests. A change in any dependency MUST trigger impact analysis. A changed CCC definition is not merely an additional training observation: its semantic compatibility must be established before reuse.

Unchanged observations MAY be reused only when their identities, comparison contexts, evidence dependencies and qualification remain valid. Missing observations MUST NOT be interpreted as zero distance. Guest values MUST NOT overwrite native values without independent authorization and validation.

## 3. Four levels of evolution

![Incremental growth and long-tail branching](../figures/Fig-011-Incremental-Growth-and-Long-Tail-Branching.png)

*Figure: proposed incremental growth and branching architecture; not an empirical result.*

| Level | Strategy | Required scope |
|---|---|---|
| L1 | Fixed-base insertion | Existing coordinates remain fixed; fit new objects and update affected artifacts. |
| L2 | Local re-encoding | Adjust an explicitly declared subset; preserve external anchors or qualify their movement. |
| L3 | Professional branching | Establish an independently governed candidate BU or perspective with qualified bridges. |
| L4 | Controlled global reconstruction | Refit the declared encoding scope and requalify all affected capabilities. |

These are alternatives, not mandatory maturity stages. L3 may be appropriate before L2; L4 may be selected directly when the comparison context changes fundamentally. L1 and L2 correspond to the first two assimilation strategies of SPEC-009; L4 corresponds to controlled global re-encoding. L3 is a branching disposition rather than compulsory assimilation into the Base.

Selection MUST record the alternatives considered, reasons, expected benefits, risks and budget. Failure of one strategy does not authorize a less constrained strategy automatically.

## 4. Incremental encoding contract

Let $O$ denote existing objects and $N$ new objects, with qualified observations $D_{ij}$ and nonnegative optimization weights $q_{ij}$. For L1, existing coordinates $x_i$, $i\in O$, are fixed. A candidate objective is

$$
\min_{\{x_j:j\in N\}} \sum_{(i,j)\in\Omega_\Delta}q_{ij}(D_{ij}-\|x_i-x_j\|_2)^2,
$$

where $\Omega_\Delta$ includes qualified observations involving new objects. A minimax objective or explicit critical-pair constraints MAY replace or supplement weighted stress under [SPEC-002](SPEC-002-Euclidean-Encoding-and-Distortion-Contract.md).

The optimizer MUST report convergence status, residuals, observation coverage and unresolved constraints. Sparse anchors may leave multiple equally valid placements. A successful fit MUST NOT imply that unobserved relations have been verified. New objects with insufficient evidence MAY remain unplaced or provisional.

For L2, let $S$ be the movable subset. All observations incident to $S$, including boundary edges, MUST be considered in impact analysis. Coordinates outside $S$ remain fixed under the declared frame. Local coordinate changes can nevertheless affect global neighbor rankings and search results; evaluation MUST cover those dependencies rather than only the moved points.

## 5. Preservation policy and hard gates

Intelligence preservation is not coordinate preservation. The protected object is qualified structural and operational capability. Coordinates may move if the relevant capability remains qualified; unchanged coordinates do not guarantee preservation when new candidates compete for retrieval positions.

The following candidate gate registry applies to each proposed Delta. Thresholds and evaluation sets MUST be declared before candidate selection, versioned and justified by task requirements.

| Gate | Required check |
|---|---|
| P1 Native integrity | No unauthorized modification of native observations, identity or provenance. |
| P2 Critical CCC | Protected pair errors remain within their declared absolute and regression limits. |
| P3 Localization | Protected queries satisfy recall, coverage and task-specific ranking requirements. |
| P4 Task capability | Qualified operational tasks meet their acceptance thresholds. |
| P5 Evidence resolution | Native evidence, alignment, scoring tree and explicit leftovers remain resolvable. |
| P6 Perspective and diversity | No unauthorized folding of incompatible perspectives or loss of protected specialist capability. |
| P7 Computational validity | Bounds, indexes, frame and artifact dependencies are current or explicitly disabled. |
| P8 Reversibility | Baseline and dependency-aware recovery plan are available and tested to the required level. |

For a protected loss metric $L_t$ (lower is better), require both

$$L_t(E')\le b_t,\qquad L_t(E')-L_t(E_0)\le\tau_t.$$

Here $b_t$ is an absolute limit and $\tau_t$ a permitted regression. For a higher-is-better metric, reverse the inequalities appropriately. For critical pairs, the loss may be absolute encoding error; for localization it may be $1-\mathrm{Recall@K}$ under a fixed query and relevance definition. Changes in the candidate universe MUST be accounted for explicitly.

Each gate returns PASS, FAIL, NOT_ASSESSED or NOT_APPLICABLE with a reason and evidence references. NOT_APPLICABLE requires an authorized scope justification. Mandatory gates with FAIL or NOT_ASSESSED MUST block operational publication. Aggregate improvements MUST NOT compensate for a failed hard gate. Changing the protection policy requires a separate authorized revision; thresholds MUST NOT be relaxed retrospectively to admit a preferred candidate.

## 6. Long-tail localization and professional branching

Long-tail status is relative to a BU, task distribution, perspective and time window. Low frequency is neither low value nor evidence of irrelevance. A rare relationship may be critical to safety or central to another specialist BU.

The system SHOULD monitor residual concentration, observation sparsity, core-task regression, repeated failed assimilation, incompatible perspectives and the cost of maintaining new regions. These signals MAY trigger investigation under [SPEC-005](SPEC-005-Residual-Localization-and-CDE-Operators.md), but MUST NOT directly authorize deletion or branching.

A branching proposal MUST identify its membership rationale, retained native references, candidate capability, ownership, evaluation suite and bridge policy. The Base MUST retain appropriate resolution paths to transferred or shared objects. Overlapping membership is allowed; branching does not require exclusive partitioning. The new BU remains a candidate until independently qualified. A failed branch MAY remain archived or externally callable without being promoted to operational status.

Long-tail-induced core degradation is a testable hypothesis, not a universal property of embeddings. A sufficiently expressive joint model may preserve or improve both core and tail capabilities.

## 7. Observation reuse and lifecycle economics

For $n$ existing and $m$ new objects, a complete unordered symmetric pair set adds

$$nm+\frac{m(m-1)}2$$

possible pairs. The $n(n-1)/2$ old pairs need not be recomputed if their native dependencies remain valid. Sparse acquisition can reduce new native comparisons further, but may introduce unresolved coverage and selection bias.

The cost of an evolution strategy MUST include native evidence acquisition, optimization, index maintenance, validation, storage, coordination, rollback preparation and expected operational cost over a declared horizon. Reusing native observations does not imply that embedding optimization itself is local or inexpensive.

A candidate economic measure is $\Delta U/C_{life}$, where $\Delta U$ is independently validated task utility gain and $C_{life}>0$ is total lifecycle cost. Utility weights and evaluation horizon MUST be declared. Report the underlying gains and costs separately; do not rank incomparable utility scales without qualification. Feasibility and preservation gates precede economic ranking.

## 8. Candidate data contract

The following YAML illustrates a proposed logical schema, not a finalized serialization standard. References resolve immutable artifacts; example identifiers are synthetic.

```yaml
evolution_request:
  request_id: EV-001
  base_bu_ref: BU-A@7
  baseline_manifest_ref: MAN-A@7
  context_ref: CTX-A@3
  incoming_delta_refs: [DELTA-NEW-01]
  provenance_refs: [PROV-01]
  strategy_candidates: [L1, L2, L3, L4]
  selected_strategy: L1
  movable_utn_refs: [UTN-X@1]
  protected_policy_ref: PRES-A@2
  evaluation_suite_ref: TEST-A@4
  budget_ref: BUDGET-01
  candidate_manifest_ref: MAN-A-CAND@8
  impact_report_ref: IMPACT-01
  residual_registry_ref: RES-CAND-01
  gate_results:
    - gate_id: P2
      status: NOT_ASSESSED
      evidence_refs: []
  unresolved_refs: [LEFTOVER-01]
  rollback_plan_ref: RB-01
  lifecycle_state: CANDIDATE
  authorization_ref: null
```

A complete evaluation report MUST include every applicable gate, baseline and candidate measurements, thresholds, evaluation coverage, numerical tolerances, failure reasons and cost records. The illustrative partial gate list above cannot authorize publication.

## 9. Lifecycle and dependency governance

Proposed lifecycle: CANDIDATE → EVALUATING → QUALIFIED → COMMITTED. Alternative dispositions include REJECTED, DEFERRED, SUPERSEDED and ROLLED_BACK. Qualification is scoped to the exact candidate manifest, baseline, policy and evaluation suite. Changing any of these invalidates the affected qualification.

The coordinator MUST stage candidate artifacts separately from operational artifacts. Impact analysis MUST identify native, perspective, computational and downstream capability dependencies. A stale certified bound MUST NOT be used for safe exclusion; a stale index MUST be rebuilt, updated with verified coverage, or bypassed. Partial results MUST disclose unresolved scope under [SPEC-004](SPEC-004-Two-Phases-Localization-Contract.md).

The MVP SHOULD use immutable snapshots and an atomic manifest switch, consistent with [SPEC-008](SPEC-008-Reversible-Merge-and-Compatibility-Gates.md). Commit MUST verify that the active baseline has not changed since evaluation. Concurrent changes require rebase and revalidation rather than silent overwrite.

## 10. Rollback and independent learning preservation

Rollback MUST restore a consistent operational manifest and disable incompatible derived artifacts. The baseline, candidate, failed tests, provenance and explicit leftovers SHOULD remain available for investigation, subject to applicable retention and access rules.

Later independently validated native observations or methods MUST NOT be silently discarded merely because an encoding is rolled back. They require dependency analysis and, where compatible, replay into a new candidate against the restored baseline. A rollback is not proof that all intelligence acquired during the failed evolution was invalid.

External actions that cannot be reversed by a manifest switch require separate compensation or explicit exclusion from the reversible transaction scope. This MVP does not claim distributed transactional guarantees.

## 11. Periodic batch challenger and method learning

Incremental evolution can accumulate path dependency, anchor bias and missed global organization opportunities. A periodic or residual-triggered batch challenger SHOULD compare an independently constructed L4 candidate with the current incremental artifact under the same qualified native observations, protected tasks, resource accounting and evaluation policy.

A challenger MUST NOT automatically replace the operational artifact. It must pass preservation and authorization gates. Challenger results, including negative results, become evidence for learning strategy selection. The strategy learner MAY propose future L1–L4 choices but cannot change mandatory gates or commit authority.

Useful learning features include observation density, residual topology, new-object ratio, anchor coverage, core/tail task mix, past strategy outcomes and actual lifecycle costs. Holdout tasks and temporally separated evaluation SHOULD reduce overfitting to the strategy selection process.

## 12. Control algorithm and API

```text
EVOLVE(request):
    baseline = resolve_immutable_manifest(request.baseline)
    validate_context_provenance_and_authority(request, baseline)
    policy = resolve_frozen_preservation_policy(request)
    for strategy in budgeted_candidate_strategies(request):
        candidate = stage(strategy, baseline, request.delta)
        impact = analyze_dependencies(candidate, baseline)
        refresh_or_disable_affected_artifacts(candidate, impact)
        report = evaluate(candidate, baseline, policy)
        archive_candidate_and_report(candidate, report)
        if all_mandatory_gates_pass(report):
            retain_as_qualified_candidate(candidate, report)
    selected = select_qualified_candidate_or_defer()
    if selected exists and authorized(selected):
        compare_and_switch_manifest(baseline, selected)
    return disposition_with_evidence_and_leftovers()
```

Proposed operations: `plan_evolution`, `stage_candidate`, `evaluate_preservation`, `compare_strategies`, `qualify_candidate`, `commit_evolution`, `rollback_evolution`, `run_batch_challenger` and `resolve_evolution_report`.

Failures MUST be explicit. Candidate codes include `CONTEXT_MISMATCH`, `INSUFFICIENT_ANCHORS`, `PRESERVATION_FAILED`, `GATE_NOT_ASSESSED`, `STALE_BOUND`, `STALE_BASELINE`, `BUDGET_EXHAUSTED`, `ROLLBACK_UNAVAILABLE` and `UNAUTHORIZED_COMMIT`. A failed or deferred request MUST NOT mutate the operational manifest.

## 13. Analytical conformance fixtures

**Fixture A — Fixed insertion and incompatible distances.** Existing one-dimensional coordinates are $x_A=0$ and $x_B=2$. A new object has native distances $D_{AX}=D_{BX}=1$. Placement at $x_X=1$ achieves zero error without moving the Base. If both target distances are instead 0.5, the triangle inequality forces the maximum absolute error to be at least 0.5 with the Base fixed. The midpoint attains that bound. A required error limit of 0.2 therefore cannot be met by L1; the system must defer or investigate other strategies, not silently modify the native observations.

**Fixture B — Aggregate gain versus protected regression.** A candidate lowers overall RMSE from 0.20 to 0.12 but reduces protected Recall@10 from 0.98 to 0.90. If the minimum recall is 0.95 and maximum permitted regression is 0.02, P3 fails both conditions. The candidate is not publishable despite its aggregate gain.

**Fixture C — Pair reuse.** With 100 existing and 10 new objects, 4,950 old pairs and 1,045 additional possible pairs produce 5,995 total pairs. Reuse of all old observations is permitted only under unchanged qualified dependencies. These counts are analytical, not measured runtime savings.

## 14. Bottom-up conformance tests

The following tests define expected behavior; none is reported as executed.

| ID | Fixture or condition | Expected result |
|---|---|---|
| T01 | Valid L1 insertion, Fixture A first case | Zero error; old coordinates unchanged. |
| T02 | Incompatible L1 targets, Fixture A second case | Report infeasibility of 0.2 error limit. |
| T03 | Missing new-pair observation | Unknown remains explicit, not zero. |
| T04 | Insufficient anchor coverage | Provisional placement or deferral. |
| T05 | L2 move changes boundary distance | Boundary impact included in validation. |
| T06 | New object displaces protected neighbor | Re-evaluate protected retrieval. |
| T07 | Aggregate gain with recall regression, Fixture B | P3 FAIL; no commit. |
| T08 | Mandatory gate not assessed | Publication blocked. |
| T09 | Threshold relaxed after candidate evaluation | Require separate policy revision and revalidation. |
| T10 | Old observation dependencies unchanged | Permit reuse. |
| T11 | CCC or perspective dependency changed | Invalidate affected reuse qualification. |
| T12 | Pair counts, Fixture C | Return 1,045 new and 5,995 total pairs. |
| T13 | Rare but protected critical relation | Retain protection regardless of frequency. |
| T14 | Long-tail residual cluster detected | Investigation only; no automatic branch. |
| T15 | Branch candidate lacks qualified capability | No operational promotion. |
| T16 | Guest payload attempts native overwrite | Reject unauthorized mutation. |
| T17 | Encoding update invalidates certified bound | Disable bound until requalified. |
| T18 | Search index omits inserted object | Block affected complete-search claim. |
| T19 | Active baseline changed before commit | Reject stale commit; rebase and revalidate. |
| T20 | Rollback with later independent observation | Preserve record and assess compatible replay. |
| T21 | Batch challenger passes all gates | Eligible for authorized selection, not automatic commit. |
| T22 | Budget exhausted before qualification | Defer; preserve explicit leftovers and baseline. |

## 15. MVP boundary and related specifications

The proposed first implementation uses a CPU-based weighted-stress or minimax solver, two small professional BUs, fixed-version perspectives, immutable local manifests and exact vector search. L1 and L2 are the first executable strategies; L3 and L4 may initially be controlled offline experiments. Distributed orchestration, autonomous perspective generation and learned strategy selection remain later research steps.

Validation SHOULD compare full batch reconstruction, fixed insertion, local adjustment and branching under matched observation budgets and task suites. Record core and tail performance, critical-pair distortion, candidate recall, native comparison cost, optimizer cost, validation cost and rollback integrity. Report negative transfer and failed preservation tests, not only successful growth. See [EX-010](../examples/EX-010-Incremental-Encoding-and-Long-Tail-Branching-Lab.md), [MVP validation roadmap](../research/MVP-VALIDATION-ROADMAP.md) and [falsification registry](../research/FALSIFICATION-AND-NEGATIVE-RESULTS.md).

This contract depends on [SPEC-001](SPEC-001-UTN-CCC-Distance-Observation-Schema.md), [SPEC-002](SPEC-002-Euclidean-Encoding-and-Distortion-Contract.md), [SPEC-005](SPEC-005-Residual-Localization-and-CDE-Operators.md), [SPEC-006](SPEC-006-Perspective-View-Lifecycle-and-Rollback.md), [SPEC-007](SPEC-007-Encoding-BU-and-Cross-BU-Bridge-Interfaces.md), [SPEC-008](SPEC-008-Reversible-Merge-and-Compatibility-Gates.md) and [SPEC-009](SPEC-009-Base-Guest-Distillation-Protocol.md). Interface names, gate identifiers and thresholds are candidate design decisions; formal cross-specification conformance and runtime testing remain open.

> Grow incrementally. Preserve qualified intelligence. Branch when diversity has value. Reconstruct when evidence justifies it.
