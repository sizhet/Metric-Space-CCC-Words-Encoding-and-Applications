# MSCWEA-014 — Multi-Population Intelligence Scaling and Evolution

**Series:** Metric Space CCC Words Encoding and Applications (MSCWEA)  
**Subtitle:** Evidence-Linked Euclidean Encoding, Bidirectional Distillation, and Growing Structural Intelligence  
**Authors:** Sizhe Tan & GPT-Obot  
**Release:** v0.1.0  
**Status:** Specification-first research; proposed architecture and hypotheses, open validation  
**License:** Apache-2.0

## Abstract

This concluding paper proposes a multi-population pathway to intelligence scaling. Rather than requiring all knowledge, relationships, perspectives and methods to converge into a single expanding encoding system, it investigates an ecology of professional Encoding Brain Units (BUs) that grow locally, communicate selectively, and exchange qualified intelligence through bidirectional Base–Guest Distillation. Native CCC observations, evidence-linked Euclidean representations, perspective governance, residual localization, reversible structural evolution and incremental preservation form the computational foundation. Scaling is evaluated through independently verified task capability, professional intelligence preservation, cross-population discovery and total lifecycle cost, rather than parameter count or vocabulary size alone. Long-tail residuals may motivate new professional branches, while evidence of integration benefits may motivate selective reconstruction or merge. A cross-substrate evolutionary convergence hypothesis is introduced as an open research direction, not as an established account of biological intelligence. The paper concludes with a falsifiable comparative research program connecting the mathematical, structural and ecological contributions of MSCWEA.

**Keywords:** multi-population intelligence, structural intelligence, CCC, UTN, bidirectional distillation, professional Brain Units, evolutionary economy, incremental encoding, method learning, collective learning, residual-driven evolution.

## 1. From encoding scale to intelligence scale

The preceding papers establish a progression from explicit CCC distance observations to Euclidean computational assistance, evidence-linked graph operations, structural evolution, recursive closures, perspective governance and professional BU integration. The present paper asks what happens when these mechanisms operate repeatedly across a growing population of independently evolving intelligence systems.

A larger vocabulary, denser relationship graph or higher-dimensional embedding can expand representational capacity. None alone establishes that a system has become more intelligent. Additional knowledge may improve one task while degrading another. Integration may reveal useful relationships while destroying distinctions that a specialist previously represented well. The cost of maintaining a larger system may exceed the value of its new capabilities.

MSCWEA therefore proposes a complementary scaling axis: **the accumulation of qualified capabilities across a population of interoperable but not necessarily homogeneous intelligence units**.

This is not a rejection of large models or unified computation. A large integrated system may outperform an ecology when tasks share a stable representation, cross-domain interaction is dense, and coordination overhead is substantial. The research question is which organization is appropriate under which constraints, and whether the organization itself can be learned.

The term population denotes a collection of computational BUs and their qualified versions, not a biological species or a claim that software reproduces biologically. A BU may use an LLM, a numerical algorithm, a native CCC engine or a hybrid implementation. Its professional scope, authority and interfaces must remain explicit.

## 2. The multi-population scaling hypothesis

**H-MPS:** Under workloads with heterogeneous perspectives, sparse cross-domain dependencies, recurring local updates and valuable specialized capabilities, a governed ecology of professional BUs using selective bidirectional distillation may achieve greater validated capability per unit lifecycle cost than a comparably resourced monolithic system.

The conditions are integral to the hypothesis. They are not assumptions that every real workload satisfies. Dense coupling, poor routing, unreliable evidence or excessive duplicated infrastructure can reverse the expected advantage.

The proposed mechanism has five mutually dependent components:

1. Local professional growth with explicit scope and evidence.
2. Global discovery and selective cross-BU calling.
3. Bidirectional extraction and assimilation of qualified intelligence.
4. Preservation of mature capabilities through independent regression gates.
5. Residual-driven branching, reconstruction, retirement and reversible integration.

![Incremental growth and long-tail branching](../figures/Fig-011-Incremental-Growth-and-Long-Tail-Branching.png)

*Figure 11. Conceptual relationship between incremental growth, preservation and professional branching. The diagram describes a proposed architecture, not measured evolutionary performance.*

The hypothesis is stronger than a proposal to distribute storage or computation. It concerns the organization of intelligence itself: what should remain local, what should travel, what should be integrated, and what should be preserved as a distinct alternative.

