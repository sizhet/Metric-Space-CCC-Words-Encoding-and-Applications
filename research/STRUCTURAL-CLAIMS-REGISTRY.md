# Structural Claims Registry

**Series:** Metric Space CCC Words Encoding and Applications (MSCWEA)  
**Authors:** Sizhe Tan & GPT-Obot  
**Release:** v0.1.0  
**Status:** Candidate research registry; open validation  
**License:** Apache-2.0

## 1. Purpose and scope

This registry treats research claims as first-class, versioned Structural Intelligence Objects. It complements [Claims and Evidence](CLAIMS-AND-EVIDENCE.md), which organizes the evidence supporting the research program. The registry instead defines the identity, scope, dependencies, qualification conditions, falsifiers and evolution policy of each claim.

The twenty RC identifiers preserve the contribution index established for MSCWEA. They are local identifiers, not globally registered UTNs. Their meanings must not silently change between releases. The registry is a candidate governance interface, not a replacement for the existing Subject-SOS, CCC or MTU specifications.

![MSCWEA research grand map](../figures/Fig-001-MSCWEA-Research-Grand-Map.png)

## 2. Claim object contract

Each claim has an immutable revision and a stable identity. A claim may contain a mathematical component, an architectural proposal and an empirical hypothesis; qualification of one does not qualify the others.

```yaml
claim_id: RC-05
revision: 1
release: v0.1.0
kind: conditional_architecture
statement: Euclidean candidate localization can assist native CCC verification.
scope: declared relation, perspective, observation and encoding versions
assumptions:
  - native verification is available
  - deterministic exclusion requires a certified applicable bound
dependencies: [RC-01, RC-02, RC-03]
evidence_refs: [EX-004, SPEC-004]
evidence_classes: [M, S, F]
qualification: OPEN
validation_gate: preserve declared recall and compare lifecycle cost
falsifier: candidate omission under claimed complete coverage
residual: real workload cost and coverage remain unmeasured
supersedes: null
```

Required fields are identity, revision, statement, kind, scope, assumptions, dependencies, evidence references, qualification, validation gate and falsifier. Unknown evidence or unresolved scope must be explicit. Evidence references identify intended artifacts, not automatic proof of their contents. Evidence classes follow the companion registry: M mathematical, S specification, F fixture, R rationale, E empirical and X external replication.

## 3. Qualification semantics

- `OPEN`: proposed or insufficiently qualified for the declared scope.
- `SUPPORTED_IN_SCOPE`: a specific revision has adequate evidence for an explicitly bounded claim.
- `REFUTED_IN_SCOPE`: a valid counterexample defeats the declared claim in its scope.
- `SUPERSEDED`: a newer revision replaces the operational claim while preserving history.

Operational suspension is separate from epistemic qualification. A supported claim can become unusable when its required versions or evidence are unavailable. Conversely, an open hypothesis can be used in a sandbox experiment without being represented as established knowledge.

All twenty entries below are initialized as OPEN at the program-claim level. Conditional mathematics and synthetic fixtures may support narrower subclaims. This conservative initialization does not erase such support; it prevents promotion of an entire research direction on the basis of a small example. No new empirical or independent replication evidence is asserted by this document.

## 4. Wave A — Computational intelligence

| ID | Scoped structural claim | Dependencies | Evidence classes / planned references |
|---|---|---|---|
| RC-01 | Explicit CCC observations can be approximated in a Euclidean computational plane under a declared representation policy. | None | M,S,F / MSCWEA-002–003, SPEC-002, EX-001 |
| RC-02 | Pair observations can retain native alignment, evidence, scoring and folding lineage independently of coordinates. | None | S,F / SPEC-001, EX-002 |
| RC-03 | Minimax and other distortion objectives can expose explicit representation residuals without silently replacing native observations. | RC-01, RC-02 | M,S,F / MSCWEA-004, EX-002 |
| RC-04 | Evidence-linked graph operations can connect computational neighborhoods to native investigations and governed proposals. | RC-01, RC-02 | S,F / MSCWEA-005, SPEC-003 |
| RC-05 | Euclidean candidate localization can reduce native evaluation work on suitable workloads while preserving declared coverage through verification. | RC-01–03 | M,S,F / MSCWEA-006, SPEC-004, EX-004 |

