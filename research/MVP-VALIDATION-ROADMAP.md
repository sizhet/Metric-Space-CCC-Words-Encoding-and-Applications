# MSCWEA — MVP Validation Roadmap

**Series:** Metric Space CCC Words Encoding and Applications (MSCWEA)  
**Authors:** Sizhe Tan & GPT-Obot  
**Release:** v0.1.0  
**Status:** Proposed engineering roadmap; open validation  
**License:** Apache-2.0

![MSCWEA research grand map](../figures/Fig-001-MSCWEA-Research-Grand-Map.png)

## 1. Purpose and engineering position

This roadmap translates the MSCWEA research program into small, independently testable engineering increments. It does not announce a completed runtime, measured scalability, or qualified production capability. Its purpose is to establish a credible path from explicit CCC observations to growing structural intelligence, while retaining the evidence, limitations, and counterexamples encountered along that path.

The first deliverable is not a general intelligence platform. It is a reproducible native-to-computational-to-native loop: register a relation, encode it, localize a candidate, inspect its evidence, verify it natively, and record the remaining residual. Each later increment must preserve this loop.

The governing principles are **Spec-First, Conformance Before Runtime, Bottom-Up Validation, Explicit Leftover, and Collective Learning**. The Euclidean representation is a computational surrogate, not an authority over native evidence. A successful synthetic fixture is not evidence of general workload superiority.

Companion governance documents: [Claims and Evidence](CLAIMS-AND-EVIDENCE.md), [Structural Claims Registry](STRUCTURAL-CLAIMS-REGISTRY.md), [Testable Hypotheses](TESTABLE-HYPOTHESES.md), [Baselines and Related Work](BASELINES-AND-RELATED-WORK.md), [Open Residuals and Relay](OPEN-RESIDUALS-AND-RELAY.md), and [Falsification and Negative Results](FALSIFICATION-AND-NEGATIVE-RESULTS.md).

## 2. Minimal architecture and invariants

```mermaid
flowchart TD
    A[UTN and native CCC registry] --> B[Qualified observation snapshot]
    B --> C[Encoding artifact and residual registry]
    C --> D[Phase 1 candidate localization]
    D --> E[Phase 2 native verification]
    B --> E
    E --> F[Result and evidence trace]
    F --> G[Residual localization]
    G --> H[Candidate CDE delta]
    H --> I{Independent qualification}
    I -->|Pass| J[Versioned commit]
    I -->|Fail or unknown| K[Explicit leftover]
    J --> A
```

Three logical planes remain distinct: the Native Structural Plane, the Euclidean Computational Plane, and the Perspective Control Plane. The initial perspective may be manually configured and version-fixed. Later selection and evolution are additional capabilities, not prerequisites for the first loop.

The following invariants apply at every milestone:

- Native observations, evidence references, alignment and folding records are not overwritten by embedding output.
- Missing observations remain unknown; absence is not a zero distance.
- Every encoding and result identifies its native snapshot, perspective, metric or relation definition, and version.
- Proximity, residual magnitude, and Guest proposals do not authorize structural commits.
- Only a certified bound applicable to the queried relation and version permits deterministic exclusion; empirical error estimates do not.
- A failed or unassessed mandatory preservation gate prevents promotion. Rollback preserves evidence and independently qualified later changes.

## 3. Proposed implementation envelope

Use a single local Python process initially, with JSON or SQLite for immutable observation records and manifests, NumPy/SciPy for numerical work, and pytest or standard-library tests. A command-line evidence drilldown is sufficient; interactive graphics, ANN libraries, external LLM calls and distributed orchestration are optional later adapters. Dependency versions, random seeds, numerical tolerances and hardware must be recorded.

Suggested future modules under `implementation/` (not existing files promised by this release):

```text
implementation/
  README.md
  src/mscwea/
    registry.py
    encoding.py
    residuals.py
    localization.py
    perspectives.py
    bridges.py
    distillation.py
    evolution.py
  fixtures/
  tests/
  experiments/
  reports/
```

A manifest pins the input snapshot, schema, solver, parameters, perspective and output artifact hashes. The same manifest should reproduce the result within declared tolerances. Keep native evaluation callable separately from the encoding module so that baseline and challenger use identical native semantics.