## 3. State model of an intelligence ecology

At evolution step $t$, represent an ecology by

$$
\mathcal E_t=(\mathcal B_t,\mathcal G_t,\mathcal P_t,\mathcal H_t,\mathcal R_t).
$$

Here $\mathcal B_t$ is the set of versioned BUs; $\mathcal G_t$ is the directed calling and bridge graph; $\mathcal P_t$ is the perspective registry and governance configuration; $\mathcal H_t$ is the evidence and evolution history; and $\mathcal R_t$ is the unresolved residual registry.

A BU retains its native objects and CCC definitions, evidence references, computational encodings, methods, scope-specific qualification records and local residuals. A bridge is a qualified interface or relationship, not an assertion that two BUs have equivalent representations.

An ecology transition is a candidate constrained Delta:

$$
\mathcal E_{t+1}=\mathrm{Commit}(\mathcal E_t,\Delta_t),
$$

where Commit is permitted only after the relevant authority, compatibility, evidence, preservation and cost gates pass. Rejected or deferred proposals remain traceable. A Delta may change a local BU, add a bridge, branch a perspective, modify a calling policy or propose a joint representation. It need not change every component.

This formulation extends CDE to an ecology-level governance boundary. It does not prescribe a replacement for existing CDE or Subject-SOS specifications. Implementation must conform to those contracts before operational use.

## 4. Measuring scaling without confusing size and capability

Let $\mathcal T$ be a fixed evaluation task registry with nonnegative weights $w_\tau$ summing to one. Let $u_\tau(\mathcal E)$ be an independently evaluated task utility on a declared common scale, for example a bounded score in $[0,1]$. Define

$$
Q(\mathcal E)=\sum_{\tau\in\mathcal T}w_\tau u_\tau(\mathcal E).
$$

A task score can incorporate correctness, recall, evidence traceability or other declared requirements. Hard safety and validity requirements should remain separate gates rather than being compensated by high average utility elsewhere.

For a fixed horizon $H$, define total lifecycle cost

$$
C_H=C_{build}+C_{native}+C_{encode}+C_{route}+C_{bridge}+C_{validate}+C_{maintain}+C_{recover}+C_{infra}.
$$

All terms are measured over the same horizon and converted into a declared common resource unit without double counting. Latency, memory and energy should also be reported separately when conversion obscures tradeoffs.

Relative to a common baseline $\mathcal E_0$, an illustrative evolutionary economy measure is

$$
\eta_H=\frac{Q(\mathcal E_H)-Q(\mathcal E_0)}{C_H},\qquad C_H>0.
$$

A ratio alone is insufficient: a tiny inexpensive improvement can have a high ratio but negligible practical value. Report absolute capability, cost, critical-task regression, uncertainty and the Pareto frontier. Comparisons require matched evaluation tasks, resource budgets, update streams and qualification policies. New tasks can be introduced through a separately versioned evaluation registry; changing weights must not masquerade as intelligence growth.

No universal scaling exponent is proposed. An empirical scaling law would require measurements over multiple population sizes, workloads and resource budgets, with uncertainty estimates and out-of-sample validation.

## 5. Professional preservation and ecological diversity

A population is useful only if integration does not silently destroy qualified local capabilities. For each protected BU-task pair $(b,\tau)$, impose a preservation gate

$$
u_\tau(b^{new})\ge u_\tau(b^{old})-\delta_{b,\tau},
$$

with a predeclared tolerance $\delta_{b,\tau}$. Critical requirements may demand zero tolerated regression or a separate exact conformance test. A retained old version can provide a fallback, but the availability and routing of that fallback must itself be verified.

Professional preservation concerns native relationships, task competence, perspective distinctions, evidence access and callable methods. It is not necessarily coordinate preservation. Equivalent coordinate rotations or a better representation may be harmless; stable coordinates may conceal deteriorating task performance.

Diversity should likewise be measured functionally. Distinct embeddings or different names do not establish complementary intelligence. A useful diagnostic for two BUs is the set of tasks on which one passes and the other fails, supplemented by evidence that their methods or perspectives differ meaningfully. Such diagnostics must not reward random disagreement or deliberate degradation.

The ecology should preserve alternatives when they provide verified complementary capability, unresolved but credible evidence, or valuable experimental hypotheses. Unqualified alternatives remain candidates rather than operational authorities.

