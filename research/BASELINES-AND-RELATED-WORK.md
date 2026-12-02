# Baselines and Related Work

**Series:** Metric Space CCC Words Encoding and Applications (MSCWEA)  
**Authors:** Sizhe Tan & GPT-Obot  
**Release:** v0.1.0  
**Status:** Selected literature and prospective comparative evaluation; open validation  
**License:** Apache-2.0

## 1. Purpose and research positioning

MSCWEA investigates how explicit, evidence-bearing structural comparisons can benefit from efficient computational representations without surrendering their native semantics. Its proposed architecture connects UTN identities, CCC observations, Scoring Trees, Euclidean encoding, perspective governance, localization, and growing intelligence ecologies.

![MSCWEA research grand map](../figures/Fig-001-MSCWEA-Research-Grand-Map.png)

The research does not claim to invent multidimensional scaling, word embeddings, approximate nearest-neighbor search, knowledge distillation, continual learning, modular intelligence, or scientific method transfer. Its candidate contribution is the integration of these methodological resources with evidence-linked native structural computation, explicit residuals, reversible evolution and selective intelligence assimilation.

This document is a selected research map, not a systematic literature review or a priority claim. References marked V have bibliographic information checked against online records during preparation; references marked R are established reading leads supplied from general knowledge and require bibliographic and technical review before a formal literature survey. Neither designation constitutes experimental replication.

## 2. Mathematical foundations: metric and relational encoding

Classical multidimensional scaling (MDS), metric and nonmetric MDS, distance geometry, metric embedding and manifold learning constitute the principal mathematical neighborhood of MSCWEA. Kruskal's 1964 work [1–2] provides an established foundation for representing dissimilarities geometrically and optimizing goodness of fit. Torgerson [3] and Gower [4] provide further historical foundations.

MSCWEA begins with explicit CCC observations rather than assuming that every native comparison is a metric. Directional, signed, contextual, missing or nonmetric observations require a declared representation policy. Symmetrization and folding are potentially lossy transformations, not neutral preprocessing.

For observed symmetric distances $D_{ij}$, weighted stress is a natural baseline:

$$
L_2(X)=\sum_{(i,j)\in\Omega}q_{ij}(D_{ij}-\|x_i-x_j\|_2)^2.
$$

A competing minimax objective is

$$
L_\infty(X)=\max_{(i,j)\in\Omega}|D_{ij}-\|x_i-x_j\|_2|.
$$

Neither objective is new. MSCWEA proposes that their residuals remain addressable against the native observation, folding policy and evidence lineage. A low average error cannot substitute for a protected critical-pair gate. An observed maximum cannot automatically certify unobserved pairs.

**Baselines:** classical MDS, weighted metric MDS, nonmetric MDS where ordinal comparisons are appropriate, minimax optimization, and higher-dimensional or non-Euclidean alternatives. Evaluate held-out pair error, worst-case observed distortion, neighborhood recall, critical-pair violations, optimization cost and dimension. Compare objectives in compatible units; ordinal stress is not absolute-distance error.

## 3. Language embeddings, knowledge graphs and multiple planes

Distributional word representations, word2vec [5], contextual Transformer representations [6], and knowledge graph embeddings such as TransE [7] motivate the transfer of computational methods to UTN and CCC. They do not imply that language meanings form a known metric space or that an LLM's internal vectors are faithful encodings of explicitly supplied structural distances.

MSCWEA treats word labels as handles for versioned structural objects. The same UTN object may have different coordinates under functional, semantic, methodological or other perspectives. Identity alignment does not entail CCC compatibility or coordinate equivalence.

For directional or hierarchical relations, compare source-target factorization, relation-specific graph embeddings and hyperbolic representations [8] rather than forcing a single symmetric map. Visualization methods such as t-SNE and UMAP [9–10] are relevant exploratory baselines, but their displayed distances must not be presumed suitable for certified native search.

**Baselines:** lexical matching; pretrained semantic embeddings; relation-specific embeddings; graph-native retrieval; single unconditioned map; perspective-conditioned global map; separate local maps. Test identity ambiguity, directional relation recovery, neighbor recall, perspective sensitivity and evidence drilldown. Use identical native judgments for evaluation where possible. If a semantic baseline has no provenance interface, also test a strengthened variant with an attached evidence registry.

## 4. Evidence-linked graph operations and native localization

Knowledge representation, ontology alignment, entity resolution, provenance systems and graph databases are relevant to RC-02, RC-04, RC-08 and RC-10. W3C PROV [11] offers a useful vocabulary for provenance; it does not independently establish evidence reliability. Entity resolution and ontology matching provide strong alternatives to a purely geometric merge heuristic.

