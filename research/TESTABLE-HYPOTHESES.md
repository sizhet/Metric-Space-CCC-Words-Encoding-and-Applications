# MSCWEA — Testable Hypotheses

**Series:** Metric Space CCC Words Encoding and Applications (MSCWEA)  
**Subtitle:** Evidence-Linked Euclidean Encoding, Bidirectional Distillation, and Growing Structural Intelligence  
**Authors:** Sizhe Tan & GPT-Obot  
**Release:** v0.1.0  
**Status:** Proposed research protocol; open validation  
**License:** Apache-2.0

## 1. Purpose and epistemic boundary

This document translates the twenty research contributions (RC-01–RC-20) into prospective tests. It complements [Claims and Evidence](CLAIMS-AND-EVIDENCE.md) and the [Structural Claims Registry](STRUCTURAL-CLAIMS-REGISTRY.md). Claim identifiers remain stable; hypothesis identifiers identify experiments rather than replacing claims.

The central question is not whether Euclidean encoding, federation or distillation can be implemented. It is when these mechanisms deliver qualified intelligence gains relative to credible alternatives, at what cost, and with which residuals. Established mathematical identities, specification conformance, synthetic feasibility, empirical effectiveness and cross-substrate convergence must remain separate evidence classes. No experiment is reported as completed in this document.

![MSCWEA research grand map](../figures/Fig-001-MSCWEA-Research-Grand-Map.png)

## 2. Common experimental contract

Before inspecting held-out outcomes, freeze the task distribution, UTN identities, native CCC definition, Perspective View, folding policy, evidence snapshot, candidate universe, resource budget, baselines, primary metrics and decision thresholds. Use development data for parameter selection; reserve independent test tasks and, where applicable, unseen entities, relations or time periods. Prevent leakage through shared evidence roots, near-duplicate tasks, anchor selection and guest access to test answers.

Use paired tasks and common seeds across methods. Report per-perspective and per-population results as well as aggregate results. Include missing observations, failed calls, rejected deltas and timeout costs. Unknown native relations are not zero-distance observations or negative labels. When exhaustive native truth is unavailable, report audited coverage and uncertainty instead of claiming complete recall.

The thresholds below are proposed pilot settings, not empirical findings or universal requirements. Freeze domain-specific replacements before evaluation. A pilot may estimate variance and cost, but must not be reused as a confirmatory test without explicit disclosure.

## 3. Metrics and decision rules

For comparable native folded distances $D_{ij}$ and encoded distances $\hat D_{ij}$, define

$$r_{ij}=D_{ij}-\hat D_{ij},\qquad E_{\max}=\max_{(i,j)\in\Omega}|r_{ij}|.$$

Report RMSE, weighted stress, maximum absolute error, critical-pair error, neighborhood recall and the observation set $\Omega$. Keep pre-fold information and folding residuals separately. An observed maximum is not a certified bound for unseen pairs.

For task $t$, let $G_t$ be the native-qualified relevant set and $C_t$ the candidate set. Candidate recall is $|C_t\cap G_t|/|G_t|$ when $G_t$ is nonempty. Report empty-target tasks separately. Measure final answer quality independently of candidate recall. Record native evaluation calls, wall-clock time, peak memory, energy where measurable, and total lifecycle cost (build, update, routing, validation, communication, audit, rollback and maintenance).

For protected capabilities, require $L_j^{new}\le b_j$ and $L_j^{new}-L_j^{old}\le\tau_j$ for every applicable gate. Missing gate evidence blocks qualification; an aggregate gain cannot compensate for a failed hard gate. For stochastic comparisons report paired effect estimates and uncertainty intervals, with task or population as the sampling unit when observations are dependent. Use a preregistered multiplicity policy for confirmatory families; exploratory findings remain exploratory.

Classify outcomes as SUPPORTED_IN_SCOPE, REFUTED_IN_SCOPE, INCONCLUSIVE or NOT_ASSESSED. A superiority hypothesis needs evidence of the preregistered minimum useful effect; absence of significance is not evidence of equivalence. A deterministic safety counterexample refutes the corresponding universal claim under its stated assumptions.

## 4. Wave A — Computational encoding and localization

### H-01 — Useful CCC encoding (RC-01)

