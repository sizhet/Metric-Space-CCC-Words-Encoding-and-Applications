# SPEC-002 — Euclidean Encoding and Distortion Contract

**Series:** Metric Space CCC Words Encoding and Applications (MSCWEA)  
**Authors:** Sizhe Tan & GPT-Obot  
**Release:** v0.1.0  
**Status:** Proposed specification; conformance and runtime validation pending  
**License:** Apache-2.0

## 1. Purpose and normative scope

This specification defines the boundary between native CCC distance observations and their Euclidean computational representations. It governs input qualification, encoding objectives, coordinate artifacts, distortion accounting, error-bound qualification, evidence resolution, and versioned publication.

The encoding is a computational surrogate, not a replacement for the native comparison. A successful optimization does not establish the correctness of the native observations or the equivalence of the encoded objects.

The terms MUST, MUST NOT, SHOULD and MAY express requirements of this proposed contract. They do not assert that an implementation already conforms. SPEC-001 remains the authority for native observation semantics; field names introduced here are proposed adapter names, not amendments to UTN or Subject-SOS.

Related papers: [MSCWEA-003](../papers/MSCWEA-003-Evidence-Linked-Euclidean-Words-Encoding.md), [MSCWEA-004](../papers/MSCWEA-004-Minimax-Distortion-Folding-and-Explicit-Residuals.md), and [MSCWEA-006](../papers/MSCWEA-006-Euclidean-Assisted-Two-Phases-Localization.md).

## 2. Qualified input and comparison context

Let $V$ be a finite set of resolved UTN identities, and let $\Omega$ be the set of qualified unordered observed pairs. For a fixed comparison context $\kappa$, define

$$D_{ij}=F_\kappa(Z_{ij}),\quad (i,j)\in\Omega,$$

where $Z_{ij}$ references the pre-folding structural comparison and $F_\kappa$ is the versioned folding operation. The MVP accepts finite, nonnegative, symmetric scalar distances. Triangle inequality is not required for approximate fitting; metric qualification MUST be reported separately.

An input manifest MUST pin object identities, observation revisions, CCC definition, perspective, alignment and folding versions, scale, and snapshot identifier. Conflicting observations MUST be resolved under SPEC-001 or explicitly excluded with reasons. Unknown distances MUST NOT be filled with zero. A genuine zero distance between distinct identities MUST NOT imply identity equivalence.

Directional, signed, incomparable, or context-mixed observations MUST be rejected by the symmetric adapter unless a separately declared transformation is authorized. Such transformation MUST preserve references to the original observations and its information loss. It MUST NOT silently average opposing directions.

Disconnected observation components MAY be fitted independently. Their relative positions are underdetermined; cross-component coordinate distances MUST NOT be presented as qualified native estimates without additional evidence or a declared placement policy.

## 3. Encoding modes and objective contract

An encoding artifact assigns $x_i\in\mathbb R^k$ to each included identity. Its derived distance is

$$\widehat D_{ij}=\lVert x_i-x_j\rVert_2.$$

Each artifact MUST declare its intended use: `visualization`, `computational_localization`, or `experimental`. Visualization and computational artifacts MAY share a native snapshot while using different dimensions, objectives and algorithms. A display projection of a computational artifact is a separate derived artifact; pixel distance is not a qualified computational distance.

Supported candidate objectives include weighted stress and minimax:

$$L_2(X)=\sum_{(i,j)\in\Omega}q_{ij}(D_{ij}-\widehat D_{ij})^2,$$

$$L_\infty(X)=\max_{(i,j)\in\Omega}|D_{ij}-\widehat D_{ij}|.$$

Weights $q_{ij}$ MUST be finite and nonnegative, with positive total weight for weighted stress. They express optimization priorities, not automatically evidence confidence or uncertainty. Zero-weight pairs remain in the residual registry if they are in the evaluation scope.

A hybrid objective MAY combine normalized stress, maximum error, and preservation penalties. Its coefficients, units, normalization, critical-pair constraints, and acceptance thresholds MUST be recorded before evaluation. The implementation MUST distinguish objective value from independently evaluated distortion. Nonconvex solver termination MUST NOT be reported as proof of global optimality.

An empty observation set MUST produce an explicit insufficient-evidence result rather than a successful fit with zero distortion.

## 4. Candidate artifact schema

The following YAML is an illustrative contract instance, not a measured result. Identifiers and references are placeholders to be resolved by an implementation.