### Qualification and falsification gates

| ID | Required test | Failure or limiting evidence |
|---|---|---|
| RC-01 | Compare weighted stress, minimax and dimensional alternatives on held-out pairs; report coverage. | No acceptable representation within resource and distortion budgets. This limits the scoped utility, not the existence of embeddings. |
| RC-02 | Reconstruct the original observation and its provenance after encoding, update and rollback. | Lost or incorrectly linked native evidence; silent replacement by vector distance. |
| RC-03 | Verify residual sign, scale and decomposition; compare worst-case and average distortion. | Invalid decomposition across incomparable scales, or a protected-pair regression hidden by aggregate improvement. |
| RC-04 | Trace graph selections to native evidence and enforce query/proposal/commit separation. | A display operation mutates authoritative relations without qualification. |
| RC-05 | Compare exhaustive native search, fixed top-K, adaptive search and certified pruning; measure recall and full cost. | A missed qualified candidate under a completeness claim, or no cost advantage at equal quality. |

For RC-05, if an applicable certified bound satisfies $|D_i-\hat D_i|\le\epsilon_i$, exclusion at threshold $T$ is safe only when $\max(0,\hat D_i-\epsilon_i)>T$. An observed training maximum is not automatically such a bound. Approximate search without certified coverage must report its limitations.

## 5. Wave B — Structural intelligence

| ID | Scoped structural claim | Dependencies | Evidence classes / planned references |
|---|---|---|---|
| RC-06 | Encoding residuals may provide useful calling signals for structural investigation. | RC-02, RC-03 | R,S,F / MSCWEA-007, SPEC-005 |
| RC-07 | Independently qualified residual investigations may motivate merge, branch or other CDE operators. | RC-06 | S,F,R / EX-003, SPEC-005 |
| RC-08 | Closures may be represented recursively while retaining membership, boundary and internal structure. | RC-01, RC-02 | S,F,R / MSCWEA-008, EX-005, EXT-002 |
| RC-09 | Selected humanistic relations can be expressed as contextual digital comparison objects without claiming complete quantification. | RC-02, RC-04 | R,S,F / EXT-001 |
| RC-10 | Perspective View can be governed as an explicit, versioned control object for comparison and encoding. | RC-02 | S,R / MSCWEA-009, SPEC-006 |
| RC-11 | Perspective selection, competition, rollback and learning may improve task-specific localization and preserve alternatives. | RC-05, RC-10 | S,F,R / EX-006, SPEC-006 |

| ID | Required test | Failure or limiting evidence |
|---|---|---|
| RC-06 | Compare residual-driven investigation against random, uncertainty-driven and native-only acquisition at equal budget. | No improvement in independently qualified discoveries; residuals mostly reflect representation artifacts. |
| RC-07 | Validate proposed deltas using independent supporting and opposing evidence and preservation gates. | Merge or branch accepted solely to improve embedding fit; protected native structure damaged. |
| RC-08 | Test overlapping membership, internal heterogeneity and recursive retrieval against flat search. | Centroid or aggregate descriptor hides decisive internal distinctions; invalid pruning. |
| RC-09 | Compare contextual interpretations and evidence traceability with nonnumeric alternatives. | Numerical representation erases normative disagreement or creates unsupported rankings. |
| RC-10 | Reproduce a comparison under a pinned perspective and trace changes to their governing policy. | Undeclared perspective changes alter results or provenance is lost. |
| RC-11 | Compare fixed, selected and parallel perspectives on held-out tasks; test rollback. | Selection regret exceeds baselines or rollback leaves invalid dependent artifacts active. |

The sign of an encoding residual is not a merge or branch decision. A native relation can be correct even when its representation is poor. Cross-perspective differences are meaningful only under declared comparison semantics; incompatible scales must not be subtracted as if equivalent.