**Prediction:** An evidence-linked Euclidean surrogate preserves useful native neighborhoods on qualified CCC workloads. **Design:** Compare classical MDS, weighted stress, minimax and a simple native landmark baseline at matched dimension and observation budget. Include exact Euclidean, non-Euclidean metric, directional and sparse fixtures; directional relations require a qualified alternative representation. **Primary:** held-out neighborhood recall; pilot target at least 0.95 for declared eligible workloads. **Counterevidence:** persistent low recall or no improvement over landmarks at equal cost. **Residual:** dimension, missing evidence, representation mismatch or mixed perspectives. See EX-001 and SPEC-002.

### H-02 — Evidence-linked preservation (RC-02, RC-04)

**Prediction:** Explicit observation and graph links improve reproducible native drilldown relative to a coordinate-only artifact. **Design:** Blind auditors reconstruct pair identity, perspective, pre-fold inputs, alignments, Scoring Tree and evidence version from identical tasks. Inject missing and stale references. **Gate:** all mandatory fields resolve or explicitly report unknown; no coordinate-derived fabrication. **Falsifier:** an accepted artifact silently loses mandatory lineage or reconstructs a different observation. Compare with a conventional relational evidence registry, not only a deliberately weak vector-only baseline. See SPEC-001, SPEC-003 and EX-002.

### H-03 — Distortion governance (RC-03)

**Prediction:** Minimax or protected hybrid objectives reduce worst-case or critical-pair distortion relative to weighted stress under the same feasible set and computational budget. **Design:** Separate exact small-instance optimization from approximate large-instance solvers; report optimality gaps, mean error and held-out error. **Pilot:** 10% lower critical error without violating preregistered mean-error and recall gates. **Counterevidence:** no meaningful improvement, unacceptable average degradation or poor held-out behavior. A feasible minimax optimum minimizes the specified maximum by definition; solver performance and downstream utility are empirical questions. See EX-002.

### H-04 — Conditional safe localization (RC-05.a)

**Prediction:** If a certified bound satisfies $|D_i-\hat D_i|\le\epsilon_i$ for every relevant candidate, exclusion by $\max(0,\hat D_i-\epsilon_i)>T$ cannot remove a native threshold match $D_i\le T$. **Design:** algebraic proof and exhaustive boundary fixtures, including equality, stale versions and missing bounds. **Gate:** zero false exclusions under valid assumptions; missing certification forces fallback or explicit partial coverage. **Falsifier:** one valid counterexample. Approximate nearest-neighbor retrieval alone does not establish exhaustive coverage. See SPEC-004 and EX-004.

### H-05 — Localization economy (RC-05.b)

**Prediction:** Two-Phases Localization reduces lifecycle cost at matched native answer quality. **Design:** compare exhaustive native search, fixed top-K, native indexing and adaptive bounded retrieval; vary query volume, update rate, selectivity and dimension. **Pilot:** at least 20% fewer native calls and positive end-to-end cost savings at required recall; deterministic completeness only where certified. **Counterevidence:** indexing, certification or fallback costs erase gains. Report amortization horizon and worst-case workload separately.

## 5. Wave B — Residuals, closures and perspectives

### H-06 — Residual-guided discovery (RC-06)

**Prediction:** Large or structured encoding residuals enrich investigations for independently confirmed structural issues. **Design:** equal-budget random, uncertainty-based, residual-based and mixed exploration; blind adjudicators classify true issues and representation-only errors. **Pilot:** 10 percentage-point improvement in confirmed useful discoveries per investigation over the strongest baseline. **Counterevidence:** residuals mainly identify projection limitations or sampling artifacts. Preserve signed residuals and investigate both compression and stretching.

### H-07 — Merge and branch proposals (RC-07)

**Prediction:** Residual and relation-profile signals improve qualified merge/branch proposal yield. **Design:** inject duplicates, distinct concepts with similar profiles, mixed perspectives and inadequate dimensions; compare direct CCC, profile-only and combined signals. Require independent Two-Ways CCC evidence and CDE preservation gates. **Gate:** zero unauthorized commits in conformance fixtures; report false proposals and missed valid changes. **Counterevidence:** proposals are no better than direct CCC or encourage destructive structural changes. See EX-003 and SPEC-005.

### H-08 — Recursive closure localization (RC-08)

**Prediction:** Qualified closure summaries reduce native evaluations while preserving boundary and overlapping-member recall. **Design:** compare flat search, centroid-only routing, certified closure bounds and hierarchical retrieval on nested and overlapping closures. Deduplicate shared members; include equal-centroid/different-radius cases. **Pilot:** 20% fewer native evaluations at matched recall. **Counterevidence:** boundary omissions or summary maintenance dominates savings. See EX-005 and EXT-004.

