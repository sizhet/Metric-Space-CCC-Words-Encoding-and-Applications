# Falsification and Negative Results

**Series:** Metric Space CCC Words Encoding and Applications (MSCWEA)  
**Authors:** Sizhe Tan & GPT-Obot  
**Release:** v0.1.0  
**Status:** Prospective research governance protocol; open validation  
**License:** Apache-2.0

## 1. Purpose and epistemic boundary

MSCWEA treats falsification as both a constraint on research claims and a potential source of growing intelligence. A failed encoding, an omitted candidate, an incompatible bridge, or a rejected distillation may reveal a better representation, a missing condition, or a superior competing method. None of these outcomes automatically produces new intelligence: the residual must first be localized and its interpretation independently qualified.

This document establishes the negative-result policy for the release. It complements [Claims and Evidence](CLAIMS-AND-EVIDENCE.md), [Structural Claims Registry](STRUCTURAL-CLAIMS-REGISTRY.md), [Testable Hypotheses](TESTABLE-HYPOTHESES.md), [Baselines and Related Work](BASELINES-AND-RELATED-WORK.md), [Open Residuals and Relay](OPEN-RESIDUALS-AND-RELAY.md), and the [MVP Validation Roadmap](MVP-VALIDATION-ROADMAP.md).

No new empirical experiment is reported here. The mathematical counterexamples below are analytic fixtures, not measured performance results. The proposed failure scenarios are prospective tests, not a claim that the complete runtime exists or has already failed. Negative outcomes must be published with the same care as favorable outcomes.

![MSCWEA research framework](../figures/Fig-001-MSCWEA-Research-Grand-Map.png)

## 2. Distinguish the kinds of failure

| Class | Meaning | Required response |
|---|---|---|
| Logical counterexample | A valid instance contradicts a universal statement under its stated assumptions | Refute or restrict that statement |
| Numerical failure | An implementation violates an expected numerical invariant or tolerance | Diagnose solver, precision, or formulation |
| Conformance failure | A mandatory specification or preservation gate fails | Block promotion; retain evidence |
| Comparative negative result | A challenger outperforms the proposed method on a declared endpoint | Report the loss and its scope |
| Inconclusive result | Evidence cannot distinguish the competing explanations | Retain uncertainty; design a better test |
| Operational failure | A resource, interface, dependency, or execution failure prevents completion | Record failure and assess impact on coverage |
| Invalid experiment | A protocol defect, leakage, or broken assumption invalidates interpretation | Retain the record; rerun under a corrected protocol |
| Not assessed | No valid evaluation has been conducted | Do not infer success or failure |

A failed statistical significance test is not evidence of equivalence. Equivalence requires a separately specified margin and an appropriate test. An implementation defect does not by itself refute an architectural hypothesis. Conversely, a mathematical counterexample cannot be dismissed merely because a particular implementation performs well on other inputs.

## 3. Analytic adversarial fixtures

### F-01: A valid metric need not be Euclidean

Consider four vertices of a cycle with adjacent distances 1 and opposite distances 2. This shortest-path metric satisfies the triangle inequality. If it admitted an exact Euclidean embedding, each of the two vertices adjacent to both opposite endpoints would have to lie at the midpoint of their length-2 segment. They would coincide, contradicting their mutual distance of 2. Thus exact Euclidean representation is impossible in any dimension.

This refutes a universal exact-embedding claim, not the usefulness of approximate encoding. See [MSCWEA-002](../papers/MSCWEA-002-Native-CCC-Metric-and-Relational-Spaces.md) and [EXT-003](../extensions/EXT-003-Non-Euclidean-Directional-and-Multi-Plane-Encoding.md).

### F-02: Symmetry can destroy directional intelligence

For directional observations 0.8 and 0.1 on the same declared scale, any single symmetric distance s has maximum absolute error at least (0.8 - 0.1)/2 = 0.35. The midpoint 0.45 attains this bound. The directional observations must remain accessible; a symmetric surrogate cannot replace them.

### F-03: Folding is not inversion

The two raw component vectors (0.1, 0.9) and (0.5, 0.5) both have arithmetic mean 0.5. A folded scalar cannot distinguish them. A vector coordinate derived from that scalar cannot reconstruct the missing components without additional information. Evidence drilldown must resolve stored native records, not pretend to invert a lossy map.

### F-04: Nearest encoded object need not be the nearest native object

Let native query distances for A and B be 0.1 and 0.2, while encoded distances are 0.3 and 0.15. A fixed vector top-1 search returns B and misses A. This is a ranking counterexample, not a claim that the two distance lists describe an entire metric space.