## 6. Wave C — Growing intelligence ecology

| ID | Scoped structural claim | Dependencies | Evidence classes / planned references |
|---|---|---|---|
| RC-12 | Federated professional encoding BUs may preserve local competence while supporting cross-domain tasks. | RC-05, RC-10 | R,S,F / MSCWEA-010, EX-008 |
| RC-13 | Sparse bridges and reversible compatibility-gated integration can enable selective cross-BU cooperation. | RC-02, RC-12 | S,F / MSCWEA-011, SPEC-007–008, EX-007 |
| RC-14 | Base–Guest distillation can transfer selected structural intelligence without requiring complete coordinate or model merger. | RC-02, RC-13 | S,F,R / MSCWEA-012, SPEC-009 |
| RC-15 | Active and bidirectional distillation may improve validated learning yield while preserving independent local capabilities. | RC-06, RC-14 | R,S,F / EX-009, EXT-005–006 |
| RC-16 | Incremental encoding with preservation gates may reduce update cost relative to reconstruction for suitable workloads. | RC-03, RC-12 | M,S,F / MSCWEA-013, SPEC-010, EX-010 |
| RC-17 | Long-tail interference may justify professional branching rather than forced global integration. | RC-12, RC-16 | R,S,F / MSCWEA-013, EX-010 |
| RC-18 | Multi-population evolution with selective transfer may provide competitive lifecycle intelligence scaling. | RC-12–17 | R,S,F / MSCWEA-014, EXT-006 |
| RC-19 | Shared functional constraints may contribute to partial organizational convergence across biological and digital substrates. | RC-18 (motivation only) | R,F / EXT-007 |
| RC-20 | A research calling graph may yield transferable research method operators after independent qualification. | None (retrospective case draws on RC-01–19) | R,S,F / EXT-008 |

| ID | Required test | Failure or limiting evidence |
|---|---|---|
| RC-12 | Compare isolated specialists, federation, unconditioned global and conditioned global systems at matched quality and resources. | Conditioned global system dominates in quality, preservation and lifecycle cost. |
| RC-13 | Test held-out anchors, semantic compatibility, bridge recall and selective rollback. | Geometric alignment hides semantic incompatibility; bridge omission is reported as complete search. |
| RC-14 | Verify guest payload independently; compare fixed insertion, local adjustment and reconstruction. | Negative transfer or dependence on the original guest is mistaken for local assimilation. |
| RC-15 | Compare passive, active and mixed exploration under equal acquisition budgets; track root evidence. | Active policy misses valuable unexpected knowledge or circular relay inflates confidence. |
| RC-16 | Compare incremental and periodic batch challengers using identical native observation reuse rights. | Accumulated drift, maintenance or rollback cost defeats the claimed advantage. |
| RC-17 | Measure core and tail quality under controlled heterogeneity and capacity; compare conditioned alternatives. | Branching offers no benefit after accounting for routing and duplication costs. |
| RC-18 | Run longitudinal, matched-budget experiments with changing tasks and populations. | Coordination overhead, negative transfer or homogenization outweighs validated gains. |
| RC-19 | Use independent biological evidence and competing evolutionary explanations. | Apparent similarities disappear under functional controls or are explained by unrelated mechanisms. |
| RC-20 | Compare operator-guided research with chronological summaries, unguided research and generic checklists on new problems. | No reproducible transfer advantage or increased unsupported conclusions. |

## 7. Dependency graph and granularity

Dependencies above are conservative review dependencies, not a deductive proof graph. A failure of an efficiency hypothesis need not invalidate an observation schema. RC-19 uses RC-18 as research motivation, not biological evidence. RC-20 is a retrospective methodological case and does not establish the other claims.