### H-09 — Humanistic relational computation (RC-09)

**Prediction:** Explicit UTN/CCC relations and perspectives improve reproducibility of scoped humanistic comparisons without suppressing legitimate disagreement. **Design:** compare unstructured narratives, conventional coding rubrics and evidence-linked structural representations using independent annotators. Measure traceability, agreement conditional on perspective, disagreement preservation and annotation cost. **Counterevidence:** forced quantification obscures distinctions or reduces reproducibility. Do not treat consensus or zero embedding distortion as moral correctness. See EXT-001 and EXT-002.

### H-10 — Perspective governance (RC-10)

**Prediction:** Versioned perspective contracts prevent silent cross-perspective substitution and improve auditability. **Design:** inject changes in weights, CCC definitions, scope and evidence policies; compare unversioned and governed pipelines. **Gate:** every incompatible substitution is rejected, branched or explicitly qualified in conformance fixtures; rollback preserves independent later evidence. **Counterevidence:** silent contamination or loss of lineage. See SPEC-006.

### H-11 — Perspective localization and learning (RC-11)

**Prediction:** Task-conditioned Phase 0 selection or multi-view routing improves task utility over a fixed view at matched budget. **Design:** compare fixed, oracle (upper reference), learned selector and parallel views; include tasks requiring multiple incompatible perspectives. **Primary:** selection regret relative to the best admissible evaluated policy; pilot 10% reduction versus fixed view. **Counterevidence:** selection overhead, missed views or unstable generalization outweighs gains. See EX-006.

## 6. Wave C — Federated and growing intelligence

### H-12 — Professional BU ecology (RC-12)

**Prediction:** Specialist or hybrid BU organization can improve local preservation and cross-domain utility under heterogeneous workloads. **Design:** compare unconditioned global, conditioned global, independent specialists and federated hybrid systems at matched capacity and lifecycle budget; also report unmatched resource-quality frontiers. **Counterevidence:** conditioned global systems match or outperform federation after routing and maintenance costs. Do not confuse perspective separation with physical decentralization. See EX-008.

### H-13 — Cross-BU bridging and reversible merge (RC-13)

**Prediction:** Sparse qualified bridges improve cross-BU recall without requiring full coordinate or structural merge. **Design:** compare isolated BUs, common-anchor alignment, native bridges and joint encoding; hold out anchors and inject semantic incompatibility despite geometric agreement. **Gate:** no invalid merge or stale bridge used as certified evidence; rollback restores qualified manifest and preserves independent updates. **Counterevidence:** bridge acquisition and upkeep exceed benefits or full integration dominates. See EX-007 and SPEC-008.

### H-14 — Base–Guest distillation (RC-14)

**Prediction:** Asymmetric, independently qualified distillation improves base task capability with less protected-capability regression than unrestricted merge. **Design:** compare no transfer, symmetric merge, fixed-base insertion, local adjustment and external calling. Match incoming evidence and resource budgets. **Gate:** every protected capability passes; report accepted, adapted, rejected, branched and deferred payloads. **Counterevidence:** negative transfer, inferior new-task utility or better symmetric integration. See SPEC-009 and EX-009.

### H-15 — Active and bidirectional distillation (RC-15)

**Prediction:** Residual-driven active calling improves qualified gain per cost, while bidirectional exchange can yield gains in both populations. **Design:** factorial comparison of passive, random, active and active-plus-exploration acquisition; one-way versus two-way exchange. Track evidence roots and recipient-specific held-out tests. **Counterevidence:** active selection misses valuable unexpected intelligence, circular echoes inflate confidence, or one population loses protected capabilities. Report collective gains separately from individual assimilation. See EXT-005 and EXT-006.

### H-16 — Incremental encoding and preservation (RC-16)

**Prediction:** Fixed insertion or local re-encoding can reduce update cost at matched quality relative to periodic batch reconstruction. **Design:** replay identical update streams, with both strategies allowed to reuse valid native observations; include drift, deletions and incompatible new relations. **Pilot:** 20% lifecycle savings while all critical gates pass. **Counterevidence:** path dependence, stale coordinates or repeated repairs make reconstruction preferable. See SPEC-010 and EX-010.

### H-17 — Long-tail branching (RC-17)

**Prediction:** Selective branching or perspective conditioning protects core performance when heterogeneous tail tasks compete for limited representation capacity. **Design:** vary tail prevalence, capacity, task conflict and routing cost; compare shared, conditioned, specialist and hybrid alternatives. **Gate:** core recall regression at most 0.02 in the pilot, with tail utility reported separately. **Counterevidence:** shared learning improves core performance or branching loses useful transfer. Tail status is population-relative, not intrinsic inferiority.

