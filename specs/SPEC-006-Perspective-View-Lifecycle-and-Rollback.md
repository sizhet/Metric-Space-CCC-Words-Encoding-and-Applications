# SPEC-006 — Perspective View Lifecycle and Rollback

**Series:** Metric Space CCC Words Encoding and Applications (MSCWEA)  
**Authors:** Sizhe Tan & GPT-Obot  
**Release:** v0.1.0  
**Status:** Proposed engineering specification; conformance and runtime validation pending  
**License:** Apache-2.0

## 1. Purpose and normative scope

This specification defines the Perspective Control Plane of MSCWEA. A Perspective View is a versioned structural object that governs what is compared, how comparison is performed, what evidence is admissible, how information is folded, and which computational and decision policies are appropriate for a task.

The specification supports perspective selection, qualification, parallel evaluation, controlled evolution, suspension, rollback and reactivation. It does not replace the existing SI Subject-SOS role organization. Implementations MUST resolve subject and role references against the applicable external Subject-SOS specification rather than inventing a substitute role tree.

MUST, MUST NOT, SHOULD and MAY express proposed conformance requirements. They do not imply that a conforming runtime already exists.

Dependencies: [SPEC-001](SPEC-001-UTN-CCC-Distance-Observation-Schema.md), [SPEC-002](SPEC-002-Euclidean-Encoding-and-Distortion-Contract.md), [SPEC-003](SPEC-003-Evidence-Linked-Graph-Operations.md), [SPEC-004](SPEC-004-Two-Phases-Localization-Contract.md), and [SPEC-005](SPEC-005-Residual-Localization-and-CDE-Operators.md).

![Perspective control and lifecycle](../figures/Fig-007-Perspective-Control-and-Lifecycle.png)

*Conceptual architecture; not evidence of implemented functionality.*

## 2. Perspective View Object (PVO)

A PVO identifies a particular interpretation and operational policy for a comparison task. Its stable identity and immutable revision are distinct. A display name is not an identity, and two views with identical names are not necessarily compatible.

The minimum conceptual object is

$$P=(u,v,S,T,O,G,C,A,F,E,K,J),$$

where $u$ is identity, $v$ revision, $S$ a Subject-SOS reference, $T$ purpose and task scope, $O$ object scope, $G$ granularity, $C$ CCC specification, $A$ alignment and scoring references, $F$ folding policy, $E$ evidence policy, $K$ encoding policy, and $J$ decision policy. Qualification, provenance and dependencies accompany this object.

A perspective MUST NOT silently alter UTN identity, evidence or native observations. It may propose a different interpretation or a new observation under its own context. Changes to comparison semantics require a new revision. Pure display preferences may be stored separately.

## 3. Candidate data contract

The following YAML is illustrative, not a replacement for the canonical UTN or Subject-SOS schema. References are symbolic fixture identifiers. Production adapters MUST validate them against the authoritative registries.

```yaml
schema: mscwea.perspective-view/0.1
perspective_id: perspective:functional-similarity
revision: 3
parent_revision: 2
subject_sos_ref: subject-sos:fixture@1
purpose: functional-method-retrieval
scope:
  object_types: [method]
  domain_ref: domain:fixture@1
  granularity_ref: granularity:method@1
  exclusions_ref: exclusions:fixture@1
comparison:
  ccc_ref: ccc:functional@2
  alignment_ref: alignment:functional@1
  scoring_tree_ref: scoring:functional@2
  folding_ref: folding:functional@1
  distance_scale_ref: scale:normalized@1
  directionality: symmetric
policies:
  evidence_ref: evidence-policy:fixture@1
  encoding_ref: encoding-policy:fixture@2
  decision_ref: decision-policy:fixture@1
qualification:
  state: CANDIDATE
  qualified_scope_ref: null
  validation_report_ref: null
  expires_at: null
provenance:
  proposal_ref: proposal:fixture@1
  dependency_manifest_ref: manifest:fixture@1
  evidence_lineage_ref: lineage:fixture@1
```

Null qualification fields are intentional for a candidate. Operational publication MUST require a valid qualification report and explicit scope. Confidence, numerical uncertainty and optimization weight remain separate under SPEC-001. A PVO MUST retain explicit exclusions, unresolved alignment issues and competing interpretations where relevant.

## 4. Control-plane intervention contract