```mermaid
graph TD
  A[RC-01 to RC-05: computational plane] --> B[RC-06 to RC-11: structural governance]
  A --> C[RC-12 to RC-18: intelligence ecology]
  B --> C
  C -. motivation only .-> D[RC-19: convergence hypothesis]
  A -. retrospective case .-> E[RC-20: research method learning]
  B -. retrospective case .-> E
  C -. retrospective case .-> E
  D -. retrospective case .-> E
```

Each RC may be refined into scoped subclaims, for example RC-05.a for the conditional pruning inequality and RC-05.b for workload efficiency. A subclaim identifier is a candidate local naming convention. The parent is not promoted merely because one child passes. A refuted child should trigger localization of affected dependencies, not indiscriminate rejection of unrelated results.

## 8. Evidence and perspective governance

Evidence must carry source identity, revision, scope, acquisition method, applicable perspective, limitations and root provenance. Distinct holders of the same root evidence do not constitute independent replication. Distinct root identifiers alone do not establish statistical independence either.

Native CCC observations, folding policies, coordinate artifacts and validation results must be separately versioned. Claim evaluation must pin the relevant versions. An encoding update may invalidate a computational bound without changing the native observation. A perspective change may alter the comparison itself and require a new claim revision or a separate scoped claim.

Two-Ways CCC is a candidate mechanism for organizing supporting and opposing evidence. Neither side may silently discard unknown observations or incompatible interpretations. A failed test must remain discoverable after revision.

## 9. Claim evolution and rollback

Treat claim revisions as governed CDE proposals:

1. Localize a new observation, counterexample or scope conflict.
2. Identify affected claim revisions and downstream dependencies.
3. Propose a clarification, restriction, branch, extension or retirement.
4. Reassess supporting and opposing evidence against the new scope.
5. Record qualification and independent review where available.
6. Commit a new immutable revision or defer the proposal.
7. Revalidate affected operational artifacts; preserve unrelated qualified work.

A rollback changes the active revision pointer, not the historical evidence. It must not erase a counterexample or automatically reactivate stale bounds. New independent observations acquired after a revision should remain available for replay and review.

## 10. Release conformance checklist

- [ ] All RC-01 through RC-20 identifiers appear exactly once in the authoritative registry tables.
- [ ] Claim statements and contribution titles agree with the release documentation.
- [ ] Referenced papers, specifications, examples and figures resolve in the released repository.
- [ ] Mathematical claims state assumptions and applicable scope.
- [ ] Synthetic fixtures are distinguished from empirical and replication evidence.
- [ ] Qualification decisions identify exact evidence and revision.
- [ ] Negative results and unresolved residuals remain visible.
- [ ] Dependencies distinguish logical requirements from motivation.
- [ ] Perspective and native observation versions are preserved where applicable.
- [ ] Revision and rollback history are auditable.

These are release checks, not assertions that the complete repository has already passed them.

## 11. Research relay priorities

The first validation priority is the native observation and distortion contract (RC-01–03), followed by evidence-linked localization (RC-04–05). The second is residual and perspective governance (RC-06–11). The third is selective cooperation, assimilation and incremental evolution (RC-12–18). RC-19 and RC-20 require separate comparative and prospective research designs; they should not block the initial computational MVP.

A useful Relay Piece should identify the affected RC revision, the new evidence or counterexample, the proposed change, the validation procedure and the remaining residual. A negative result is a legitimate contribution even when it reduces the scope of the original hypothesis.

## 12. Companion documents

- [Claims and Evidence](CLAIMS-AND-EVIDENCE.md)
- [Testable Hypotheses](TESTABLE-HYPOTHESES.md)
- [Baselines and Related Work](BASELINES-AND-RELATED-WORK.md)
- [Open Residuals and Relay](OPEN-RESIDUALS-AND-RELAY.md)
- [MVP Validation Roadmap](MVP-VALIDATION-ROADMAP.md)
- [Falsification and Negative Results](FALSIFICATION-AND-NEGATIVE-RESULTS.md)

Companion links follow the planned release layout; their existence and contents require repository-wide release verification.

**Research principle:** Give every claim an identity, every qualification a scope, every counterexample a durable record, and every revision an accountable path of evolution.