### H-18 — Multi-population scaling (RC-18)

**Prediction:** Selective bidirectional distillation among evolving populations can improve the quality-cost-diversity frontier as workloads grow. **Design:** scale population count, task diversity, communication topology and update frequency; compare monolithic conditioned systems, independent populations and selective exchange. **Primary:** qualified task gain at matched lifecycle cost; report diversity as distinct qualified capabilities and perspectives, not coordinate dispersion alone. **Counterevidence:** coordination overhead, correlated failures or homogenization dominate. Avoid extrapolating a small-system result into a universal scaling law.

## 7. Cross-substrate and research-method hypotheses

### H-19 — Constraint-driven convergence (RC-19)

**Prediction:** Comparable functional constraints may favor some similar organizational properties across different substrates. **Design:** first manipulate resource, interference and task heterogeneity in digital models; then specify independent biological observations and competing evolutionary explanations with domain experts. Compare shared, conditioned and modular architectures. **Counterevidence:** the predicted association fails, reverses, or is better explained by substrate-specific history, development or other constraints. Digital experiments alone cannot qualify biological convergence. Functional analogy is not mechanistic equivalence. See EXT-007.

### H-20 — Research Calling Path transfer (RC-20)

**Prediction:** Abstracted research Method Operators improve independent research tasks relative to chronological summaries and generic scientific checklists. **Design:** randomized or counterbalanced tasks with equal time, token and tool budgets; blinded assessment of valid discoveries, counterexamples, reproducibility and cost. Include unrelated domains and a no-library control. **Counterevidence:** generic checklists perform equally well or better, or apparent gains depend on access to the original answers. Distinguish guest-assisted performance from independent method assimilation. See EXT-008.

## 8. Pilot execution order

| Stage | Hypotheses | Minimum deliverable |
|---|---|---|
| MVP-0 | H-01–H-04, H-10 | Small CPU fixtures, observation registry, distortion and safety checks |
| MVP-1 | H-05–H-08, H-11 | Held-out localization tasks, residual adjudication, closure and perspective tests |
| MVP-2 | H-12–H-15 | Two or three BUs, bridge manifests, independent distillation qualification |
| MVP-3 | H-16–H-18 | Replayable update streams, long-tail and lifecycle cost comparisons |
| Parallel exploratory | H-09, H-19, H-20 | Humanistic annotation protocol, biological research design, prospective method-transfer tasks |

Start with EX-001, EX-004, EX-009 and EX-010. These are proposed reference laboratories, not substitutes for independent empirical evaluation. Prioritize safety and preservation before optimizing speed. An early failed gate should trigger localization and repair rather than automatic progression to a larger experiment.

## 9. Experiment record and negative results

```yaml
experiment_id: MSCWEA-H05-PILOT-001
hypothesis: H-05
claim: RC-05.b
protocol_revision: 0.1.0
status: NOT_ASSESSED
native_snapshot: null
perspective_version: null
baseline_manifest: null
split_and_seed_manifest: null
primary_metric: lifecycle_cost_at_matched_quality
minimum_effect: null
preservation_gates: []
results: null
counterexamples: []
residuals: []
artifact_hashes: []
```

Populate all applicable fields before a confirmatory run. Store raw measurements, exclusions, failed runs, software versions, evidence lineage and the exact decision rule. Preserve negative results in [Falsification and Negative Results](FALSIFICATION-AND-NEGATIVE-RESULTS.md). A changed threshold or scope creates a new protocol revision; it must not silently rewrite an earlier outcome. Use CDE to localize affected claims and revalidate dependent artifacts. Report both the original and revised analysis when post-hoc changes are necessary.

## 10. Relay and release qualification

The release may contain proposed hypotheses without empirical confirmation, provided their status is explicit. Do not label a hypothesis validated merely because a reference implementation passes assertions. A qualified result must name its scope, baseline, evidence and remaining uncertainty. Invite independent replication, stronger competing methods, adversarial fixtures and alternative perspectives. Route unresolved questions to [Open Residuals and Relay](OPEN-RESIDUALS-AND-RELAY.md) and implementation priorities to [MVP Validation Roadmap](MVP-VALIDATION-ROADMAP.md).

**Test the mechanism. Challenge the advantage. Preserve the counterexample. Relay the residual.**
