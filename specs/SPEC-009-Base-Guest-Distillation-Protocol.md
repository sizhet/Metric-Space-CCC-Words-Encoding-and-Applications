# SPEC-009 — Base–Guest Distillation Protocol

**Series:** Metric Space CCC Words Encoding and Applications (MSCWEA)  
**Authors:** Sizhe Tan & GPT-Obot  
**Release:** v0.1.0  
**Status:** Candidate engineering specification; open conformance and runtime validation  
**License:** Apache-2.0

## 1. Purpose and scope

This specification defines Base–Guest Intelligence Distillation (BGID) as an asymmetric, evidence-governed transfer protocol between professional Encoding Brain Units (BUs). A Base seeks to improve its qualified capabilities while retaining authority over its own state. A Guest offers potentially useful observations, counterevidence, structures, perspectives or methods. Neither role implies superior epistemic authority.

Unlike a full merge, BGID does not require a shared coordinate system, a common global optimization objective or the dissolution of either BU. Bidirectional distillation consists of independently governed transfers in opposite directions, potentially repeated over time.

The protocol implements the architecture proposed in [MSCWEA-012](../papers/MSCWEA-012-Base-Guest-and-Bidirectional-Intelligence-Distillation.md). MUST, SHOULD and MAY denote proposed normative requirements, not claims of existing implementation.

![Base–Guest and bidirectional intelligence distillation](../figures/Fig-010-Base-Guest-and-Bidirectional-Distillation.png)

*Conceptual architecture; not an experimentally validated system.*

## 2. Participants and authority

A session MUST identify the Base BU, Guest BU, immutable source snapshots, task scope, comparison context, access policy, resource budget and authorized commit coordinator. A Guest MAY be another BU, an LLM adapter, a conventional algorithm or a human expert represented through an appropriate interface.

The Base MUST retain its native mutation authority. A Guest MUST NOT directly modify Base observations, perspectives, indexes or operational methods. Base authority is a governance property, not evidence that its existing beliefs are correct. A Guest challenge MAY initiate a separate correction investigation.

A session MUST distinguish the source artifact, the proposed adaptation, the validated result and the operationally assimilated capability. A qualified transfer is not automatically an operational deployment.

## 3. Transfer units and compatibility

The following payload classes MAY be transported independently or in a dependency-linked bundle.

| Class | Payload | Required qualification |
|---|---|---|
| UTN | Identity, alias, type or granularity proposal | Identity and scope alignment |
| CCC | Native comparison observation or definition | Comparison context and scoring compatibility |
| Evidence | Supporting or opposing evidence | Provenance, access and independence |
| Neighborhood | Relational profile or candidate neighbors | Native verification of relevant relations |
| Closure | Membership, boundary or closure relation | Membership criteria and perspective |
| Perspective | Alternative view or control policy | SPEC-006 qualification |
| Residual | Anomaly, contradiction or unresolved relation | Source localization and reproducibility |
| Method | Procedure, calling path or operator policy | Preconditions, execution constraints and task tests |

A transferred vector MUST be treated as a computational artifact, not a native CCC observation. Cross-space use requires an appropriate qualified adapter under SPEC-007 and SPEC-008. Native observations MUST satisfy SPEC-001. Unavailable or restricted source evidence MUST be explicitly recorded; it MUST NOT be fabricated or treated as independently verified.

Compatibility gates are selected according to the payload and intended operation. An identity match alone does not establish CCC, perspective or metric compatibility. An incompatible payload MAY be retained as an alternative perspective or external hypothesis rather than assimilated.

## 4. Residual-driven active distillation

Residual-Driven Active Distillation (RDAD) begins with a Base learning demand. The demand MAY arise from encoding distortion, missed localization, contradictory evidence, insufficient method capability, long-tail coverage or a perspective-selection failure.

The Base MUST record the observed failure, affected scope, current baseline, unresolved questions, desired improvement and preservation requirements. It SHOULD localize the demand before calling a Guest, using SPEC-005 and SPEC-006 where applicable.

Guest selection MAY use declared capabilities, prior validated transfer outcomes, bridge coverage and estimated cost. These signals are routing heuristics, not proof of Guest reliability. A calling policy SHOULD support four roles: complementary, adversarial, alternative-perspective and exploratory. Multiple Guests MAY be called under a common budget. Unanswered calls remain explicit leftovers.

A request MUST specify the desired payload classes, granularity, evidence requirements, allowed disclosure and termination conditions. A response MUST distinguish observations from hypotheses, recommendations and derived computational values. Guest confidence MUST NOT be silently substituted for Base qualification.

