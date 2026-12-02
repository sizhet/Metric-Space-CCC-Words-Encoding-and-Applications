# MSCWEA-012 — Base–Guest and Bidirectional Intelligence Distillation

**Series:** Metric Space CCC Words Encoding and Applications (MSCWEA)  
**Authors:** Sizhe Tan & GPT-Obot  
**Release:** v0.1.0  
**Status:** Specification-first research; proposed architecture and algorithms, open validation  
**License:** Apache-2.0

## Abstract

Federated professional Encoding Brain Units (BUs) need not reconstruct a common intelligence space whenever they encounter complementary knowledge. This paper proposes Base–Guest Intelligence Distillation (BGID), an asymmetric integration mechanism in which a receiving Base selectively acquires structural observations, evidence, perspectives, methods, and counterexamples from a Guest while preserving its qualified operational capabilities. Unlike conventional teacher–student model distillation, the principal transfer objects are explicit, evidence-linked structural records and executable or testable method proposals, rather than necessarily model parameters or predictive distributions. The Guest may be another Encoding BU, a language model, a traditional computational method, or a human expert. Residual-Driven Active Distillation (RDAD) makes the acquisition process demand-driven: localized deficiencies in the Base generate calls for complementary intelligence. Bidirectional distillation extends the architecture to populations of independently evolving BUs without requiring their homogenization. Compatibility gates, Two-Ways CCC, independent validation, constrained delta evolution (CDE), provenance, and reversible commits govern assimilation. The paper develops mathematical contracts, an illustrative numerical example, an operational protocol, and a falsifiable validation program. Its principal hypothesis is that selective, incremental distillation can improve lifecycle intelligence economics while preserving professional competence; this advantage remains to be demonstrated experimentally.

**Keywords:** Base–Guest intelligence distillation; bidirectional distillation; CCC; UTN; Encoding BU; active calling; assimilation intelligence; CDE; professional intelligence preservation; method learning.

## 1. From symmetric integration to asymmetric growth

[MSCWEA-010](MSCWEA-010-Federated-Professional-Encoding-BU-Ecology.md) introduces a federated ecology of professional Encoding BUs. [MSCWEA-011](MSCWEA-011-Cross-BU-Alignment-Bridging-and-Reversible-Merge.md) distinguishes structural alignment, computational alignment, bridging, and reversible merge. These mechanisms establish the possibility of cooperation without compulsory unification.

A further question is whether two units must negotiate a new shared space whenever one discovers useful intelligence in the other. Consider an established engineering BU with a reliable CCC vocabulary, a qualified native scoring procedure, and a low-latency vector index. A newly available research BU contains useful observations about a particular family of failures. Rebuilding both spaces may be unnecessary. The engineering BU could instead acquire a limited set of observations, investigate their relevance, and incorporate only those that improve its own task performance.

This motivates an asymmetric relationship:

- **Base:** the receiving unit whose operational contract and qualified capabilities are to be preserved.
- **Guest:** the supplying unit whose intelligence is examined for potential transfer.
- **Distillation:** selective extraction and transformation of candidate intelligence into a transferable form.
- **Assimilation:** qualification and incorporation of transferred intelligence into the receiving unit's own operational structure.

Base and Guest are transaction roles, not permanent ranks. A Guest may be more mature than the Base in a particular domain. Base authority is commit authority over its own state, not authority to determine universal truth.

![Base–Guest and bidirectional intelligence distillation](../figures/Fig-010-Base-Guest-and-Bidirectional-Distillation.png)

*Figure 10. Proposed asymmetric transfer and reciprocal growth architecture. The diagram is conceptual, not evidence of measured performance.*

## 2. Structural transfer objects

Let a BU state at version $v$ be represented abstractly by

$$B^v=(U,C,P,O,E,X,I,M,Q),$$

where $U$ is its UTN registry, $C$ its CCC specifications, $P$ its perspective registry, $O$ its native observations, $E$ its evidence and provenance, $X$ its encoding artifacts, $I$ its retrieval indexes, $M$ its method registry, and $Q$ its qualification and operational contracts. This is a proposed interface abstraction, not a replacement for existing Subject-SOS role organization.

A Guest can transmit a structural observation without transmitting its complete coordinate system:

$$o_G=(u_i,u_j,c,p,d,q,e,v_G),$$