The candidate MSCWEA distinction is operational: a computational neighbor can trigger a native CCC investigation, which can drill down into comparison alignments, Scoring Trees, counterevidence and unresolved observations. Geometry proposes; native qualification governs commitment within the declared comparison contract.

**Baselines:** native graph exploration, indexed entity resolution, provenance-augmented graph retrieval, lexical and embedding-assisted blocking, rule-based merge and split proposals. Compare candidate recall, investigation precision, trace resolution, unauthorized changes, analyst effort and recovery of pre-fold evidence. Test overlapping closures, mixed granularity and contradictory evidence. A cluster or centroid alone does not establish closure membership.

## 5. Two-Phases Localization and computational economy

Metric indexing (including VP-trees [12]), approximate nearest-neighbor search (including HNSW [13]), coarse-to-fine retrieval and candidate reranking are important predecessors of the proposed Two-Phases Localization architecture. MSCWEA does not claim novelty for candidate generation followed by verification.

The specific research question is whether an inexpensive surrogate of an expensive, evidence-bearing CCC can preserve native task quality while reducing total lifecycle cost. For a compatible certified bound $|D-\hat D|\le\epsilon$, an object may be excluded from a threshold query with radius $T$ only if $\hat D-\epsilon>T$. The bound must cover the actual candidate, query, perspective and versions; nearest-neighbor heuristics alone do not certify exclusion.

| Baseline | Purpose |
|---|---|
| B-L0 Exhaustive native evaluation | Ground truth within the declared native contract |
| B-L1 Native index | Strong alternative where native metric properties permit |
| B-L2 Exact vector scan plus reranking | Isolate encoding benefit |
| B-L3 ANN plus reranking | Competitive practical retrieval |
| B-L4 Certified bound and adaptive expansion | Test completeness and verification economy |
| B-L5 Hybrid native and vector index | Test complementary methods |

Report candidate recall, final recall, coverage status, native calls, latency distribution, memory, index build and maintenance cost. Separate query-time savings from total cost. Include unseen queries, stale indexes, ties, missing observations, high distortion and selective fallback. Report incomplete search as incomplete, even when all returned candidates are verified.

## 6. Residual-driven discovery and perspective control

Residual analysis, active learning, uncertainty sampling, error-driven learning, multi-view learning and multi-criteria decision analysis are established methodological neighbors. Active learning [14] is especially relevant to choosing which expensive observations to acquire. MSCWEA proposes treating encoding residuals as potential sources of structural investigation, not merely errors to minimize.

A residual may originate from native evidence, incompatible perspectives, a folding decision, representation capacity, an optimization failure or a genuinely immature structure. Its sign is not sufficient evidence for merging or branching. Independently validated outcomes must distinguish useful discoveries from artifacts of the surrogate.

Compare random search, uncertainty sampling, disagreement-based acquisition, largest residual first, residual-field localization, and mixtures with exploration. Match acquisition and verification budgets. Measure validated discoveries per unit cost, missed discoveries, false proposals and preservation of native evidence. Include scenarios where residuals are dominated by noise or where low-residual regions contain important discoveries.

Perspective control should compete with fixed views, parallel views, learned task-conditioned routing and explicitly conditioned global representations. Evaluate task performance and selection regret against a qualified reference policy; retain perspective differences rather than forcing numerical comparability across incompatible scales.

## 7. Professional BU ecology and cross-system integration

Mixture-of-experts [15], federated learning [16], modular software, ensemble methods and multi-agent systems are related but not interchangeable. Federated learning commonly coordinates model training across distributed participants; MSCWEA's proposed federated BU ecology does not require shared model parameters or a single learning objective. A BU may contain algorithms, native data, a perspective-specific encoder, an LLM interface or combinations of these.

Cross-BU orthogonal Procrustes alignment [17] is a useful geometric baseline for compatible shared anchors. Anchor agreement must be assessed on held-out anchors and native semantics. A good geometric fit does not justify merging different CCC definitions.

| Architecture | Required comparison |
|---|---|
| Global unconditioned | Shared representation without perspective conditions |
| Global conditioned | Strong shared architecture with explicit context and sufficient capacity |
| Independent specialists | Local preservation without cross-BU coordination |
| Federated specialists | Local intelligence plus calling and bridges |
| Hybrid | Shared coordination with local and conditioned representations |

Control total parameters or representation capacity where meaningful, storage, task access, training data, communication and lifecycle resources. Report both equal-capacity and equal-cost comparisons rather than conflating them. Measure local task utility, cross-domain recall, routing errors, bridge coverage, integration cost, rollback and evidence integrity.