## 4. MVP-0 — Mathematical and specification conformance

**Scope:** 20–100 UTN objects, with smaller exact fixtures for mathematical tests. One fixed perspective, one symmetric nonnegative relation, CPU execution, no LLM. Start with complete observations, then introduce sparse observations and explicit unknowns.

**Inputs:** SPEC-001, SPEC-002, SPEC-003; EX-001 and EX-002. Relevant claims: RC-01–RC-04; residuals OR-01–OR-04.

Implement observation validation, stable identifiers, pre-fold references, weighted stress and minimax candidates, signed residual reporting, and pair-to-evidence drilldown. Classical MDS is a baseline, not a required solution for every relation. Use exact Euclidean, non-Euclidean metric, and nonmetric fixtures; reject inappropriate solver assumptions rather than silently repairing native data.

For comparable scalar distances, report native folded distance $D_{ij}$, embedded distance $\hat D_{ij}$ and residual $r_{ij}=D_{ij}-\hat D_{ij}$. Report weighted RMSE, maximum absolute residual, critical-pair residuals, observation coverage and solver termination. Preserve multidimensional pre-fold evidence separately; do not subtract incompatible scales.

**Exit gate:** schema conformance, deterministic evidence resolution, exact fixture agreement within a frozen tolerance, explicit handling of unsupported relations, and zero unauthorized native modifications. A solver failure must produce a failure record rather than an apparently valid artifact.

**Deliverable:** a reproducible local fixture runner, observation and encoding manifests, residual table, drilldown transcript, and conformance report. A 2D visualization may be added but must not be confused with the computational encoding used for retrieval.

## 5. MVP-1 — Computational and structural localization

![Euclidean-assisted localization](../figures/Fig-004-Euclidean-Assisted-Two-Phases-Localization.png)

**Scope:** 100–1,000 objects as a proposed pilot range, with held-out queries, sparse observations, several manually established perspectives, and controlled closure membership. No distributed runtime is required.

**Inputs:** SPEC-004–SPEC-006; EX-003–EX-006; RC-05–RC-11 and OR-05–OR-08, OR-10–OR-11. Humanistic computation (RC-09) is a parallel exploratory track.

Implement exhaustive native search first as the reference oracle. Add exact vector search, fixed top-K, adaptive candidate expansion and certified pruning where a valid bound exists. For threshold $T$, a certified pairwise bound $\epsilon_i$ permits exclusion only when

$$\max(0,\hat D_i-\epsilon_i)>T.$$

If a bound is absent, stale, or outside scope, use a qualified fallback or label the result partial. For top-K, handle ties according to a frozen policy and use verified native distances to determine exclusion thresholds. An observed training maximum is not a certificate for unseen pairs.

Add residual-guided investigations with independent supporting and opposing evidence. Test MERGE, BRANCH, REENCODE and DEFER proposals without assuming a residual sign determines the correct operator. Add overlapping closures, perspective selection and version rollback. A closure centroid alone is not a safe exclusion rule.

**Baselines:** exhaustive native, suitable native index, exact vector, ANN where useful, random and uncertainty-driven investigation, fixed and parallel perspectives. Compare equivalent tasks and coverage.

**Exit gate:** zero false exclusions in certified fixtures, explicit coverage for heuristic results, native verification before structural promotion, preservation of independent evidence after rollback. Proposed pilot targets: at least 95% recall for heuristic localization and at least 20% fewer native evaluations on the declared workload. These are separate utility targets, not substitutes for safety gates or measured end-to-end savings.

**Deliverable:** query benchmark, residual investigation log, closure and perspective fixtures, rollback trace, and a cost breakdown including index construction and maintenance.

## 6. MVP-2 — Professional BU ecology and distillation

![Base–Guest and bidirectional distillation](../figures/Fig-010-Base-Guest-and-Bidirectional-Distillation.png)

**Scope:** two or three in-process professional BUs with partly overlapping UTN identities and deliberately different perspectives. Introduce sparse cross-BU observations, versioned adapters, and controlled Guest payloads. Begin with deterministic Guests; an LLM adapter is optional after the native qualification loop works.

**Inputs:** SPEC-007–SPEC-009; EX-007–EX-009; RC-12–RC-15; OR-12–OR-15.