where $c$ identifies the CCC specification, $p$ the perspective and context, $d$ the native distance or declared relation value, $q$ a quality descriptor, $e$ the evidence references, and $v_G$ the source version. Direction, units, time scope, uncertainty, pre-fold records, and alignment references must be included when applicable. A quality descriptor is not automatically a calibrated probability.

The receiving unit resolves the identities and evaluates compatibility before interpreting $d$. An identical UTN label does not establish identity equivalence; an identical numeric range does not establish CCC equivalence. Unknown or incompatible observations remain explicit leftovers rather than becoming zero distances or silently averaged scores.

The architecture deliberately separates transfer of structural content from transfer of coordinates. Coordinate alignment is optional when the Guest supplies native observations that the Base can evaluate directly. When only vectors are available, their interpretation is restricted to the qualified encoding contract; they cannot be promoted to native evidence merely by alignment.

## 3. Eight classes of distillable intelligence

| Transfer class | Candidate content | Required qualification |
|---|---|---|
| UTN | New concepts, aliases, identity distinctions | Identity and scope resolution |
| CCC | New relations, distance observations, scoring components | Definition, scale, direction and context compatibility |
| Evidence | Supporting records, opposing evidence, counterexamples | Provenance, independence and applicability |
| Neighborhood | Candidate associations and retrieval neighborhoods | Native CCC verification |
| Closure | Membership, boundary rules, cross-closure relations | Membership and granularity contracts |
| Perspective | Alternative views, weights, alignment policies | Scope-specific perspective qualification |
| Residual | Failure patterns, contradictions, unexplained differences | Reproduction and source localization |
| Method | Calling paths, algorithms, tests and diagnostic procedures | Preconditions, execution and outcome validation |

These classes may occur together. A method proposal can require a new CCC definition, which can require new UTN concepts and evidence acquisition. Dependencies should be explicit in the candidate delta graph.

Distillation does not require the Guest to be correct. A reproducible counterexample to a Base method may be more valuable than a large collection of agreeing observations. Conversely, a high-confidence Guest assertion without inspectable evidence may be useful only as a calling signal.

## 4. Compatibility before assimilation

A transfer transaction proceeds through identity resolution, CCC and perspective alignment, evidence qualification, candidate delta construction, and independent validation. Compatibility is not a single similarity score.

For an incoming observation, the Base distinguishes:

1. Directly compatible: the declared relation can be evaluated under the same native contract.
2. Transformably compatible: an explicit, qualified transformation relates the contracts.
3. Complementary but distinct: retain as a separate relation or perspective and establish a bridge.
4. Unresolved: acquire evidence or defer.
5. Incompatible for the requested operation: reject that operation without erasing the Guest record.

If a transformation $T_{G\rightarrow B}$ is used, its scope, version, error bounds where available, and information loss must be recorded. A transform fitted on shared anchors must be evaluated on held-out anchors and relevant tasks. Agreement on anchors alone cannot qualify arbitrary transfer.

Two-Ways CCC asks both why the candidate should be accepted and why it should not. Opposition may concern identity, context, conflicting evidence, negative transfer, or loss of existing capabilities. The reverse inquiry must not be reduced to a mechanical complement of the supporting score. Its evidence and methods may be different.

## 5. Three levels of assimilation

### 5.1 Fixed-Base insertion

Preserve the existing coordinates and qualified native structure while inserting a new object or attaching a new observation. For a new object $u$, with qualified distances $d_{ui}$ to existing anchors $i\in A$, a candidate coordinate is obtained from

$$\min_x \sum_{i\in A} w_i(\|x-x_i\|-d_{ui})^2.$$

The optimization is generally nonconvex. Anchor coverage, uncertainty, alternative solutions and residuals must be inspected. A coordinate fit is not sufficient to qualify a new native relationship. If the anchor geometry is insufficient to identify a stable location, the Base may retain the object without an operational vector.

### 5.2 Local structural adjustment

Permit a bounded set of native and computational changes. The affected neighborhood is identified through dependencies, residual fields and task coverage. Coordinates outside the chosen region may remain fixed, but downstream retrieval effects must still be tested: moving one point can alter the neighbors of distant queries.

### 5.3 Controlled global re-encoding

Reconstruct a larger portion of the encoding only when local assimilation cannot satisfy qualified requirements, or when evidence supports a sufficiently valuable global improvement. Retain the old artifact and index until the new version passes preservation and rollback gates.

These are alternative strategies, not a compulsory sequence. A Base may choose to retain a Guest as a callable external specialist rather than assimilate its content at all.

## 6. Professional intelligence preservation