| Stage | Perspective intervention | Required safeguard |
|---|---|---|
| Object selection | Scope, membership and granularity | Retain exclusions and unresolved identities |
| CCC definition | Comparison dimensions and direction | Version semantic changes |
| Alignment | Comparable components and unmatched items | Preserve alignment leftovers |
| Scoring | Scoring tree and weights | Preserve component evidence |
| Folding | Scalarization and normalization | Retain pre-folding structure |
| Encoding | Dimension, objective and observation weights | Record residuals and qualification |
| Localization | Search policy, candidate budget | Account for missed or unexamined candidates |
| Decision | Acceptance and preservation gates | Independent native verification |

The Native Structural Plane retains observations and evidence. The Euclidean Computational Plane supplies derived coordinates, indexes and residuals. The Perspective Control Plane governs their use. No plane may bypass the authority boundaries of another.

## 5. Perspective lifecycle

The proposed states are CANDIDATE, EXPERIMENTAL, QUALIFIED, OPERATIONAL, SUSPENDED and ARCHIVED. QUALIFIED means validated for an explicitly bounded scope, not universally correct. An evolution candidate is a new CANDIDATE revision linked to its parent, not a mutation of an operational revision.

| Transition | Required gate |
|---|---|
| CANDIDATE → EXPERIMENTAL | Resolvable dependencies, declared scope and test plan |
| EXPERIMENTAL → QUALIFIED | Independent validation and preservation report |
| QUALIFIED → OPERATIONAL | Authorized publication and compatible dependency snapshot |
| OPERATIONAL → SUSPENDED | Invalid dependency, failed gate, expiry or authorized safety action |
| SUSPENDED → EXPERIMENTAL | Remediation plan and requalification request |
| Any non-archived state → ARCHIVED | Retention and dependency impact review |
| ARCHIVED → new CANDIDATE revision | Explicit reactivation proposal with lineage |

Failed qualification MUST preserve the failure report. Historical qualification is not transferable automatically to a new revision. Publication MUST NOT promote a candidate merely because it improves encoding stress.

## 6. Phase 0 — Perspective Localization

Phase 0 is an optional control stage preceding the two computational localization phases of SPEC-004. It selects one or more perspectives appropriate to the task. A task with a prescribed, qualified perspective may bypass active selection, but MUST record the prescribed revision.

Selection strategies include single-view selection, parallel complementary views and competitive evaluation of alternatives. An LLM or another BU MAY propose views; proposals MUST remain candidates until qualified. Experimental views MAY run in isolated evaluation mode but MUST NOT masquerade as operational results.

```text
select_views(task, registry, budget):
    candidates = retrieve_compatible_views(task, registry)
    qualified = filter_scope_and_dependencies(candidates, task)
    selected = rank_or_cover(qualified, task, budget)
    if selected is empty:
        return unresolved(NO_QUALIFIED_VIEW)
    return selection_record(selected, omitted_views, rationale,
                            budget, qualification_refs)
```

The selection record MUST include rejected or deferred alternatives, reasons, task scope and budget limitations. Parallel results MUST retain perspective identity. Unioning candidate sets does not establish a common native ranking. A final cross-view decision requires a declared aggregation policy or separate view-specific results.

## 7. Cross-perspective differential

For a fixed pair $(i,j)$ and perspective revision $p$, let $D_{ij}^{(p)}$ be its native folded distance and $\widehat D_{ij}^{(p)}$ its encoded distance. The within-view encoding residual is

$$R_{ij}^{(p)}=D_{ij}^{(p)}-\widehat D_{ij}^{(p)}.$$

For compatible perspectives $p,q$, a cross-view native differential may be defined as

$$\Delta_{ij}^{p,q}=D_{ij}^{(p)}-D_{ij}^{(q)}.$$

Compatibility MUST establish identity alignment, comparison semantics and a meaningful common scale. Identical numerical ranges alone do not qualify subtraction. Where compatibility is absent, the system SHOULD use explicitly qualified rank comparisons, neighborhood overlap, relational profiles or qualitative evidence comparison. It MUST NOT present an arbitrary scalar difference as a native contradiction.

Temporal differential compares revisions under a documented alignment. Coordinate movement alone is not evidence of structural evolution: rigid coordinate transformations and changed display projections may preserve all distances.

## 8. Perspective residual localization

Four residual classes MUST be distinguishable:

- Native structural residual: unresolved evidence, alignment or comparison conflict.
- Encoding residual: mismatch between native folded distance and derived Euclidean distance.
- Cross-perspective differential: meaningful divergence between views, not necessarily an error.
- Selection residual: failure attributable to choosing or omitting a perspective for a task.

Attribution may be uncertain or multi-causal. A residual case MUST preserve competing source hypotheses. For selection evaluation, an independently defined task loss $\ell$ can support a retrospective comparison:

$$r_{sel}=\ell(a_{selected},y)-\min_{p\in Q}\ell(a_p,y),$$

where $Q$ is the evaluated set of qualified alternatives and $y$ an independent reference outcome. This is an empirical comparison against evaluated alternatives, not an oracle bound over every possible perspective. Without independent outcomes, the case remains unresolved or exploratory.

## 9. Perspective evolution operators

The following operators extend the candidate CDE registry of SPEC-005 at the perspective level.

| Operator | Candidate effect |
|---|---|
| MERGE | Construct a compatible combined view |
| BRANCH | Preserve distinct comparison purposes or conflicting requirements |
| REFINE | Improve granularity, alignment or scoring specification |
| REWEIGHT | Change declared comparison priorities |
| EXPAND | Extend qualified scope through new validation |
| RESTRICT | Narrow scope where reliability is insufficient |
| RELAY | Import a candidate method or perspective from another BU |
| RETIRE | Remove a view from operational selection while preserving history |
| REACTIVATE | Propose a new revision derived from an archived view |

Each proposal MUST identify parent revision, affected dependencies, intended benefit, opposing evidence, preservation criteria, validation scope and rollback plan. Scope expansion is not qualified by tests confined to the original scope. Merge MUST NOT erase legitimate perspective differences merely to simplify computation.

## 10. Two-Ways CCC and qualification gates

Perspective evaluation MUST investigate both supporting and opposing evidence. An evaluation plan SHOULD include tasks on which the perspective is expected to fail, alternative views, held-out cases, sensitivity to scoring weights and evidence independence checks.

Qualification requires identity and dependency conformance, semantic compatibility, task-specific performance, coverage accounting, evidence traceability and preservation of protected capabilities. Thresholds MUST be declared before acceptance evaluation. Missing required evidence produces a deferred or failed gate, not a default pass.

The view MUST NOT define its own success solely by agreement with its own scores. Repeated transmission of one source through multiple BUs MUST NOT be counted as independent corroboration. Humanistic and normative differences may remain legitimate explicit leftovers rather than being resolved by a numerical vote.

## 11. Three-layer rollback and dependency governance

**Perspective rollback** restores an eligible prior perspective revision or operational pointer. **Computational rollback** restores or rebuilds compatible encoding artifacts, distortion qualifications and search indexes. **Structural rollback** reverts authorized native deltas through the CDE mechanism, subject to independent dependency and preservation checks.

These are separate operations. Rolling back a view MUST NOT automatically erase independently valid native evidence acquired while it was active. Conversely, restoring a prior perspective pointer MUST NOT silently reuse incompatible current indexes.

Every artifact MUST declare its dependency revisions. A rollback planner MUST compute the affected dependency closure, classify artifacts as reusable, stale, rebuild-required or requiring structural review, and validate a consistent publication manifest. Concurrent commits require revision checks. Publication SHOULD use an atomic manifest switch or equivalent isolation; on failure, the previous consistent snapshot remains active. Historical snapshots and audit records remain resolvable subject to retention and access policies.

## 12. API and failure semantics

| Operation | Contract |
|---|---|
| `propose_view` | Create immutable candidate revision |
| `evaluate_view` | Execute isolated evaluation and record evidence |
| `qualify_view` | Apply declared gates within scope |
| `publish_view` | Authorized consistent snapshot publication |
| `select_views` | Return qualified selection and explicit leftovers |
| `compare_views` | Return qualified differential or incompatibility |
| `propose_evolution` | Create candidate CDE delta |
| `plan_rollback` | Compute dependency impact without mutation |
| `execute_rollback` | Apply authorized, validated rollback plan |
| `suspend_view` | Prevent new operational selection |

Proposed errors include `UNRESOLVED_SUBJECT_SOS`, `SCOPE_NOT_QUALIFIED`, `INCOMPATIBLE_COMPARISON`, `STALE_DEPENDENCY`, `INSUFFICIENT_EVIDENCE`, `PRESERVATION_FAILED`, `REVISION_CONFLICT`, `ROLLBACK_UNSAFE` and `UNAUTHORIZED_COMMIT`. Failure responses MUST distinguish retryable failures from invalid requests and MUST NOT silently substitute another perspective.