Implement BU capability descriptors, anchor identity checks, bridge qualification, calling and echoing, duplicate evidence lineage detection, and reversible integration. Keep semantic compatibility separate from geometric alignment. Compare independent specialists, unconditioned global, conditioned global, federated specialists and hybrid coordination under both matched capacity and matched cost where feasible.

A Base–Guest transaction must retain the Base snapshot, Guest payload, compatibility decision, independent tests, preservation gates and commit or defer decision. Include ACCEPT, ADAPT, PRESERVE_AS_GUEST, BRANCH, REJECT and DEFER outcomes. Demonstrate selective bidirectional transfer without requiring a common coordinate system or forced homogenization.

Distinguish a successful external call from local assimilation. A Guest-disabled held-out task is necessary for claims of independent local execution; generalization and autonomous method evolution require additional tests. A repeated evidence echo must not count as independent corroboration.

**Exit gate:** all mandatory compatibility and preservation gates pass before promotion; incompatible anchors, false Guest claims, circular evidence and stale bridge versions are rejected or deferred; rollback restores the intended operational manifest without erasing independent evidence. Measure cross-BU recall, validated gain, transfer cost, and local retention. Do not require full merge as an exit condition.

**Deliverable:** reproducible multi-BU fixture, bridge and distillation transaction logs, comparison report, Guest-disabled test results and a rollback demonstration.

## 7. MVP-3 — Incremental growth and evolutionary economy

![Incremental growth and long-tail branching](../figures/Fig-011-Incremental-Growth-and-Long-Tail-Branching.png)

**Scope:** sequential task and observation batches, controlled distribution shifts, long-tail tasks, and repeated transfer between BUs. Scale only after smaller workloads expose stable bottlenecks.

**Inputs:** SPEC-010, EX-010, RC-16–RC-18 and OR-16–OR-18. Compare fixed insertion, local adjustment, professional branching and controlled global re-encoding as alternative strategies rather than mandatory successive levels.

For $n$ existing objects and $m$ new objects, the number of newly possible unordered pairs is $nm+m(m-1)/2$. This is a combinatorial opportunity for reuse, not a runtime guarantee. Both incremental and batch challengers must have access to the same cached native observations. Global coordinate coupling, drift, maintenance and rollback costs must be measured.

Run periodic batch challengers and conditioned global competitors. Track core recall, critical distortion, tail performance, coverage, transfer gain, diversity, update cost and accumulated residuals over multiple rounds. A long-tail object may be central to another perspective; branching is a candidate response, not a reason to discard it.

**Exit gate:** mandatory preservation and reversibility gates remain satisfied across updates. Candidate utility targets are at least 20% lower lifecycle cost than a declared challenger and no more than two percentage points of protected core recall regression, subject to stricter task-specific gates. Failure to achieve these targets is a valid negative result, not permission to weaken the gates after observing results.

**Deliverable:** longitudinal experiment ledger, matched-resource comparisons, branch and reconstruction decisions, cumulative cost curves and a reproducible negative-result archive.

## 8. Cross-domain tracks and explicit deferrals

RC-09/OR-09: humanistic and geopolitical relational computation. Use synthetic or responsibly sourced observations, competing perspectives, explicit membership and normative boundaries. Numerical agreement does not settle value judgments.

RC-19/OR-19: constraint-driven convergent intelligence evolution. Digital simulations may test engineering predictions, but biological convergence requires independent biological evidence and appropriate comparative methods. Do not treat digital fixtures as biological validation.

RC-20/OR-20: research Calling Path transfer. Compare structured method operators against chronological summaries, generic scientific checklists and unaided controls on held-out research problems. Retrospective reconstruction is not a prospective transfer result.

These tracks may proceed through independent Relay Pieces. None blocks the first computational MVP. Automatic UTN discovery, autonomous perspective generation, production distributed transactions, and unrestricted self-modification are explicitly deferred.

## 9. Acceptance and measurement matrix