Let $B_0$ be the qualified Base and $B_\Delta$ a candidate state. A possible optimization objective is

$$J(\Delta)=\alpha L_{old}(B_\Delta)+\beta L_{new}(B_\Delta)+\gamma C(\Delta)+\eta P(B_0,B_\Delta),$$

where losses are measured on declared tasks, $C$ is lifecycle cost and $P$ is a preservation penalty. The terms must be normalized or otherwise given meaningful units. Weights are perspective-governed policy choices, not universal constants.

An aggregate objective must not conceal failure of critical capabilities. Separate gates may require

$$L_t(B_\Delta)-L_t(B_0)\leq \tau_t,\quad t\in T_{critical},$$

$$R_t(B_\Delta)\geq r_t,\quad t\in T_{retrieval},$$

where $R_t$ denotes measured candidate recall and thresholds are declared before validation. Critical native constraints and provenance requirements are additional hard gates. The test suite must include tasks not used to optimize the delta.

Coordinate preservation can be useful for index maintenance and visual continuity, but coordinate movement alone is not intelligence loss. For independently fitted spaces, rigid alignment may be required before measuring drift. Neighborhood stability, native scoring behavior and task outcomes are usually more directly relevant.

## 7. A numerical illustration: insertion versus reconstruction

Consider a one-dimensional Base with three fixed anchors $A=0$, $B=2$, $C=4$. Their native pair distances are 2, 2 and 4. A Guest proposes a new object $D$ with qualified distances 1, 1 and 3 to $A,B,C$, respectively. Inserting $D=1$ satisfies all three observations exactly and preserves every existing coordinate and distance.

Now suppose an alternative Guest proposes distances 1, 1 and 1. The first two observations uniquely require $D=1$ on the line, but then the distance to $C$ is 3. The residual for the last pair, defined as native minus encoded distance, is $-2$.

The second proposal also violates a triangle inequality involving $A,C,D$: $4>1+1$. No exact Euclidean embedding in any dimension can preserve all those distances simultaneously. Increasing the dimension is therefore not a sufficient repair.

Possible responses include investigating the Guest's evidence, checking whether the third relation belongs to another CCC or perspective, preserving a nonmetric native relation, or testing a separately justified native delta. Moving $C$ simply to improve the fit would destroy a previously qualified relationship unless independently justified.

This constructed example illustrates why transfer, encoding fit and structural validity must be evaluated separately. It is not an empirical comparison of distillation strategies.

## 8. Residual-Driven Active Distillation

Passive acquisition begins when intelligence arrives. Residual-Driven Active Distillation (RDAD) begins when the Base discovers a localized need. The need may arise from encoding distortion, failed retrieval, native contradiction, missing evidence, a perspective-selection failure, or an unsuccessful method.

The proposed loop is:

```text
Detect residual or capability gap
  -> localize affected objects, tasks and dependencies
  -> construct a qualified learning demand
  -> select one or more Guest BUs or external methods
  -> call for targeted observations and counterevidence
  -> align and construct candidate Deltas
  -> independently validate and test preservation
  -> accept, adapt, branch, defer or reject
  -> measure residual and task changes
  -> learn the calling and assimilation method
```

A learning demand should specify the target task, affected UTNs, relevant CCC and perspective versions, known evidence, unresolved questions, acceptable response types and resource budget. It should distinguish information needed to resolve a failure from information merely desirable for expansion.

The Mountain Echo Search organizational principle suggests that choosing which Guest to call is itself a localization problem. A specialist registry, historical success records and sparse cross-BU bridges may help select candidates. The selection method remains falsifiable: it can miss an unexpected Guest with a superior answer.

## 9. Guest roles and disposition of responses

A Guest may act as a complementary specialist, an adversarial investigator, an alternative-perspective provider, or an exploratory method proposer. Multiple roles may coexist in a transaction. The Base should not select only sources likely to confirm its current structure.

A response can be accepted directly after qualification, adapted under an explicit transformation, retained as an external callable capability, used to create a separate branch, or rejected/deferred. These dispositions should be distinguishable in the audit trail. Rejection of a proposed delta does not imply rejection of all Guest intelligence.

For an LLM Guest, generated explanations and methods are proposals. Their apparent fluency is not evidence of correctness. Native data, executable tests, independent sources or formal reasoning must establish the relevant claims. For a traditional solver Guest, its guarantees apply only under its stated mathematical assumptions. For a human expert Guest, expertise and evidence provenance remain relevant but do not eliminate the need to examine scope and conflicting observations.