## 13. Analytical conformance fixtures

### Fixture A: perfect encoding, incorrect perspective selection

For query $Q$ and candidates $A,B$, let the functional view assign native distances $(0.1,0.8)$ and the structural view assign $(0.8,0.1)$. Each view can realize these query distances exactly on a line, with $Q=0$ and candidates at the specified positive coordinates. No additional pair observation is assumed.

If an independent functional retrieval task identifies $A$ as relevant, selecting the structural view and returning only its nearest candidate $B$ fails the task despite zero encoding residual on both observed pairs. Under binary retrieval loss, the selected view has loss 1 and the evaluated functional alternative loss 0. The selection residual is 1. This does not invalidate the structural view for its own purpose.

### Fixture B: rollback with independent evidence

View revision 2 uses scoring policy 2 and encoding E2. Revision 3 changes the scoring policy and produces E3 and index I3. During revision 3, independently validated evidence Z is acquired. A rollback to revision 2 MUST reject I3 unless compatibility is separately established. It MAY reuse E2 if all dependencies remain valid; otherwise it must rebuild. Z remains preserved unless an independent structural review rejects it. A pointer change alone is not a complete rollback.

## 14. Bottom-up conformance tests

All tests below are proposed acceptance fixtures, not executed results.

| ID | Input or action | Expected result |
|---|---|---|
| PV-01 | Unresolved Subject-SOS reference | Reject qualification |
| PV-02 | Same label, distinct UTN identities | Keep views distinct |
| PV-03 | Modify operational scoring policy | Require new revision |
| PV-04 | Candidate without validation report | Block operational publication |
| PV-05 | Qualified view outside its scope | Reject operational selection |
| PV-06 | Expired or invalid dependency | Suspend or exclude affected view |
| PV-07 | Prescribed qualified view | Record revision; permit Phase 0 bypass |
| PV-08 | Parallel views with incompatible scales | Keep results separate |
| PV-09 | Budget omits eligible alternatives | Record explicit selection leftovers |
| PV-10 | Equal numeric ranges, incompatible semantics | Reject scalar differential |
| PV-11 | Rigid rotation of coordinates | Do not infer native structural change |
| PV-12 | Fixture A | Detect selection failure despite zero encoding residual |
| PV-13 | Repeated copies of one evidence source | Do not inflate independent support |
| PV-14 | Candidate improves stress but fails protected task | Reject qualification |
| PV-15 | Expand scope without new validation | Reject expanded qualification |
| PV-16 | Fixture B | Preserve independent evidence; invalidate incompatible index |
| PV-17 | Concurrent publication changes expected revision | Reject stale commit |
| PV-18 | Rollback cannot restore consistent manifest | Retain previous consistent snapshot; report failure |
| PV-19 | Archived view requested for production | Require reactivation and requalification |
| PV-20 | Unauthorized publication request | Reject without mutation |

The MVP SHOULD begin with manually authored, version-fixed views, a small registry, explicit comparison contexts and deterministic fixtures. Automated perspective proposal, competitive selection and method learning are subsequent extensions. Test reports MUST record inputs, versions, expected and actual outputs, and unresolved failures.

## 15. Research boundaries and Relay

Perspective selection, evolution operator selection and rollback planning are themselves potential Method Learning objects. Their successful and unsuccessful calling paths SHOULD be retained with task scope, evidence and cost. Learning MUST remain separate from commit authority.

The proposed lifecycle and field names require formal conformance review against existing SI, UTN, Subject-SOS and CDE contracts. No runtime performance or biological claim is established by this specification. Open questions include cross-view qualification, automated discovery of useful perspectives, budget allocation among competing views, and efficient dependency-aware rollback at scale.

Related documents: [MSCWEA-009](../papers/MSCWEA-009-Perspective-Governed-Encoding-and-Learning.md), [EX-006](../examples/EX-006-Perspective-Selection-and-Rollback-Lab.md), [SPEC-007](SPEC-007-Encoding-BU-and-Cross-BU-Bridge-Interfaces.md), and [MVP Validation Roadmap](../research/MVP-VALIDATION-ROADMAP.md).

> Govern the view before trusting the computation.  
> Preserve meaningful differences.  
> Qualify before publication.  
> Roll back consistently, and learn how to observe.