For a certified per-candidate error bound epsilon, the lower bound is max(0, encoded distance - epsilon). Exclusion from a native threshold query is safe only if that lower bound strictly exceeds the threshold, with matching scope, version, relation, and numerical tolerance. A maximum error observed on training pairs is not automatically such a certificate.

### F-05: Better aggregate loss can conceal protected capability loss

A candidate system with lower aggregate error can still lose a critical neighborhood, task capability, or minority perspective. For example, an RMSE decrease from 0.20 to 0.12 does not compensate for a protected recall decrease from 0.98 to 0.90 when the minimum recall is 0.95. These are illustrative values, not measured results. Hard gates are not interchangeable with soft objective weights.

### F-06: Evidence echoes are not independent corroboration

If three BUs relay the same root observation, three holders do not constitute three independent observations. Distinct root identifiers are also insufficient to establish independence when sources share an upstream dependency. A confidence increase based solely on repeated transmission is invalid.

## 4. Prospective falsification matrix

The following tests target the twenty RC research claims. Hypothesis and residual identifiers must be resolved against their respective registries rather than inferred from numeric coincidence.

| Test | Claim | Adversarial test and negative outcome to retain |
|---|---|---|
| FT-01 | RC-01 | Compare metric, nonmetric, directional and sparse inputs; retain unacceptable distortion or unusable neighborhoods. |
| FT-02 | RC-02 | Attempt drilldown after folding, version changes and missing evidence; retain unresolved or incorrect provenance. |
| FT-03 | RC-03 | Compare stress, minimax and protected hybrid objectives; retain critical-pair regression or excessive cost. |
| FT-04 | RC-04 | Execute graph queries and unauthorized mutation attempts; retain broken references, silent native writes or unusable investigation workflows. |
| FT-05 | RC-05 | Compare exhaustive native, native index and vector-assisted search; retain false exclusions, recall loss and total-cost disadvantage. |
| FT-06 | RC-06 | Compare residual-guided, random and uncertainty-driven investigation at equal budgets; retain lower independently verified discovery yield. |
| FT-07 | RC-07 | Include false merge and branch proposals; retain incorrect structural commits or failure to distinguish map defects from native defects. |
| FT-08 | RC-08 | Use overlapping closures and identical centroids with different internal structures; retain missed members and double counting. |
| FT-09 | RC-09 | Compare perspective-sensitive relational computation with qualitative and multi-criteria analysis; retain misleading quantification or loss of meaningful disagreement. |
| FT-10 | RC-10 | Change comparison policy without changing object identity; retain silent perspective mixing or untraceable policy changes. |
| FT-11 | RC-11 | Compare fixed, parallel and learned perspective selection; retain selection regret, missed perspectives or invalid rollback. |
| FT-12 | RC-12 | Compare unconditioned global, conditioned global, independent, federated and hybrid architectures; retain specialist disadvantages under matched resources. |
| FT-13 | RC-13 | Test misleading anchors, incompatible CCC semantics and stale bridges; retain incorrect alignment, false transfer or irreversible merge. |
| FT-14 | RC-14 | Compare base–guest, symmetric merge and external calling; retain negative transfer, preservation failure or lack of independent assimilation. |
| FT-15 | RC-15 | Compare active, passive and exploratory distillation; retain missed discoveries, circular evidence and higher acquisition cost. |
| FT-16 | RC-16 | Compare incremental and periodic batch reconstruction with equal access to cached native observations; retain path-dependent degradation or higher lifecycle cost. |
| FT-17 | RC-17 | Test long-tail workloads with conditioned global and branching alternatives; retain fragmentation costs or failure to protect core and tail capabilities. |
| FT-18 | RC-18 | Run longitudinal multi-population comparisons; retain coordination overhead, diversity collapse or inferior validated gain per cost. |
| FT-19 | RC-19 | Compare independently specified functional constraints across substrates; retain disanalogies and alternative explanations; require independent biological evidence. |
| FT-20 | RC-20 | Test extracted research operators on unseen problems against unaided, chronological-summary and generic-checklist controls; retain failure to transfer. |

All FT entries are planned evaluations. A favorable result on a synthetic fixture cannot close a broad architectural or biological claim.

## 5. Mandatory adversaries and fair comparison

The following challengers must not be removed merely because they outperform MSCWEA:

- Conditioned global architectures that preserve multiple perspectives without physically separate BUs.
- Native indexing methods that avoid encoding distortion entirely.
- Periodic batch reconstruction with the same native observation cache as incremental methods.
- Passive and randomized exploration that may discover opportunities outside an active calling policy.
- External guest calling that may be cheaper than assimilation for rare or changing tasks.
- Generic scientific method checklists that may transfer better than the extracted MSCWEA research operators.

Freeze task splits, evaluation metrics, stopping rules, resource budgets, seeds, protected capabilities, and baseline tuning allowances before confirmatory evaluation. Report equal-capacity and equal-cost comparisons separately where both are meaningful. Include build, update, routing, verification, communication, audit, rollback and maintenance costs. Report failed runs and coverage, not just successful executions. Use uncertainty intervals appropriate to the experimental unit; repeated observations of the same task or evidence source are not independent replicates.

## 6. Hard gates and research qualification

A candidate must not be promoted when an applicable mandatory gate fails or remains unassessed. A gate marked not applicable requires an explicit authorized rationale. A successful performance result does not waive native integrity, evidence resolution, certified bound safety, structural authorization, perspective governance, bridge compatibility, distillation qualification, preservation or reversibility.

The roadmap's pilot targets (such as 95% heuristic recall and 20% cost reduction) are proposed thresholds, not established achievements. They must be frozen for a particular experiment. Zero observed certified false exclusions is a necessary test outcome, but finite tests alone do not prove universal safety; the certificate and its assumptions require separate qualification.

A comparative loss can coexist with full conformance. A conformant system may simply be less useful than a challenger. Record both facts rather than collapsing them into one score.

## 7. Negative-result record contract

The following YAML is an illustrative template, not an executed experiment record. Stable identifiers and immutable artifact references should be assigned by the implementation.

```yaml
record_id: NR-TEMPLATE-001
revision: 1
release: v0.1.0
claim_refs: [RC-05]
test_refs: [FT-05]
status: NOT_ASSESSED
failure_class: null
scope:
  task: native_threshold_localization
  perspective_version: null
  native_snapshot: null
  encoding_snapshot: null
protocol:
  baseline: exhaustive_native
  candidate: euclidean_assisted
  dataset_digest: null
  code_revision: null
  seeds: []
  resource_budget: null
  preregistered_gates: []
results:
  metrics: []
  uncertainty: null
  coverage: null
  gate_outcomes: []
  raw_artifact_refs: []
provenance:
  evidence_roots: []
  dependency_refs: []
  independent_review: NOT_ASSESSED
localization:
  candidate_causes: []
  confirmed_causes: []
  explicit_unknowns: []
disposition:
  claim_revision_proposal: null
  runtime_promotion: BLOCKED
  residual_refs: []
  next_relay: null
```

An executed record must include expected and observed outcomes, environment, versions, reproduction steps, and relevant raw evidence. Record invalid runs as invalid rather than deleting them. Protect confidential data through appropriate access controls or redaction; preserve enough provenance to explain what cannot be independently inspected. A correction supersedes a record but does not silently overwrite its history.

## 8. Falsification-driven CDE and rollback

![Encoding residual-driven structural evolution](../figures/Fig-005-Encoding-Residual-Driven-Structural-Evolution.png)

```mermaid
flowchart TD
    A[Negative result or counterexample] --> B[Preserve evidence and scope]
    B --> C[Check protocol and assumptions]
    C --> D{Valid interpretation?}
    D -->|No| E[Record invalid or inconclusive result]
    D -->|Yes| F[Localize claim and failure source]
    F --> G[Propose restricted claim or structural delta]
    G --> H{Independent qualification and preservation}
    H -->|Pass| I[Versioned commit and downstream revalidation]
    H -->|Fail or unknown| J[Reject defer or branch]
    E --> K[Explicit residual and relay]
    I --> K
    J --> K
```

Possible claim operations include CLARIFY, RESTRICT, BRANCH, EXTEND, RETIRE and SUPERSEDE. These are candidate research-governance operations, not replacements for the runtime operator registry in [SPEC-005](../specs/SPEC-005-Residual-Localization-and-CDE-Operators.md).

Localize failure among native observation, folding, encoding, candidate selection, perspective, method, interface, assimilation and evaluation protocol before proposing a delta. Never alter correct native evidence solely to improve embedding fit. A rollback changes the active version, not the historical evidence. Revalidate dependent results and preserve later independent intelligence where compatible.

## 9. Minimal executable policy fixture

The following standard-library Python checks illustrate the distinction between conformance and comparative qualification. They do not implement the MSCWEA runtime or establish any empirical advantage.