| Gate | Stage | Required evidence |
|---|---|---|
| G01 Native integrity | 0–3 | No unauthorized changes; snapshot comparison |
| G02 Evidence resolution | 0–3 | All required references resolve or are explicitly unavailable |
| G03 Numerical conformance | 0–3 | Exact fixtures, tolerances, solver status |
| G04 Bound safety | 1–3 | Zero certified false exclusions; proof scope recorded |
| G05 Coverage disclosure | 1–3 | Recall and completeness status per query |
| G06 Structural authorization | 1–3 | Independent qualification before commit |
| G07 Perspective governance | 1–3 | Versioned selection and rollback trace |
| G08 Bridge compatibility | 2–3 | Identity, semantics, version and evidence checks |
| G09 Distillation qualification | 2–3 | Independent tests and lineage checks |
| G10 Preservation | 2–3 | Protected task and relation gates |
| G11 Reversibility | 1–3 | Restore manifest and revalidate dependencies |
| G12 Comparative utility | 1–3 | Frozen metrics and fair challenger results |

Use PASS, FAIL, NOT_ASSESSED and justified NOT_APPLICABLE for individual gates. A mandatory gate cannot be bypassed by averaging it with a successful metric. A phase may complete as a documented experiment with negative results, but its failed capability cannot be promoted as qualified.

Measure lifecycle cost as build + native evaluation + indexing + routing + transfer + verification + maintenance + audit + rollback. Report wall time, CPU time, peak memory, storage, native calls and external calls separately; combine costs only under declared units and weights. Record multiple seeds, workload distributions and uncertainty intervals where applicable. No universal target is asserted by this roadmap.

## 10. Experiment manifest and reproducibility

```yaml
experiment_id: MVP1-LOC-001
status: PLANNED
claim_refs: [RC-05]
hypothesis_refs: [H-04, H-05]
residual_refs: [OR-05]
input_snapshot: null
perspective_version: null
native_relation_version: null
encoding_manifest: null
baseline: exhaustive_native
challenger: adaptive_two_phases
seed: 42
split_policy: frozen_held_out_queries
bound_type: NOT_ASSESSED
metrics:
  recall: null
  certified_false_exclusions: null
  native_calls: null
  lifecycle_cost: null
mandatory_gates: [G01, G04, G05]
qualification: NOT_ASSESSED
counterexamples: []
artifacts: []
```

The manifest is illustrative and not an executed result. Freeze dataset splits, task definitions, baseline tuning budgets, thresholds and stopping criteria before evaluation. Preserve failed seeds and incomplete runs. Separate development fixtures from held-out evaluation and avoid using test outcomes to silently revise acceptance criteria.

## 11. First engineering sprint and dependency order

The smallest useful sprint implements SPEC-001 observation validation, EX-001 encoding, SPEC-002 residual reporting, EX-002 drilldown, and a minimal EX-004 native-versus-vector query. Suggested order: (1) freeze fixture and native oracle; (2) validate schema; (3) build encoding; (4) inspect evidence and residuals; (5) compare candidate retrieval with native truth; (6) publish reproducible outputs and unresolved cases.

The next sprint adds residual investigations and perspective rollback. Only then introduce EX-009 distillation and EX-010 incremental growth. EX-001, EX-004, EX-009 and EX-010 are the principal end-to-end demonstration anchors; the remaining examples provide targeted conformance and adversarial tests.

For a small research team, stop at each reproducible checkpoint and publish a Relay Packet rather than expanding infrastructure prematurely. No calendar duration or staffing commitment is implied. A downstream contributor should be able to take over one experiment without reconstructing the entire project.

## 12. Release and relay discipline

Every milestone should produce a pinned source revision, runnable command, dependency manifest, fixture license and provenance, raw outputs, summary metrics, gate decisions, known failures and next-action record. Keep proposed, implemented, executed, qualified-in-scope and independently replicated states distinct. Update the claim registry only at the granularity actually supported by evidence.

A failed challenger may reveal a useful boundary, a better baseline, or a new method-learning problem. Archive it in the falsification registry and localize its cause before proposing a CDE delta. Never remove an inconvenient counterexample merely to improve the reported success rate.

The present v0.1.0 roadmap is a candidate plan. It neither certifies the existence of the suggested implementation modules nor independently reruns the examples. Full repository link conformance and experimental qualification remain future work.

**Encode for computation. Preserve for understanding. Distill for growth. Evolve without losing diversity. Validate before promotion.**