```yaml
schema_version: '0.1.0'
encoding_id: enc:demo:001
revision: 1
status: experimental
purpose: computational_localization
native_snapshot_ref: snapshot:demo:001
context_ref: context:demo:001
input_manifest_ref: manifest:demo:001
observation_set_ref: observations:demo:001
object_set_ref: objects:demo:001
qualification:
  symmetric_scalar: true
  metric_status: not_assessed
  disconnected_components: 1
  excluded_observations_ref: exclusions:demo:001
geometry:
  family: euclidean
  dimension: 8
  distance_unit: normalized_ccc_unit
  coordinate_ref: coordinates:demo:001
  frame_id: frame:demo:001
optimization:
  algorithm: weighted_stress
  objective_version: '1'
  weights_ref: weights:demo:001
  seed: 42
  solver_config_ref: solver:demo:001
  termination_status: not_run
  optimality_claim: none
residuals:
  registry_ref: residuals:demo:001
  evaluation_manifest_ref: evaluation:demo:001
  observed_pair_count: null
  max_absolute_error: null
  weighted_rmse: null
  coverage: null
bounds: []
provenance:
  parent_encoding_ref: null
  implementation_version: null
  artifact_digest: null
  run_record_ref: null
publication:
  acceptance_policy_ref: policy:demo:001
  validation_report_ref: null
  rollback_target_ref: null
```

A published operational artifact MUST resolve its mandatory references and contain actual run and evaluation records. Null metrics are permitted for an unexecuted proposal, never as evidence of a successful run. Coordinate records MUST map resolved identity to exactly one finite vector of declared dimension per artifact revision. Serialization precision and numerical tolerance MUST be declared.

## 5. Distortion and explicit residual registry

The signed embedding residual is

$$R_{ij}=D_{ij}-\widehat D_{ij}.$$

Positive residual means compression; negative residual means stretching. Neither sign authorizes a structural change. Each evaluated observation MUST have a residual record containing the observation revision, encoding revision, native distance, derived distance, signed and absolute residual, evaluation scope, and evidence resolution reference.

```yaml
residual_id: residual:demo:ab
observation_ref: observation:ab:rev1
encoding_ref: enc:demo:001:rev1
pair: [utn:A, utn:B]
native_distance: 0.8
encoded_distance: 0.5
signed_residual: 0.3
absolute_residual: 0.3
evaluation_scope: fit
bound_ref: null
evidence_ref: comparison:ab:rev1
```

The registry MUST distinguish fit, held-out, critical, and runtime-audit evaluation sets. Overlap MUST be disclosed. Metrics MUST include pair count, coverage denominator and definition, maximum absolute error, and weighted RMSE when defined:

$$\operatorname{WRMSE}=\sqrt{\frac{\sum q_{ij}R_{ij}^2}{\sum q_{ij}}}.$$

Report unweighted error summaries and critical-pair violations separately. Missing or excluded pairs MUST NOT be counted as zero-error observations. For sparse data, report both evaluated coverage of eligible pairs and coverage of available observations.

Pre-folding leftovers are distinct from embedding residuals. If a compatible scalar raw distance exists, total residual MAY be decomposed as raw-minus-folded plus folded-minus-encoded. For structured or incomparable raw data, preserve the original comparison and explicit leftovers instead of inventing a scalar subtraction.

## 6. Distortion-bound qualification

The contract distinguishes four categories:

| Category | Meaning | Permitted use |
|---|---|---|
| Observed maximum | Largest measured error on a named set | Description of that set |
| Empirical estimate | Error estimate on held-out or audited data | Heuristic search and monitoring |
| Statistical bound | Bound under declared sampling assumptions and confidence | Probabilistic decisions within scope |
| Certified bound | Deterministic guarantee for a defined domain | Safe exclusion within that domain |

A bound record MUST declare its category, value, domain, context, encoding revision, derivation, assumptions, numerical tolerance and invalidation conditions. A statistical bound MUST also declare whether coverage is marginal or simultaneous and its confidence or failure probability. A fit maximum MUST NOT be promoted to a certified bound for unseen pairs.

For a qualified deterministic bound $|D_{qi}-\widehat D_{qi}|\le\epsilon_{qi}$, a native threshold $T$ permits exclusion only if

$$\widehat D_{qi}-\epsilon_{qi}>T.$$