## 5. Candidate exchange schema

The following YAML is an illustrative candidate envelope. Identifiers are synthetic; the field names require formal alignment with existing UTN, Subject-SOS and CDE interfaces. Referenced artifacts are immutable or content-addressed.

```yaml
schema_version: '0.1.0'
session_id: bgid-001
request_id: req-001
base:
  bu_ref: bu:A
  snapshot_ref: snapshot:A:17
  perspective_ref: perspective:A:3
guest:
  bu_ref: bu:B
  snapshot_ref: snapshot:B:8
  role: complementary
demand:
  residual_case_ref: residual:A:42
  task_scope_ref: task:A:12
  requested_classes: [CCC, Evidence, Method]
  budget_ref: budget:001
  preservation_policy_ref: preserve:A:5
response:
  response_id: echo-001
  payloads:
    - payload_id: item-001
      class: CCC
      source_artifact_ref: observation:B:81
      comparison_context_ref: context:B:4
      evidence_refs: [evidence:B:19]
      provenance_root_refs: [source:19]
      qualification: proposed
  explicit_leftovers: []
adaptation:
  candidate_delta_ref: delta:A:51
  compatibility_report_ref: null
  strategy: LOCAL_ADJUSTMENT
  validation_report_ref: null
  rollback_plan_ref: null
  decision: PENDING
```

The request, response and adaptation MAY be separate immutable records linked by identifiers. Null reports indicate pending work, not successful validation. Each response MUST bind to the exact request and source snapshot. Duplicate deliveries MUST be idempotent. Payload integrity, access authorization and version compatibility MUST be checked before processing.

## 6. Assimilation strategies

Three candidate strategies are defined.

**FIXED_BASE_INSERTION:** retain existing computational coordinates and native observations, inserting new objects or separately qualified relations. A new point may be fitted against qualified anchors by minimizing weighted distance error. If no adequate fit exists, the point remains experimental or external.

**LOCAL_ADJUSTMENT:** permit changes within a declared neighborhood and explicitly identified dependency boundary. Protected relations outside that boundary MUST still be checked for indirect effects.

**CONTROLLED_GLOBAL_REENCODING:** permit a new global computational artifact when local strategies fail or evidence demonstrates a justified benefit. This requires stronger preservation, dependency and rollback checks under SPEC-010.

These are computational adaptation strategies, not permissions to rewrite native knowledge. Native CCC changes require their own independently validated CDE Delta. A method-only transfer MAY require no coordinate changes at all.

## 7. Validation and preservation gates

Before candidate construction, the Base MUST freeze a baseline and define protected capabilities, evaluation scope, acceptance thresholds and permitted changes. For a loss metric $L_j$ where smaller is better, a candidate $B'$ MUST satisfy each applicable hard constraint