## 6. Bidirectional distillation as a growth mechanism

Base–Guest Intelligence Distillation, introduced in [MSCWEA-012](MSCWEA-012-Base-Guest-and-Bidirectional-Intelligence-Distillation.md), supplies a mechanism for transferring selected intelligence without requiring a complete merge.

A base identifies a learning demand. A guest provides a candidate observation, evidence item, method, perspective, residual explanation or structural Delta. The base resolves UTN identities, checks compatibility, investigates supporting and opposing evidence, tests assimilation and commits only qualified changes. A guest can remain useful even when its representation cannot be directly assimilated.

In a later transaction the roles may reverse. Bidirectionality does not imply that the same knowledge should flow in both directions or that both units must adopt the same CCC definitions. Each direction has its own purpose, authority, evidence and acceptance decision.

An exchange can be modeled as a directed event

$$
e=(b_g,v_g,b_b,v_b,d,a,\pi),
$$

where $b_g,v_g$ identify the guest and version, $b_b,v_b$ the base and version, $d$ the learning demand, $a$ the candidate artifact and $\pi$ its provenance. The acceptance record is appended separately. Repeated propagation of one source must not count as independent corroboration. Provenance dependencies must be checked before aggregating confidence.

Distillation in this framework is broader than conventional neural teacher–student distillation. It includes explicit structural and method transfer; neural distillation is one possible implementation. Assimilation is the separate process of turning a transferred artifact into a qualified local capability. Both extraction and assimilation strategies are potential method-learning objects.

## 7. Incremental evolution and long-tail branching

The default engineering policy is **Incremental by Default, Reconstruction by Evidence**, as developed in [MSCWEA-013](MSCWEA-013-Incremental-Encoding-Long-Tail-and-Intelligence-Preservation.md).

For $N$ existing objects and $M$ new objects, a complete symmetric pair registry has $NM+M(M-1)/2$ new possible unordered pairs. Existing observations can be reused when their definitions, evidence validity and versions remain compatible. This does not imply that all new pairs must be evaluated or that an embedding can always be updated locally. A global objective can couple distant coordinates.

A population can investigate four increasingly disruptive responses: fixed-base insertion, local adjustment, professional or perspective branching, and controlled global reconstruction. The choice is a candidate method, not a mandatory sequence.

Long-tail knowledge is relative to a professional scope. An infrequent relation in one BU may be central to another. Repeated residuals associated with a coherent subset of tasks may motivate a new specialist. Branching is justified only if the proposed unit demonstrates a meaningful scope, usable evidence, independent qualification and an acceptable maintenance burden.

Conversely, if two branches develop redundant capabilities and compatible structures, selective integration may reduce cost. Retirement must preserve required evidence, history, callable dependencies and recovery paths. The ecology should not accumulate inactive BUs indefinitely merely to increase its apparent population size.

## 8. Residual-driven ecological organization

Encoding residuals, native contradictions, perspective disagreements, missed candidates, unsuccessful transfers and maintenance failures can all supply learning demands. Their origins must remain distinguishable. A high encoding residual may indicate a poor representation rather than a defective native CCC relation.

A proposed ecological control loop is:

```text
Observe task outcomes and residuals
  -> Localize the responsible layer and scope
  -> Identify missing capability or competing explanation
  -> Select a guest, method, perspective or structural operation
  -> Acquire candidate evidence or capability
  -> Evaluate supporting and opposing evidence
  -> Test candidate Delta and preservation constraints
  -> Commit, adapt, branch, defer or reject
  -> Record outcome, cost, provenance and remaining residuals
  -> Update the calling and evolution strategy
```

The final step connects the architecture to Method Learning. The system can learn not merely a new relationship but how to identify a productive guest, choose an encoding plane, select an assimilation method or recognize a situation requiring reconstruction.

This is a proposed extension of residual-driven learning, not evidence that the loop autonomously discovers useful methods. Its performance must be compared with fixed routing, random guest selection, static merge policies and human-designed strategies. Exploration budgets and stopping conditions are required to avoid endless residual-triggered work.

## 9. Local growth, global discovery and coordination cost

For $B$ BUs with disjoint local vocabularies of sizes $n_b$, the number of possible within-BU unordered pairs is