## 10. Bidirectional intelligence distillation

Given two BUs $A$ and $B$, a directed transaction can be written as

$$A^{v+1}=\operatorname{Commit}_A(A^v,\Delta_{B\rightarrow A}),$$

provided all gates pass. A separate transaction can update $B$:

$$B^{w+1}=\operatorname{Commit}_B(B^w,\Delta_{A\rightarrow B}).$$

Neither commit requires the other to succeed. The two units can retain different CCC definitions, perspectives, methods and dimensions. A transfer in one direction may expose a new question that becomes a learning demand in the other direction.

Bidirectionality therefore means reciprocal opportunity, not symmetric content, equal transaction frequency, or compulsory mutual acceptance. Over time, repeated exchanges may produce common qualified structures, complementary specialization or new branches. Full merge remains an optional outcome.

A critical failure mode is circular evidence. If $A$ learns a claim from $B$ and subsequently returns it to $B$, the returned claim is not independent corroboration. Provenance should track originating observations, transformations and dependency paths. Deduplication by origin and independent verification prevent reciprocal copying from masquerading as growing confidence.

## 11. Assimilation intelligence and method learning

Distillation extracts candidate intelligence; assimilation determines how to make it operationally useful. The latter is itself a method-learning problem. The Base can learn which Guest to call, which granularity to request, how to align a response, when to preserve an alternative perspective, and when a global reconstruction is warranted.

A method record should capture the problem context, calling path, candidate strategies, selected strategy, validation outcomes, costs, negative results and remaining residuals. Successful paths may become reusable method proposals; failed paths should remain accessible for falsification and localization.

A method that succeeds in one domain is not automatically qualified in another. Transfer requires checking preconditions and scope, and may need controlled imitation experiments. The objective is not merely to store an answer but to improve the receiving unit's ability to acquire, evaluate and use future answers.

## 12. Candidate transaction contract and CDE governance

The following illustrative YAML is a proposed interface, not an implemented schema. The detailed protocol belongs in [SPEC-009](../specs/SPEC-009-Base-Guest-Distillation-Protocol.md).

```yaml
transaction_id: bgid-example-001
base: {id: BU-A, version: v12}
guest: {id: BU-B, version: v7}
trigger: localized_retrieval_failure
learning_demand_ref: demand-023
transfer_class: [ccc, evidence, method]
source_observation_refs: [obs-B-81]
origin_provenance_refs: [origin-19]
compatibility:
  utn: pending
  ccc: pending
  perspective: pending
  evidence: pending
candidate_delta_ref: delta-044
assimilation_strategy: fixed_base_insertion
validation:
  supporting_evidence_refs: []
  opposing_evidence_refs: []
  independent_test_refs: []
  preservation_gate: pending
  rollback_test: pending
status: candidate
```

A CDE transaction stages changes without altering the qualified operational state. It records preconditions, dependency versions, affected objects, index artifacts and validation outcomes. Commit should be atomic with respect to the published operational version; a failed index build must not leave a native structure paired with an incompatible index. Concurrent changes require rechecking the base version and relevant dependencies.

Rollback restores or reactivates the qualified prior state and invalidates or revalidates dependent artifacts. It cannot undo external disclosures or irreversible actions, which require separate governance. Guest provenance and rejected candidate records remain available subject to applicable access and retention policies.

## 13. Lifecycle economics and population growth

Let $C_D$ denote the full cost of a distillation transaction, including calling, alignment, validation, maintenance and expected recovery cost. Let $C_M$ denote the corresponding cost of a broader merge or reconstruction. Let $G_D$ and $G_M$ be independently measured gains under comparable tasks and time horizons.

The research hypothesis is that for sufficiently localized complementary intelligence, selective distillation may achieve a better gain-to-cost ratio than reconstruction, provided preservation gates are met. No general inequality between $C_D$ and $C_M$ is asserted. Repeated small transfers can accumulate technical debt, inconsistent assumptions and path dependence. A global reconstruction can be more economical when coupling is dense or when the Base's existing architecture is inadequate.

Bidirectional distillation supports a population of locally evolving specialists. Long-tail observations need not enter every unit's primary encoding. They can remain in specialized BUs, available through bridges and targeted calls. The potential advantage is selective scaling rather than universal duplication. The costs of discovery, coordination and evidence validation must be included in any comparison with an All-in-One architecture.

## 14. Bottom-up validation and falsification