$$L_j(B')-L_j(B)\leq \tau_j.$$

For a utility metric $U_j$ where larger is better, require $U_j(B')\geq U_j(B)-\tau_j$. Thresholds MUST be declared before candidate evaluation; missing measurements MUST NOT count as passes.

A proposed task improvement can be expressed as $G=U_{target}(B')-U_{target}(B)$. The Base SHOULD compare the candidate against no transfer, local learning without Guest assistance and simpler adaptation strategies under comparable budgets. An improvement in aggregate loss cannot override a failed hard preservation gate.

Applicable gates include identity, evidence, CCC, perspective, metric and computational compatibility; independent task validation; protected native relationships; candidate recall; distortion qualification; dependency integrity; and rollback readiness. Tests SHOULD include opposing evidence, negative-transfer cases and held-out tasks. Two-Ways CCC investigation MUST preserve both supporting and opposing evidence rather than forcing consensus.

## 8. Distillation versus assimilation

Distillation extracts a potentially useful transfer unit. Assimilation makes that unit a qualified, locally usable capability. A method recommendation is not assimilated merely because it is stored or described by an LLM.

A method payload SHOULD declare input/output contracts, preconditions, calling path, failure semantics, resource requirements and test fixtures. The Base MUST validate it against the intended operating scope before deployment. Any executable payload MUST be isolated and subject to local execution authorization; untrusted Guest instructions cannot override Base policy.

Permitted decisions are ACCEPT, ADAPT, PRESERVE_AS_GUEST, BRANCH, REJECT and DEFER. ACCEPT and ADAPT require successful applicable gates and commit authorization before operational use. BRANCH creates a separately governed candidate, not an automatic operational BU. PRESERVE_AS_GUEST retains external access without local assimilation. Rejected or deferred payloads SHOULD retain reasons and unresolved evidence.

## 9. Bidirectional distillation and provenance

A reverse transfer MUST create a new session with explicit role reversal, a new demand and independent Base-side qualification. It MUST NOT inherit the acceptance decision of the forward session. The two directions MAY use different perspectives, payloads and adaptation strategies.

Provenance MUST retain original source identifiers, derivation edges, transformation versions and transfer history. Repeated echoes of one source MUST NOT be counted as multiple independent observations. Distinct source identifiers alone do not establish statistical independence; common upstream sources and correlated acquisition processes must be considered.

For example, if A sends evidence e1 to B and B returns a derived statement supported only by e1, A still has one underlying evidence root. The returned derivation may be useful as a new method or interpretation, but it is not independent corroboration. A provenance graph SHOULD reject cyclic derivation records or explicitly represent feedback as a new versioned event with preserved ancestry.

Bidirectional success MUST be evaluated separately for each direction. Diversity and local capability preservation are explicit evaluation dimensions, not incidental outcomes.

## 10. Session lifecycle and CDE commit

The proposed lifecycle is REQUESTED → RESPONDED → ALIGNED → CANDIDATE → VALIDATING → QUALIFIED → COMMITTED. Terminal or suspended outcomes include REJECTED, DEFERRED, CANCELLED and ROLLED_BACK. Multiple candidates MAY descend from one response; each requires its own validation record. A failed candidate does not invalidate all Guest knowledge.

A commit MUST verify the Base snapshot, dependency versions, authorization, validation report and rollback plan. The MVP SHOULD use immutable snapshots and an atomic manifest switch under a single coordinator, consistent with SPEC-008. Stale candidates MUST be revalidated or rejected rather than silently rebased.

Rollback MUST restore a consistent native/computational manifest and invalidate affected derived indexes, adapters and bounds. Independently validated subsequent learning MUST be identified and considered for replay, not automatically discarded. External irreversible effects, if any, require explicit compensation semantics and MUST NOT be represented as fully reversible.

## 11. Reference control algorithm

```text
DISTILL(base, guest, demand, budget):
    baseline = freeze(base)
    policy = declare_gates(baseline, demand)
    request = authorize_and_build_request(demand, budget)
    response = call(guest, request)
    if missing_or_invalid(response):
        return DEFER with explicit leftovers
    items = verify_integrity_and_provenance(response)
    aligned = qualify_compatibility(items, baseline)
    candidates = propose_adaptations(aligned, policy)
    for candidate in budgeted_order(candidates):
        sandbox = apply_to_candidate_snapshot(baseline, candidate)
        report = validate_both_directions(sandbox, baseline, policy)
        if all_applicable_gates_pass(report):
            if authorized_and_versions_current(candidate):
                return atomic_commit(candidate, report)
            return DEFER with stale_or_unauthorized_reason
        record_failure(candidate, report)
    return REJECT or DEFER with explicit leftovers
```

This is a control skeleton, not a runnable algorithm. Implementations MUST bound calls, candidate counts, retries and validation resources. A failure or timeout MUST NOT imply that the Guest lacks useful intelligence.

## 12. Interfaces and failure semantics

| Operation | Contract |
|---|---|
| `request_distillation` | Create scoped, authorized learning demand |
| `submit_echo` | Bind immutable response to request |
| `qualify_payload` | Return compatibility and provenance report |
| `propose_adaptation` | Create isolated candidate Delta |
| `validate_candidate` | Evaluate declared gates and opposing evidence |
| `commit_candidate` | Authorized atomic publication |
| `rollback_commit` | Restore consistent manifest and assess descendants |
| `reverse_session` | Create independent reverse-direction request |

Suggested failure codes: `STALE_BASE`, `UNAUTHORIZED_PAYLOAD`, `CONTEXT_MISMATCH`, `PROVENANCE_UNRESOLVED`, `DUPLICATE_EVIDENCE_ROOT`, `PRESERVATION_FAILED`, `VALIDATION_INCOMPLETE`, `BUDGET_EXHAUSTED`, `ROLLBACK_UNAVAILABLE`. Responses MUST include affected scope, retryability, evidence references and unresolved items. A duplicate evidence root is a corroboration restriction, not necessarily grounds to discard the entire payload.

## 13. Analytic fixtures and economic evaluation

**Fixture A — preservation.** Base protected recall is 0.96 and target recall is 0.60. The declared protected tolerance is 0.02. Candidate X yields 0.91 and 0.82 respectively; it fails preservation despite a target gain of 0.22. Candidate Y yields 0.95 and 0.76; it passes this particular gate and improves target recall by 0.16. Other applicable gates still require validation.

**Fixture B — incremental insertion.** Existing one-dimensional anchors are at 0 and 4. A Guest proposes a new object with qualified native distances 1 and 3 to these anchors. Inserting at 1 yields zero anchor distortion without moving either anchor. If the proposed distances were 1 and 1, no exact insertion could satisfy both; the triangle inequality gives a minimum maximum error of at least 1, attained at coordinate 2. This is a reason to investigate, not to rewrite the native observations.

For economic evaluation, record total lifecycle cost $C=C_{call}+C_{align}+C_{adapt}+C_{validate}+C_{maintain}+C_{rollback}$ over a declared horizon. Compare validated gain per cost where $C>0$, while also reporting absolute gain, cost, uncertainty and failed transfers. All fixture values are synthetic, not benchmark measurements.

## 14. Bottom-up conformance tests

These tests are proposed acceptance fixtures. None is reported as executed.

| ID | Fixture or action | Expected result |
|---|---|---|
| T01 | Guest attempts direct Base mutation | Denied |
| T02 | Response references wrong request | Rejected |
| T03 | Same response delivered twice | No duplicate state change |
| T04 | Same UTN label, incompatible type | Identity gate fails |
| T05 | CCC contexts differ without adapter | No direct numeric assimilation |
| T06 | Guest vector supplied as native observation | Type violation |
| T07 | Restricted evidence requested | Disclosure denied or scoped response |
| T08 | Evidence returns through A→B→A | No additional independent corroboration |
| T09 | Distinct IDs share upstream source | Dependence retained |
| T10 | Opposing evidence accompanies proposal | Both directions retained |
| T11 | Fixture A, candidate X | Preservation fails |
| T12 | Fixture A, candidate Y | Recall gate passes only |
| T13 | Fixture B, distances 1 and 3 | Exact fixed insertion possible |
| T14 | Fixture B, distances 1 and 1 | Zero-distortion claim rejected |
| T15 | Method stored without execution tests | Not operationally assimilated |
| T16 | Guest method requests unauthorized execution | Blocked |
| T17 | Base changes after validation | Commit blocked pending revalidation |
| T18 | Validation budget exhausted | Deferred; incomplete qualification |
| T19 | Rollback plan absent | Commit blocked |
| T20 | Rollback with independently learned descendant | Restore manifest; assess replay |
| T21 | Reverse session inherits forward acceptance | Rejected as unqualified |
| T22 | Alternative perspective is incompatible | Retain separately or defer; no forced merge |

The MVP SHOULD use two local BUs with partially overlapping UTNs, manually versioned perspectives, synthetic native observations and a deterministic in-process exchange. Compare independent learning, symmetric merge, fixed insertion, local adjustment and residual-driven transfer. Record negative results and preservation failures as first-class research outputs.

## 15. Dependencies and open relay

- [SPEC-001 — Native observation schema](SPEC-001-UTN-CCC-Distance-Observation-Schema.md)
- [SPEC-005 — Residual localization and CDE operators](SPEC-005-Residual-Localization-and-CDE-Operators.md)
- [SPEC-006 — Perspective lifecycle](SPEC-006-Perspective-View-Lifecycle-and-Rollback.md)
- [SPEC-007 — BU and bridge interfaces](SPEC-007-Encoding-BU-and-Cross-BU-Bridge-Interfaces.md)
- [SPEC-008 — Reversible merge](SPEC-008-Reversible-Merge-and-Compatibility-Gates.md)
- [SPEC-010 — Incremental encoding and preservation](SPEC-010-Incremental-Encoding-and-Preservation-Gates.md)
- [EX-009 — Active and bidirectional distillation lab](../examples/EX-009-Active-and-Bidirectional-Distillation-Lab.md)
- [EXT-005 — LLM as Guest intelligence](../extensions/EXT-005-LLM-as-Guest-Intelligence-and-Method-Distillation.md)
- [EXT-006 — Assimilation intelligence](../extensions/EXT-006-Assimilation-Intelligence-and-Collective-Learning.md)
- [Falsification and negative results](../research/FALSIFICATION-AND-NEGATIVE-RESULTS.md)

Open research includes learning Guest-selection policies, detecting correlated evidence, selecting adaptation depth, preserving diversity over repeated transfers and comparing long-term costs against monolithic retraining. A protocol that repeatedly fails to produce validated gains at competitive cost must be revised rather than defended by architecture alone. No empirical superiority or biological equivalence is asserted here.

> Distill selectively. Assimilate through evidence. Preserve qualified intelligence. Exchange roles without erasing diversity.