A conditioned global system that matches or outperforms specialists is a legitimate result. The proposed ecology must justify its operational advantages rather than rely on an artificially weak monolithic opponent.

## 8. Distillation, method transfer and assimilation

Hinton, Vinyals and Dean [18] investigate neural model knowledge distillation. Progressive Neural Networks [19] study transfer while retaining previous task capabilities. Transfer learning, program synthesis, case-based reasoning, tool use, retrieval-augmented generation and skill libraries likewise provide important comparison classes.

MSCWEA uses Structural Intelligence Distillation in a broader, explicitly defined sense: transferring candidate evidence, relations, methods, rules, perspectives or residuals from a Guest into a Base, subject to independent qualification and preservation. This is not a claim that conventional parameter distillation cannot retain knowledge or support continual learning.

A copied prompt or a successful external call can be a qualified calling capability without constituting native method assimilation. Test independent execution, held-out generalization, failure localization and subsequent method evolution separately. If the transferred method intrinsically requires an external tool, declare that dependency rather than labeling the method fully local.

**Baselines:** no transfer; guest-only execution; retrieval or prompt reuse; direct method copying; conventional model distillation when comparable; symmetric merge; Base–Guest qualification; active residual-driven distillation; bidirectional selective transfer. Match available source information, budgets and task distributions. Measure independent performance, reuse, false acceptance, negative transfer, source dependence, preservation, and validated gain per total cost. Deduplicate evidence by lineage and investigate dependence even between different root IDs.

## 9. Incremental growth and long-tail preservation

Continual learning, catastrophic forgetting, replay, regularization, progressive architectures [19] and dynamic representation updates are relevant to RC-16–RC-18. MSCWEA's incremental encoding proposal is an engineering preference subject to evidence, not a universal property of embeddings. Fixed coordinates can create accumulating distortion; global reconstruction can improve quality but potentially disrupt dependent artifacts.

Compare fixed-base insertion, local re-encoding, full batch reconstruction, periodic rebuild, replay or preservation regularization, perspective-conditioned growth and professional branching. Reuse previously acquired native observations in every baseline capable of doing so. Otherwise a cost advantage may merely reflect unequal data caching.

Track protected-pair distortion, old and new task recall, representation churn after appropriate coordinate alignment, branch growth, long-tail utility, maintenance cost and cumulative negative transfer. Include changing objectives, arrival order permutations, adversarial updates and rare high-value tasks. Measure whether branching delays useful integration or produces redundant specialists.

## 10. Cross-substrate and humanistic research boundaries

Complementary Learning Systems [20–21] provides an independently developed account of complementary learning and memory mechanisms. It motivates questions about stability, plasticity and transfer, not an identification of neural circuits with SI Brain Units. Comparative biology must account for phylogeny, development, ecological context, drift and selection. Synthetic computational examples cannot establish biological convergence.

Digital humanities, computational social science, network analysis and multi-criteria decision methods provide established alternatives for humanistic relational computation. Compare perspective-explicit structural models with qualitative analysis, transparent scoring and network baselines using independent domain review. Evaluate interpretability, evidence coverage and disagreements; do not treat ranking agreement as moral correctness.

Research Calling Path transfer likewise has methodological predecessors in case-based reasoning, scientific workflows and process tracing. Compare the extracted MSCWEA method operator library with a chronological narrative, a generic scientific checklist and an unaided control on prospective, held-out problems. Retrospective reconstruction is not direct measurement of internal cognition.

## 11. Claim-to-baseline coverage and release discipline

| Claims | Primary comparison families |
|---|---|
| RC-01–03 | MDS, metric embedding, distance objectives, provenance |
| RC-04–05 | Native graphs, entity resolution, metric indexes, ANN |
| RC-06–07 | Random, uncertainty and residual acquisition |
| RC-08–09 | Graph-native closure, qualitative and multi-criteria analysis |
| RC-10–11 | Fixed, parallel and conditioned perspective selection |
| RC-12–13 | Global conditioned, specialist, hybrid, graph and anchor alignment |
| RC-14–15 | Guest calling, direct transfer, symmetric merge, active distillation |
| RC-16–18 | Batch, incremental, replay, branching and conditioned growth |
| RC-19 | Independent biological comparative research |
| RC-20 | Unaided, narrative, operator library and generic checklist |

Before running an experiment, freeze data splits, native contracts, task scopes, baseline configurations, budget units, qualification thresholds, exclusion rules and random seeds. Fit embeddings and tune thresholds without held-out judgments. Distinguish analytical counterexamples, synthetic fixtures, empirical measurements and independent reproduction. Report uncertainty across seeds and workloads when relevant, not only best runs. Keep failures and inconclusive outcomes. No baseline is claimed to have been implemented or benchmarked by this document.