$$
P_{local}=\sum_b\frac{n_b(n_b-1)}2.
$$

The additional cross-BU pairs required by a complete global pair registry are

$$
P_{\mathrm{cross}} = \sum_{a < b} n_a n_b.
$$

$$
P_{cross}=\sum_{a<b}n_an_b.
$$

If only $s$ cross-BU observations are needed for a workload, a sparse bridge registry can avoid evaluating many of these pairs. This counting argument is not a runtime complexity guarantee. Overlapping vocabularies, reused observations, approximate algorithms, index construction and bridge discovery change actual cost. A monolithic system can also use sparse observations and hierarchical routing, and must be allowed to do so in a fair baseline.

For example, three disjoint BUs of 100 objects each have 14,850 possible local pairs and 30,000 possible cross pairs. A hypothetical bridge registry of 300 cross observations yields 15,150 recorded pairs if all local pairs are present. This is fewer than the 44,850 pairs of a complete global registry, but it says nothing by itself about recall, task quality or the cost of discovering those 300 bridges.

Global discovery may employ UTN anchors, meta-level BU encoding, capability registries and multi-plane calling. A meta-level representation of a BU is a localization aid, not a substitute for its internal knowledge. A failed global route should remain an explicit residual and may motivate new bridge acquisition or broader fallback search.

## 10. A worked evolutionary economy example

Consider an illustrative fixed evaluation registry with three equally weighted tasks: two specialist tasks and one cross-domain task. Assume the initial system scores $(0.80,0.80,0.40)$, giving $Q_0=0.6667$ approximately. Two hypothetical evolution strategies produce the following results:

| Strategy | Specialist A | Specialist B | Cross-domain | Total cost units | Mean utility |
|---|---:|---:|---:|---:|---:|
| Global reconstruction | 0.82 | 0.76 | 0.86 | 120 | 0.8133 |
| Selective bidirectional distillation | 0.83 | 0.81 | 0.76 | 60 | 0.8000 |

The illustrative gains per cost unit are approximately $0.00122$ and $0.00222$, respectively. Global reconstruction has higher aggregate utility, while selective distillation has greater gain per cost unit. If specialist B has a maximum tolerated regression of 0.02, reconstruction also fails that preservation gate; the selective strategy passes both specialist gates.

These numbers are deliberately constructed to expose the decision tradeoff. They are not measurements, predicted performance or evidence favoring one architecture. If the cross-domain task instead has a mandatory utility threshold of 0.80, selective distillation fails that requirement. If a revised reconstruction preserves specialist B and satisfies the budget, it may be preferred.

The example demonstrates why architecture selection should be a constrained, evidence-based decision rather than a universal preference for either local growth or integration.

## 11. Collective Learning and the evolution of evolution methods

A population can exchange more than task outputs. It can share failed experiments, qualified calling paths, validation procedures, negative transfer records and methods for deciding when to stop. These artifacts can reduce duplicated exploration if their applicability conditions and provenance travel with them.

A useful distinction is between first-order growth (new objects, CCC observations and capabilities) and second-order growth (improved methods for obtaining, validating and organizing those capabilities). The latter connects MSCWEA to Method Evolution and Transfer (MET), Dynamic and Growing Method Learning through Iterative Falsification and Localization (DGML-IFL), and Imitation-Based Method Transfer (IBMT).

A method learned in one BU is a candidate in another, not an automatically qualified rule. The receiving unit must test whether its constraints and perspective permit transfer. Negative results should be retained so that other units do not repeatedly attempt an already falsified transfer under equivalent conditions.

Collective Learning also creates risks: correlated errors, circular evidence, excessive reliance on popular guests, suppression of minority perspectives and the spread of defective methods. Independent challengers, source lineage, scoped qualification and diversity-preserving fallback routes are therefore structural requirements rather than optional documentation.

## 12. Cross-substrate convergence as an open hypothesis

The engineering pathway developed in this series suggests a question about biological and digital intelligence: might different substrates facing similar constraints develop partially analogous organizational solutions?

The proposed **Constraint-Driven Convergent Intelligence Evolution Hypothesis (CDCIE)** concerns shared pressures such as limited resources, stability versus plasticity, specialization versus integration, selective information transfer and adaptation under incomplete evidence.