Begin with two synthetic BUs of approximately 100 objects each, partially overlapping UTN identities, explicit CCC observations and controlled perspective differences. Use deterministic native scoring and reproducible splits before introducing LLM Guests. Compare independent operation, symmetric joint encoding, fixed-Base insertion, local adjustment and active bidirectional distillation under matched resource budgets.

| Experiment | Intervention | Principal measurement or falsification condition |
|---|---|---|
| E1 Compatible insertion | Transfer exactly compatible observations | Native and retrieval gain; unexpected degradation falsifies preservation claim |
| E2 Incompatible relation | Inject a triangle-violating or differently scoped relation | Detection and appropriate disposition; silent acceptance fails |
| E3 Negative transfer | Supply plausible but false Guest evidence | False acceptance and critical-task degradation |
| E4 Active calling | Compare targeted acquisition with passive acquisition | Gain per total cost; no advantage weakens RDAD hypothesis |
| E5 Reciprocal provenance | Return previously transferred claims | No artificial confidence increase from duplicated origin |
| E6 Perspective branching | Transfer useful but incompatible views | Retained specialist performance and cross-view utility |
| E7 Reversible commit | Inject a failed index update or stale version | Consistent restoration and dependency revalidation |
| E8 Lifecycle comparison | Repeat transfers and compare with periodic reconstruction | Total cost, held-out performance, drift, accumulated debt |

Report candidate recall, native verification accuracy, critical-task preservation, worst observed distortion, provenance completeness, transfer latency, compute and storage costs, rollback success, and unresolved residuals. Report uncertainty across repeated seeds or task splits where appropriate. Use held-out evaluation and prevent leakage of validation labels into Guest responses.

A negative result is useful: if targeted distillation consistently costs more than reconstruction, or if its preservation gates prevent meaningful growth, the strategy must be restricted, revised or abandoned for that scope. No experimental outcomes are claimed in this release.

## 15. Conclusion and research relay

Base–Guest Intelligence Distillation proposes an alternative to compulsory joint reconstruction. It treats intelligence transfer as a selective, evidence-linked, reversible process governed by the receiving unit's operational requirements and independent validation. Bidirectional distillation allows the same units to exchange roles and grow reciprocally without requiring uniform representations or identical perspectives.

The central research question is not whether more intelligence can be copied, but whether useful intelligence can be acquired and assimilated with less lifecycle cost and less loss of already qualified capabilities. This question connects directly to incremental encoding, long-tail specialization and population-level intelligence scaling.

**Distill selectively. Assimilate through evidence. Preserve qualified intelligence. Exchange roles without erasing diversity.**

### Internal research connections

- [MSCWEA-007 — Encoding Residual-Driven Structural Evolution](MSCWEA-007-Encoding-Residual-Driven-Structural-Evolution.md)
- [MSCWEA-009 — Perspective-Governed Encoding and Learning](MSCWEA-009-Perspective-Governed-Encoding-and-Learning.md)
- [MSCWEA-011 — Cross-BU Alignment, Bridging and Reversible Merge](MSCWEA-011-Cross-BU-Alignment-Bridging-and-Reversible-Merge.md)
- [MSCWEA-013 — Incremental Encoding, Long-Tail and Intelligence Preservation](MSCWEA-013-Incremental-Encoding-Long-Tail-and-Intelligence-Preservation.md)
- [EXT-005 — LLM as Guest Intelligence and Method Distillation](../extensions/EXT-005-LLM-as-Guest-Intelligence-and-Method-Distillation.md)
- [EXT-006 — Assimilation Intelligence and Collective Learning](../extensions/EXT-006-Assimilation-Intelligence-and-Collective-Learning.md)
- [EX-009 — Active and Bidirectional Distillation Lab](../examples/EX-009-Active-and-Bidirectional-Distillation-Lab.md)
- [Falsification and Negative Results](../research/FALSIFICATION-AND-NEGATIVE-RESULTS.md)

### Preliminary related-work anchors

Conventional knowledge distillation (Hinton, Vinyals and Dean, *Distilling the Knowledge in a Neural Network*, 2015), transfer learning (Pan and Yang, *A Survey on Transfer Learning*, 2010), and continual learning provide relevant comparison points. BGID is proposed as an explicit structural-transfer and governance architecture, not as a claim that selective transfer or reciprocal learning is new in itself. A systematic literature review and empirical differentiation remain open.

---

*MSCWEA v0.1.0 — Specification-First Research · Proposed Algorithms · Open Validation.*