Equality MUST retain the candidate. If no valid bound exists, exclusion is heuristic and MUST be labeled accordingly. A safe threshold search also requires complete retrieval of all candidates satisfying the expanded radius or equivalent lower-bound condition. Approximate nearest-neighbor retrieval alone does not establish completeness.

## 7. Coordinate frames and evidence resolution

Coordinates are meaningful within a declared artifact and frame. Translation, rotation and reflection preserve Euclidean distances. Raw coordinate drift across revisions MUST NOT be interpreted as structural drift without frame alignment and compatible anchors. Rescaling changes distances unless explicitly compensated and qualified.

A point resolves to its UTN identity and context. An observed pair resolves to the exact native observation revision, pre-folding comparison, alignment, scoring tree, supporting and opposing evidence, and explicit leftovers. An unobserved pair resolves to a derived estimate with `native_observation_missing`; the system MAY request native evaluation, but MUST NOT fabricate a source observation.

Reverse resolution is identity and evidence lookup, not a mathematical inverse of the embedding. Multiple objects MAY share coordinates. Such collisions MUST remain distinguishable by identity.

See [SPEC-003](SPEC-003-Evidence-Linked-Graph-Operations.md) for graph operations.

## 8. Encoding lifecycle and publication gates

Candidate lifecycle: `proposed` → `fitted` → `evaluated` → `qualified_for_scope` → `operational`. Alternative states include `rejected`, `suspended`, `superseded` and `archived`. Qualification is scope-specific, not a universal assertion of correctness.

Before operational publication, an implementation MUST verify:

- Native input qualification and immutable snapshot references.
- Coordinate integrity and reproducible run metadata.
- Residual registry completeness for the evaluation manifest.
- Predeclared distortion and critical-pair gates.
- Task-level gates appropriate to the purpose, including candidate recall for localization.
- Evidence resolution and rollback availability.

Failure MUST preserve the candidate report without replacing the active artifact. Changes to observations, perspective, folding, dimension, weights or solver policy MUST create a new revision or artifact. Dependent bounds and indexes MUST be invalidated or explicitly requalified. Publication SHOULD atomically switch the active artifact and compatible index references.

## 9. Incremental updates and preservation

Fixed-base insertion MAY optimize new coordinates while keeping existing coordinates unchanged. Local adjustment MAY move a declared subset; global reconstruction MAY move all points. Each strategy MUST declare its affected scope and evaluate new and previously qualified relationships.

Coordinate stability alone is insufficient. Preservation gates SHOULD include critical CCC distortion, native candidate recall, task performance and evidence resolution. An incremental fit that fails these gates MUST be rejected, revised or branched. A periodic batch challenger MAY reveal accumulated path dependency.

Native observation reuse is permitted only when its comparison context and revision remain applicable. Reusing observations does not guarantee that a previous coordinate solution remains adequate. See [SPEC-010](SPEC-010-Incremental-Encoding-and-Preservation-Gates.md).

## 10. Candidate operations and failure semantics

| Operation | Required result |
|---|---|
| `qualify_input(manifest)` | Qualification and exclusion report |
| `fit_encoding(manifest, config)` | Candidate artifact and run record |
| `evaluate_encoding(artifact, evaluation_manifest)` | Residual registry and metrics |
| `resolve_pair(artifact, a, b)` | Derived distance and native evidence status |
| `qualify_bound(artifact, bound_proposal)` | Scoped bound or rejection |
| `publish_encoding(candidate, policy)` | Gate report and atomic publication result |
| `rollback_encoding(target_revision)` | Compatible active artifact or explicit failure |

These are semantic operations, not implemented endpoints. Candidate error codes include `CONTEXT_MISMATCH`, `INVALID_DISTANCE`, `UNRESOLVED_IDENTITY`, `INSUFFICIENT_OBSERVATIONS`, `INVALID_WEIGHT`, `NONFINITE_COORDINATE`, `BOUND_OUT_OF_SCOPE`, `STALE_INDEX`, `PRESERVATION_GATE_FAILED`, and `ROLLBACK_DEPENDENCY_CONFLICT`.

Failures MUST NOT mutate native observations. A stale artifact MAY remain available for historical inspection but MUST NOT be silently used as current operational evidence.

## 11. Reference algorithm

```text
qualify and pin native observation snapshot
resolve eligible identities and comparison context
construct sparse observed-pair set and weight manifest
reject unsupported observations or record exclusions
fit candidate coordinates under declared objective
record solver termination and run metadata
compute residuals on named evaluation sets
resolve evidence references and explicit leftovers
qualify any proposed error bounds independently
check purpose-specific and preservation gates
if gates pass:
    publish candidate and compatible index atomically
else:
    preserve failed candidate and residual report
    retain prior operational revision
```