Biological research on complementary learning systems, distributed neural representations and the stability–plasticity dilemma provides useful comparative questions. It does not establish that neurons implement CCC, UTN, Euclidean word encoding, Base–Guest Distillation or the BU contracts proposed here. Biological evolution involves selection, drift, developmental constraints and historical contingency; it is not a centrally governed CDE optimization process.

Three claims must remain separate: implementation equivalence is not established; functional analogy can motivate comparative experiments; evolutionary convergence is a research hypothesis requiring independent evidence. The same caution applies to individual learning, species evolution and cultural learning, which operate on different timescales and mechanisms.

See [EXT-007](../extensions/EXT-007-Biological-and-Digital-Constraint-Driven-Convergent-Evolution.md) for the proposed cross-substrate research agenda and [EXT-008](../extensions/EXT-008-The-Research-Calling-Path-as-an-MTE-Case-Study.md) for the research dialogue as a method-evolution case study. The latter is a record of conceptual development, not biological evidence or a controlled experiment.

## 13. Candidate ecology governance contract

The following illustrative interface is a design proposal. It does not claim runtime conformance or replace the formal specifications.

```yaml
ecology_transition:
  base_ecology_version: E-017
  trigger_residual_refs: [R-104]
  candidate_operation: bidirectional_distillation
  transactions:
    - base: BU-A@4
      guest: BU-B@7
      demand_ref: DEM-01
    - base: BU-B@7
      guest: BU-A@4
      demand_ref: DEM-02
  evidence_policy_ref: EP-01
  perspective_registry_ref: PV-03
  evaluation_registry_ref: TASKS-02
  preservation_gate_refs: [PG-A, PG-B]
  lifecycle_budget_ref: BUDGET-01
  dependency_snapshot_ref: SNAP-017
  independent_validation_ref: null
  status: candidate
  commit_authorized: false
  unresolved_residual_refs: [R-104]
```

The two transactions are independently qualified against their declared snapshots. If one commits before the other, the latter must be revalidated when its assumptions or dependencies change. Bidirectional exchange is not necessarily atomic; an atomic transaction may be appropriate when capabilities depend on simultaneous changes. Rollback must restore or revalidate dependent artifacts and retain provenance, including rejected or superseded decisions.

The contract must be tested for stale versions, incompatible perspectives, duplicate evidence, unauthorized commits, failed preservation gates, partial transaction failures and recovery. A proposed status cannot be promoted merely because an LLM describes the result as successful.

## 14. Bottom-up comparative validation and falsification

Begin with two or three small BUs using synthetic, inspectable native CCC observations and partially overlapping UTN vocabularies. Establish independent task and evidence baselines before adding encoding or transfer. Compare monolithic batch and incremental systems, isolated specialists, federated specialists with fixed bridges, and the proposed adaptive ecology. Give each architecture access to comparable evidence, compute and optimization effort.

| Experiment | Measurement | Evidence against the proposed advantage |
|---|---|---|
| E1: heterogeneous professional scopes | Local and global task utility | Monolithic baseline matches or exceeds utility and preservation at lower cost |
| E2: sparse cross-domain bridges | Cross-BU recall, discovery and maintenance cost | Sparse bridges repeatedly miss critical relations or cost more than broader integration |
| E3: bidirectional versus one-way transfer | Qualified gains in each direction | Reverse transfer adds no value or introduces negative transfer |
| E4: incremental update stream | Update latency, cumulative cost, critical regression | Batch challenger consistently dominates incremental growth |
| E5: long-tail branching | Tail-task utility and core preservation | Branching adds overhead without verified specialist gains |
| E6: residual-driven calling | Gain per probe and missed opportunities | Fixed or random routing performs equally well under matched budgets |
| E7: circular evidence challenge | Provenance integrity and confidence calibration | Repeated propagation inflates confidence or admits false claims |
| E8: population-size sweep | Capability-cost frontier and uncertainty | Coordination overhead erases scaling benefits as population grows |
| E9: recovery and retirement | Dependency correctness, rollback cost and service continuity | Local failures cascade or qualified capabilities cannot be recovered |

Use multiple seeds, held-out task families and predeclared stopping criteria. Report failed runs and uncertainty. Include workloads favorable to global integration, not only workloads chosen to favor specialization. Evaluate actual elapsed time and resource use rather than pair counts alone. A negative result should narrow the hypothesis, revise the architecture or reject the proposed advantage; it should not be hidden by redefining the task after the experiment.