```python
from fractions import Fraction as F


def safe_exclude(encoded, bound, threshold, certified, same_scope):
    return (certified and same_scope and bound >= 0
            and max(F(0), encoded - bound) > threshold)


def disposition(gates, comparative_result):
    if any(g != 'PASS' for g in gates):
        return 'BLOCKED'
    if not gates:
        return 'BLOCKED'
    return {'WIN': 'SUPPORTED_IN_SCOPE',
            'LOSS': 'NEGATIVE_COMPARATIVE_RESULT',
            'UNKNOWN': 'INCONCLUSIVE'}[comparative_result]


assert (F(1, 10) + F(9, 10)) / 2 == F(1, 2)
assert (F(1, 2) + F(1, 2)) / 2 == F(1, 2)
assert max(abs(F(8, 10)-F(45, 100)),
           abs(F(1, 10)-F(45, 100))) == F(35, 100)
assert safe_exclude(F(8, 10), F(1, 10), F(5, 10), True, True)
assert not safe_exclude(F(6, 10), F(1, 10), F(5, 10), True, True)
assert not safe_exclude(F(8, 10), F(1, 10), F(5, 10), False, True)
assert not safe_exclude(F(8, 10), F(1, 10), F(5, 10), True, False)
assert disposition(['PASS', 'FAIL'], 'WIN') == 'BLOCKED'
assert disposition(['PASS', 'NOT_ASSESSED'], 'WIN') == 'BLOCKED'
assert disposition([], 'WIN') == 'BLOCKED'
assert disposition(['PASS'], 'LOSS') == 'NEGATIVE_COMPARATIVE_RESULT'
assert disposition(['PASS'], 'UNKNOWN') == 'INCONCLUSIVE'
assert disposition(['PASS'], 'WIN') == 'SUPPORTED_IN_SCOPE'
print('13 policy fixture assertions passed')
```

The simplified function assumes that applicable gates have already been enumerated and that any authorized non-applicability has been resolved outside the function. A production implementation must verify gate completeness, evidence lineage, scope, authorization and version consistency rather than trust supplied strings or booleans.

## 10. Publication and relay policy

Publish negative results alongside positive results in the same release or a linked follow-up. Include the original prediction, competing explanation, experimental scope, outcome, limitations and next action. Do not retrospectively redefine success without labeling the revised analysis exploratory. Do not suppress a baseline because it wins, or describe an unexecuted test as passed.

A useful relay packet may contain a minimal counterexample, a reproducible failed run, a narrowed claim, a candidate replacement method, or an unresolved question. Assign the packet to the relevant residual in [Open Residuals and Relay](OPEN-RESIDUALS-AND-RELAY.md). A negative result can close a particular claim while opening a more productive research direction. Relay qualification is separate from runtime assimilation qualification.

## 11. Acceptance checklist

| ID | Required behavior | Validation route |
|---|---|---|
| AC-01 | Distinguish universal claims from empirical hypotheses | Review |
| AC-02 | Preserve raw observations despite folding collision | Analytic fixture and runtime test |
| AC-03 | Preserve directional distinctions | Analytic fixture and runtime test |
| AC-04 | Reject uncertified or stale pruning bounds | Policy fixture; runtime test |
| AC-05 | Retain equality-boundary candidates | Policy fixture; runtime test |
| AC-06 | Block failed or unassessed mandatory gates | Policy fixture; runtime test |
| AC-07 | Separate comparative loss from conformance failure | Policy fixture; review |
| AC-08 | Preserve inconclusive and invalid results | Record review |
| AC-09 | Include strong competitive baselines | Protocol review |
| AC-10 | Detect evidence echoes and dependencies | Provenance test |
| AC-11 | Preserve negative records across rollback | Persistence test |
| AC-12 | Revalidate affected downstream claims | Dependency test |
| AC-13 | Report full lifecycle cost and coverage | Benchmark review |
| AC-14 | Avoid claiming unexecuted experiments or biological equivalence | Release review |

The analytic and policy fixtures provide only limited support for the corresponding rules. Runtime, benchmark and release-level acceptance remain open until independently evaluated.

## 12. Closing principle

**Challenge the claim. Preserve the evidence. Localize the failure. Qualify the delta. Relay the residual.**

MSCWEA should evolve through independently qualified improvements, not through the accumulation of favorable narratives. A strong counterexample is a valuable contribution even when it defeats a central proposal. The purpose of Collective Learning is not to preserve every proposed method, but to preserve the evidence, diversity and accountable learning process from which better methods can grow.