Prioritize EX-001 and EX-004 for encoding and localization, EX-008 and EX-009 for architecture and distillation, and EX-010 for incremental preservation. Record each result in the claim registry with versioned evidence and explicit residuals.

See [Claims and Evidence](CLAIMS-AND-EVIDENCE.md), [Structural Claims Registry](STRUCTURAL-CLAIMS-REGISTRY.md), [Testable Hypotheses](TESTABLE-HYPOTHESES.md), [MVP Validation Roadmap](MVP-VALIDATION-ROADMAP.md), and [Falsification and Negative Results](FALSIFICATION-AND-NEGATIVE-RESULTS.md). The latter files are planned release assets at drafting time.

## 12. Selected references and reading leads

- [1] V — Kruskal, J. B. (1964). Multidimensional scaling by optimizing goodness of fit to a nonmetric hypothesis. *Psychometrika*, 29, 1–27. https://doi.org/10.1007/BF02289565
- [2] V — Kruskal, J. B. (1964). Nonmetric multidimensional scaling: A numerical method. *Psychometrika*, 29, 115–129. https://doi.org/10.1007/BF02289694
- [3] R — Torgerson, W. S. (1952). Multidimensional scaling: I. Theory and method. *Psychometrika*, 17, 401–419.
- [4] R — Gower, J. C. (1966). Some distance properties of latent root and vector methods used in multivariate analysis. *Biometrika*, 53, 325–338.
- [5] R — Mikolov et al. (2013). Efficient estimation of word representations in vector space. https://arxiv.org/abs/1301.3781
- [6] R — Vaswani et al. (2017). Attention is all you need. https://arxiv.org/abs/1706.03762
- [7] R — Bordes et al. (2013). Translating embeddings for modeling multi-relational data. NeurIPS.
- [8] R — Nickel and Kiela (2017). Poincaré embeddings for learning hierarchical representations. https://arxiv.org/abs/1705.08039
- [9] R — van der Maaten and Hinton (2008). Visualizing data using t-SNE. *JMLR*, 9, 2579–2605.
- [10] R — McInnes, Healy and Melville (2018). UMAP: Uniform manifold approximation and projection for dimension reduction. https://arxiv.org/abs/1802.03426
- [11] R — W3C (2013). PROV-DM: The PROV data model. https://www.w3.org/TR/prov-dm/
- [12] R — Yianilos (1993). Data structures and algorithms for nearest neighbor search in general metric spaces. SODA.
- [13] R — Malkov and Yashunin (2020). Efficient and robust approximate nearest neighbor search using hierarchical navigable small world graphs. *IEEE TPAMI*. https://arxiv.org/abs/1603.09320
- [14] R — Settles (2009). Active learning literature survey. University of Wisconsin–Madison, Technical Report 1648.
- [15] R — Jacobs et al. (1991). Adaptive mixtures of local experts. *Neural Computation*, 3, 79–87.
- [16] R — McMahan et al. (2017). Communication-efficient learning of deep networks from decentralized data. AISTATS. https://arxiv.org/abs/1602.05629
- [17] R — Schönemann (1966). A generalized solution of the orthogonal Procrustes problem. *Psychometrika*, 31, 1–10.
- [18] V — Hinton, Vinyals and Dean (2015). Distilling the knowledge in a neural network. https://arxiv.org/abs/1503.02531
- [19] V — Rusu et al. (2016). Progressive neural networks. https://arxiv.org/abs/1606.04671
- [20] V — McClelland, McNaughton and O'Reilly (1995). Why there are complementary learning systems in the hippocampus and neocortex. *Psychological Review*, 102, 419–457. Author bibliography: https://web.stanford.edu/~jlmcc/papers/
- [21] V — Kumaran, Hassabis and McClelland (2016). What learning systems do intelligent agents need? Complementary learning systems theory updated. *Trends in Cognitive Sciences*, 20, 512–534. https://doi.org/10.1016/j.tics.2016.05.004

### Internal research relay

The following companion programs provide the conceptual lineage of MSCWEA; they are related research proposals, not independent corroboration:

- [Structural Intelligence Framework](https://github.com/sizhet/Structural-Intelligence-Framework)
- [Language-Mediated Structural Intelligence](https://github.com/sizhet/Language-Mediated-Structural-Intelligence)
- [Method Evolution and Transfer](https://github.com/sizhet/Method-Evolution-and-Transfer)
- [Dynamic and Growing Method Learning through Iterative Falsification and Localization](https://github.com/sizhet/Dynamic-Growing-Method-Learning-and-Iterative-Localization)

**Borrow established methods. Challenge proposed advantages. Preserve negative results. Relay qualified intelligence.**