No runtime benchmark, empirical scaling law or biological validation is reported in v0.1.0. The immediate deliverable is a testable research architecture. See [MVP validation roadmap](../research/MVP-VALIDATION-ROADMAP.md), [testable hypotheses](../research/TESTABLE-HYPOTHESES.md) and [falsification and negative results](../research/FALSIFICATION-AND-NEGATIVE-RESULTS.md).

## 15. Conclusion: a growing ecology of structural intelligence

MSCWEA begins with a practical computational question: can explicit CCC relationships be encoded into Euclidean spaces to assist visualization and localization without losing native structural evidence? It concludes with a broader organizational question: can independently growing intelligence units exchange selected capabilities and evolve collectively without sacrificing their qualified professional intelligence?

The proposed architecture connects native structural authority, computational encoding, perspective control, residual-driven evolution, reversible integration, Base–Guest Distillation and incremental preservation. Its central contribution is a research program for their cooperation, not a claim that Euclidean embedding, distributed systems or distillation are individually new mathematical inventions.

The progression from computational representation to ecological organization creates a further research opening: intelligence may scale not only through the growth of its components, but also through learning how to organize, connect, challenge and evolve those components. The economic and functional advantage of this pathway remains subject to comparative validation.

**Let intelligence grow locally. Let intelligence flow selectively. Let diversity survive integration. Let evidence govern reconstruction. Let evolution itself become a learning object.**

---

### Related MSCWEA documents

- [MSCWEA-001 — Introduction and Research Framework](MSCWEA-001-Introduction-and-Research-Framework.md)
- [MSCWEA-010 — Federated Professional Encoding BU Ecology](MSCWEA-010-Federated-Professional-Encoding-BU-Ecology.md)
- [MSCWEA-011 — Cross-BU Alignment, Bridging and Reversible Merge](MSCWEA-011-Cross-BU-Alignment-Bridging-and-Reversible-Merge.md)
- [MSCWEA-012 — Base–Guest and Bidirectional Intelligence Distillation](MSCWEA-012-Base-Guest-and-Bidirectional-Intelligence-Distillation.md)
- [MSCWEA-013 — Incremental Encoding, Long Tail and Intelligence Preservation](MSCWEA-013-Incremental-Encoding-Long-Tail-and-Intelligence-Preservation.md)
- [SPEC-007 — Encoding BU and Cross-BU Bridge Interfaces](../specs/SPEC-007-Encoding-BU-and-Cross-BU-Bridge-Interfaces.md)
- [SPEC-009 — Base–Guest Distillation Protocol](../specs/SPEC-009-Base-Guest-Distillation-Protocol.md)
- [SPEC-010 — Incremental Encoding and Preservation Gates](../specs/SPEC-010-Incremental-Encoding-and-Preservation-Gates.md)
- [EX-008 — All-in-One versus Professional BU Lab](../examples/EX-008-All-in-One-versus-Professional-BU-Lab.md)
- [EX-009 — Active and Bidirectional Distillation Lab](../examples/EX-009-Active-and-Bidirectional-Distillation-Lab.md)
- [EX-010 — Incremental Encoding and Long-Tail Branching Lab](../examples/EX-010-Incremental-Encoding-and-Long-Tail-Branching-Lab.md)

### Preliminary related-work anchors

These established research directions motivate comparison, not priority or novelty claims. A comprehensive literature review remains open.

- Hinton, G., Vinyals, O., and Dean, J. (2015). *Distilling the Knowledge in a Neural Network*. arXiv:1503.02531.
- McClelland, J. L., McNaughton, B. L., and O'Reilly, R. C. (1995). Why there are complementary learning systems in the hippocampus and neocortex. *Psychological Review*, 102(3), 419–457.
- Kirkpatrick, J., et al. (2017). Overcoming catastrophic forgetting in neural networks. *Proceedings of the National Academy of Sciences*, 114(13), 3521–3526.
- Jacobs, R. A., Jordan, M. I., Nowlan, S. J., and Hinton, G. E. (1991). Adaptive mixtures of local experts. *Neural Computation*, 3(1), 79–87.

---

*MSCWEA v0.1.0 — Specification-first research, open validation and Collective Learning. Encode for computation. Preserve for understanding. Distill for growth. Evolve without losing diversity.*