The reference flow is solver-independent. Classical MDS, weighted stress optimization and minimax optimization are possible baselines, not mandatory equivalent algorithms. Sparse or nonmetric inputs require appropriate methods and diagnostics. Solver choice is itself an experimental variable.

## 12. Analytic conformance fixture

Consider three objects A, B and C with observed distances $D_{AB}=1$, $D_{BC}=1$, $D_{AC}=3$. This violates triangle inequality. Any Euclidean representation with maximum absolute error $e$ satisfies $3-e\le 2+2e$, so $e\ge1/3$.

Coordinates $x_A=0$, $x_B=4/3$, $x_C=8/3$ attain this lower bound. Signed residuals are $-1/3,-1/3,+1/3$ respectively. The fixture demonstrates that nonzero distortion can be unavoidable even with a correct optimizer. It does not authorize changing the native distances. It also does not establish an error bound for any fourth object.

For a threshold fixture, let $T=0.6$, $\widehat D=0.8$, and a certified applicable error bound $\epsilon=0.2$. The lower bound equals $T$, so the candidate MUST be retained. With $\widehat D=0.81$ and the same bound, exclusion is safe, subject to declared numerical tolerance.

## 13. Bottom-up conformance tests

All tests below are proposed and unexecuted. Fixtures MUST be versioned and tolerances declared before execution.

| ID | Fixture or action | Expected result |
|---|---|---|
| CT-01 | Missing pair in sparse input | Unknown remains unknown |
| CT-02 | Negative or nonfinite distance | Reject symmetric adapter input |
| CT-03 | Opposite directional values | Reject or use explicitly authorized transform |
| CT-04 | Mixed perspective revisions | Context mismatch; no silent merge |
| CT-05 | Distinct UTNs at identical coordinates | Both identities remain resolvable |
| CT-06 | Empty observed-pair set | Insufficient evidence, not zero-error success |
| CT-07 | Triangle fixture in section 12 | Residual signs correct; minimax lower bound respected |
| CT-08 | Zero optimization weight on critical pair | Pair still evaluated under critical gate |
| CT-09 | Fit maximum applied to unseen pair | Certified-bound claim rejected |
| CT-10 | Threshold equality | Candidate retained |
| CT-11 | ANN misses an eligible candidate | No deterministic completeness claim |
| CT-12 | Rotate all coordinates rigidly | Distances unchanged within tolerance |
| CT-13 | Unobserved pair drilldown | Derived estimate, no fabricated native evidence |
| CT-14 | Native snapshot or folding revision changes | Dependent bound/index invalidated or requalified |
| CT-15 | Incremental candidate violates preservation gate | Prior operational revision retained |
| CT-16 | Rollback with incompatible index | Atomic failure or compatible index restoration |

## 14. MVP implementation and open residuals

MVP-0 SHOULD use a small CPU-based fixture with 20–100 identities, sparse observed pairs, weighted stress, a minimax challenger, residual export and evidence lookup. MVP-1 SHOULD evaluate high-dimensional retrieval separately from display projections, using exhaustive native comparisons as a reference where affordable. Runtime performance claims MUST include fit, update, index, query and native verification costs.

Open residuals include scalable minimax optimization, certified bounds for newly inserted objects, uncertainty-aware objectives, directional and multi-plane representations, and preservation under long-tail growth. Negative results MUST be archived rather than hidden through changes to evaluation scope.

Companion files: [EX-002](../examples/EX-002-Minimax-Distortion-and-Evidence-Drilldown-Lab.md), [SPEC-004](SPEC-004-Two-Phases-Localization-Contract.md), [SPEC-005](SPEC-005-Residual-Localization-and-CDE-Operators.md), and [MVP Validation Roadmap](../research/MVP-VALIDATION-ROADMAP.md).

## 15. Contract summary

The native comparison remains authoritative within its declared scope. Encoding provides a qualified computational representation. Distortion is explicit, evidence-linked and versioned. Error bounds are valid only within their qualified domain. Operational publication requires conformance, preservation and purpose-specific validation.

**Encode for computation. Account for distortion. Qualify before exclusion. Preserve the native structure.**

---

*MSCWEA v0.1.0 — Specification-first research. No runtime conformance or empirical performance is claimed by this document.*
