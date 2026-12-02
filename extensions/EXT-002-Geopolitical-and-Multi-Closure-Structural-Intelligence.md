# EXT-002 — Geopolitical and Multi-Closure Structural Intelligence

**Series:** Metric Space CCC Words Encoding and Applications (MSCWEA)  
**Authors:** Sizhe Tan & GPT-Obot  
**Release:** v0.1.0  
**Status:** Research extension; proposed architecture and open validation  
**License:** Apache-2.0

## 1. Research proposition

Geographical proximity is only one of many relationships among world entities. Two distant regions may be closely connected through production networks, while neighboring regions may differ substantially in institutional arrangements, technological capabilities, or economic dependencies. MSCWEA proposes to encode explicitly defined CCC relationships into computational spaces without replacing the underlying evidence or the geographical world.

The central research proposition is that geopolitical analysis can benefit from a **recursive, perspective-governed ecology of structural closures**, supported by evidence-linked Euclidean encoding, native verification, and reversible evolution. This is not a proposal to reduce geopolitical judgment to a single numerical score. It is a proposal to make selected relationships computationally accessible while preserving their meaning, provenance, uncertainty, and disagreement.

This extension develops the research opening in [MSCWEA-008](../papers/MSCWEA-008-Recursive-Multi-Closure-Structural-Intelligence.md) and the synthetic computational laboratory in [EX-005](../examples/EX-005-Geo-and-Multi-Closure-Visualization-Lab.md).

![Recursive multi-closure intelligence](../figures/Fig-006-Recursive-Multi-Closure-Intelligence.png)

## 2. Physical geography and structural geography

A physical geographical representation locates an entity using a declared coordinate reference system, spatial extent, and observation time. A structural representation locates an entity relative to other entities under a declared comparison contract. Neither representation is necessarily reducible to the other.

For entity $i$, perspective $p$, and snapshot $t$, write

$$x_i^{(p,t)}=E_{p,t}(i),\qquad D_{ij}^{(p,t)}=d_{CCC}(i,j\mid p,t).$$

The encoding attempts to preserve selected observations $D_{ij}^{(p,t)}$. Coordinates have no independent geopolitical meaning unless the encoding contract establishes such meaning. Rotation, translation, reflection, dimension reduction, and projection may change the appearance of a map without changing its relevant distances.

Candidate planes include physical accessibility, trade composition, production capability, institutional compatibility, technological complementarity, and environmental exposure. These are examples of possible research contracts, not an exhaustive taxonomy. Geographic coordinates on a sphere or ellipsoid require an appropriate geodesic calculation; a planar map may introduce its own projection distortion.

A structural map should therefore identify its plane, time, units, observation coverage, and encoding version. A visually short distance is a calling signal for investigation, not proof of alliance, equivalence, or shared intent.

## 3. World entities and evidence-linked observations

UTN provides a proposed identity and naming interface for entities at different granularities: countries, regions, ports, firms, institutions, industrial sectors, infrastructure networks, and explicitly defined coalitions. An entity's name alone is insufficient to establish its scope. Boundary changes, disputed definitions, organizational restructuring, and temporal validity require explicit identity governance.

A minimal observation record includes:

```yaml
observation_id: obs-001
subject_utn: synthetic:region:A
object_utn: synthetic:region:B
ccc_contract: trade-profile-distance:v1
perspective: economic-composition:v1
snapshot: synthetic-t0
native_distance: 0.25
unit: normalized-distance
relation_direction: symmetric
pre_fold_ref: synthetic:alignment:001
scoring_tree_ref: synthetic:tree:001
evidence_refs: [synthetic:dataset:001]
qualification: synthetic-fixture-only
```

This illustrative record does not claim that a real observation has been collected. Production records should follow [SPEC-001](../specs/SPEC-001-UTN-CCC-Distance-Observation-Schema.md), including evidence lineage, uncertainty, and qualification. A missing relationship must remain unknown rather than silently becoming zero, maximum distance, or a negative observation.

## 4. Closure as an explicit structural object

A closure in this extension is an operationally defined grouping, not necessarily a topological closure or a graph-theoretic connected component. It has a membership contract, scope, internal relations, boundary conditions, and evolution policy. A cluster discovered from an embedding is only a candidate closure until its defining conditions are evaluated.

Represent a closure as

$$S=(I,M,C,B,P,T,V),$$

where $I$ is its identity, $M$ its membership records, $C$ its internal comparison contracts, $B$ its boundary rules, $P$ its perspective, $T$ its temporal scope, and $V$ its version. This tuple is a proposed conceptual interface, not a replacement for the existing UTN or Subject-SOS specifications.

Membership can be categorical, conditional, overlapping, or graded if the contract permits it. A graded membership value is not automatically a probability. Explicit exclusions and unresolved membership candidates should remain available for review. Closure membership may reflect formal membership, functional participation, or an analytical grouping; these categories must not be conflated.

## 5. Intra-closure structural intelligence

Intra-closure analysis asks what relationships make a closure coherent, heterogeneous, resilient, or susceptible to structural change. For a symmetric distance contract, one possible summary is

$$\bar d_S=\frac{\sum_{i<j\in S}w_{ij}d_{ij}}{\sum_{i<j\in S}w_{ij}},$$

computed over observed eligible pairs only, with nonnegative declared weights and a positive denominator. Report observation coverage separately. For a singleton or an empty observed-pair set, the statistic is undefined, not zero.

Useful complementary summaries include distance quantiles, diameter where coverage permits, subclosure structure, boundary members, and relation-specific centrality. A mean distance does not establish political cohesion or resilience. Such interpretations require separate hypotheses and evidence. Missing observations may be systematically biased, and a low mean may conceal a small but critical internal contradiction.

Candidate evolution operations include membership refinement, subclosure discovery, branching, relinking, and targeted evidence acquisition. None is authorized by a numerical summary alone.

## 6. Inter-closure intelligence and overlapping membership

Inter-closure relations should be represented as a family of contracts rather than a single geopolitical distance. Two closures may have strong commercial links, weak institutional alignment, and asymmetric infrastructure dependencies at the same time.

A cross-closure summary may aggregate eligible pairs from $S\times T$, excluding self-pairs and documenting overlap, weights, missingness, and duplicate treatment. A shared member should not be counted as evidence of an independent cross-closure relationship. A closure-level comparison can also use distributions, boundary interfaces, or explicit functional dependencies rather than averaging all pairs.

For example, a synthetic economic closure $S=\{A,B,C\}$ and technology closure $T=\{C,D,E\}$ share entity C. C is a candidate bridge for investigation, but membership overlap alone does not demonstrate actual mediation or causal influence. The closure graph must preserve the distinction between membership edges, native CCC observations, and inferred calling paths.

Multiple memberships are a feature, not necessarily a classification error. They permit a world entity to participate in different structural organizations without forcing a single exclusive partition.

## 7. Directional dependency and non-Euclidean relations

A symmetric Euclidean distance cannot faithfully represent every directional relationship. For example, let $f_{ij}$ be a flow from supplier $i$ to recipient $j$, and let $F_j$ be the total relevant inbound flow to $j$. A possible recipient exposure measure is $a_{ij}=f_{ij}/F_j$ when $F_j>0$. In general $a_{ij}\ne a_{ji}$. Zero denominators and missing flows must be handled explicitly.

Consider the synthetic observations $a_{AB}=0.8$ and $a_{BA}=0.1$. Any symmetric scalar approximation $s$ has maximum absolute error at least $0.35$, since the difference between the two observations is $0.7$. Their midpoint $s=0.45$ achieves that lower bound for this pair, but loses the direction of dependence. It is not a qualified substitute for either native observation.

Candidate approaches include directed graphs, separate source and target representations, relation-specific computational planes, and asymmetric scoring functions. A symmetric projection may still be useful for candidate generation if its information loss is explicit and native verification is mandatory. Signed, causal, logical, and normative relations likewise require their own contracts; they should not be treated as ordinary distances by default.

## 8. Recursive closure encoding and localization

A closure may itself become a higher-granularity UTN object. Its representation can include a centroid, radius, distribution, boundary interfaces, membership version, and links to member-level evidence. The higher-level object does not replace its internal structure.

For a closure $S$ with coordinates $x_i$, center $\mu_S$, and radius $r_S=\max_{i\in S}\|x_i-\mu_S\|$, suppose a qualified uniform bound $\epsilon_S$ holds for every relevant query-member native distance:

$$|d(q,i)-\|x_q-x_i\||\le\epsilon_S.$$

Then

$$d(q,i)\ge L_S=\max(0,\|x_q-\mu_S\|-r_S-\epsilon_S).$$

For an inclusive native threshold $\tau$, the entire closure can be excluded only if $L_S>\tau$. The result follows from the Euclidean triangle inequality and the declared bound; it does not require the native relation itself to satisfy the triangle inequality. It does require compatible coordinates and a valid bound covering all relevant members. An observed training maximum is not a certificate for unknown pairs.

A recursive search may expand promising closures and verify individual members natively. Overlapping closures require UTN deduplication and coverage accounting. Stale membership, missing coordinates, or unqualified bounds require fallback or an explicitly incomplete result. This extends [SPEC-004](../specs/SPEC-004-Two-Phases-Localization-Contract.md).

## 9. Perspective governance and disagreement

A geopolitical structural map reflects choices about what is compared, which observations are admissible, how variables are normalized, and how evidence is folded. A Perspective View should be versioned and governed as an intelligence object, with its purpose, scope, CCC contracts, evidence policy, and decision policy declared.

![Perspective control and lifecycle](../figures/Fig-007-Perspective-Control-and-Lifecycle.png)

Cross-perspective differences may reveal substantive disagreement rather than computational error. Compare numerical distances only when their scales and meanings are compatible; otherwise compare explicitly defined neighborhood, rank, or relational profiles. Preserve excluded observations, opposing evidence, and unresolved disagreements. Do not infer an actor's motives from geometric position alone.

A perspective may be useful for one task and inappropriate for another. Phase 0 Perspective Localization can select or combine candidate perspectives before computational localization. Independent task validation, sensitivity analysis, and versioned rollback are necessary safeguards. See [SPEC-006](../specs/SPEC-006-Perspective-View-Lifecycle-and-Rollback.md).

## 10. Dynamic structural geography

Structural geography evolves as observations, entities, and contracts change. A temporal analysis should distinguish native relation change, membership change, perspective change, encoding change, and evidence correction. Coordinate motion alone cannot distinguish these causes.

For comparable contracts, a native differential is

$$\Delta D_{ij}=D_{ij}^{(p,t_1)}-D_{ij}^{(p,t_0)}.$$

Coordinate trajectories require a qualified common frame or alignment using stable anchors and held-out checks. Even a good alignment does not establish that the underlying meaning stayed constant. When definitions change, maintain separate versions or a validated bridge rather than silently treating the series as homogeneous.

An encoding residual $R_{ij}=D_{ij}-\|x_i-x_j\|$ may identify a region of the structural map worth investigating. Its cause may be inadequate dimension, missing evidence, incompatible perspectives, or an immature closure definition. CDE proposals should be independently validated, reversible, and rejected when they merely improve map fit at the expense of correct native evidence.

## 11. Bottom-up synthetic investigation

Use five fictional entities with two independent one-dimensional structural planes. All distances are absolute coordinate differences within the declared plane; they are not measurements of actual countries.

| Entity | Physical position (synthetic units) | Economic profile coordinate | Economic closure S | Technology closure T |
|---|---:|---:|---|---|
| A | 0 | 0 | yes | no |
| B | 1 | 4 | yes | no |
| C | 8 | 1 | yes | yes |
| D | 9 | 5 | no | yes |
| E | 10 | 6 | no | yes |

A's physical nearest neighbor is B, while its economic nearest neighbor is C. The mean economic intra-closure distance is $8/3$ for S and $10/3$ for T. These means do not establish which closure is more effective or legitimate. C is an overlapping member. For query A, threshold 2, and closure T, the center is 4 and radius 3, giving a lower bound of 1 under exact encoding. T cannot be safely excluded because C is a qualifying member.

A small reproducible arithmetic check (Python standard library):

```python
from itertools import combinations
from math import isclose

physical = dict(zip('ABCDE', [0, 1, 8, 9, 10]))
economic = dict(zip('ABCDE', [0, 4, 1, 5, 6]))
S, T = set('ABC'), set('CDE')

def nearest(q, plane):
    return min((i for i in plane if i != q),
               key=lambda i: (abs(plane[i]-plane[q]), i))

def mean_distance(group, plane):
    values = [abs(plane[i]-plane[j])
              for i, j in combinations(sorted(group), 2)]
    return sum(values)/len(values)

assert nearest('A', physical) == 'B'
assert nearest('A', economic) == 'C'
assert S & T == {'C'}
assert isclose(mean_distance(S, economic), 8/3)
assert isclose(mean_distance(T, economic), 10/3)
center = sum(economic[i] for i in T)/len(T)
radius = max(abs(economic[i]-center) for i in T)
lower = max(0, abs(economic['A']-center)-radius)
assert isclose(lower, 1)
assert lower <= 2
assert {i for i in T if abs(economic[i]-economic['A']) <= 2} == {'C'}
assert isclose(max(abs(.8-.45), abs(.1-.45)), .35)
print('Synthetic arithmetic checks passed.')
```

## 12. Candidate applications and responsible boundaries

Potential applications include supply-chain dependency exploration, infrastructure accessibility, trade-profile similarity, regional environmental exposure, institutional comparison, and historical structural change. A first real-data MVP should select a narrow, measurable contract, such as similarity between normalized trade-composition vectors for a declared year. Trade similarity must not be interpreted as political allegiance.

Possible public data sources for later evaluation include UN Comtrade, World Bank indicators, and official statistical agencies. No data from these sources are used or verified in this extension. A real experiment must document licensing, coverage, revisions, reporting discrepancies, normalization, and time alignment. Disputed boundaries and contested categories require transparent source attribution and alternative representations where appropriate.

The system should support investigation rather than automatic political adjudication, collective blame, or unsupported causal inference. Sensitive individual-level data are unnecessary for the proposed aggregate MVP. Any consequential use requires domain review and explicit uncertainty reporting.

## 13. MVP roadmap and acceptance criteria

Start with EX-005 and the arithmetic fixture above. Next, construct a versioned dataset of 20–50 aggregate entities, two compatible comparison contracts, and several explicit overlapping closures. Compare exhaustive native search, vector-assisted search, and closure-assisted search under identical task and evidence budgets. Evaluate recall, distortion, native calls, update cost, coverage, and evidence resolution. Use graph-only and conditioned global representations as challengers. Do not infer speedup from native-call counts alone.

| ID | Acceptance criterion | Status in this extension |
|---|---|---|
| A01 | Different planes yield different nearest neighbors | Synthetic arithmetic |
| A02 | Overlapping membership is retained | Synthetic arithmetic |
| A03 | Intra-closure summaries are reproducible | Synthetic arithmetic |
| A04 | Closure bound does not exclude a qualifying member | Synthetic arithmetic |
| A05 | Directional folding loss is explicit | Synthetic arithmetic |
| A06 | Unknown observations remain unknown | Planned |
| A07 | Evidence drilldown resolves original records | Planned |
| A08 | Stale bounds disable safe exclusion | Planned |
| A09 | Overlapping search results are deduplicated | Planned |
| A10 | Perspective disagreement remains visible | Planned |
| A11 | Temporal frame changes are distinguished from native changes | Planned |
| A12 | Rollback preserves independent qualified observations | Planned |
| A13 | Real-data results are reproducible with source versions | Planned |
| A14 | Lifecycle costs and matched-budget baselines are reported | Planned |

## 14. Testable hypotheses and falsification

**H1 — Multi-plane utility.** Perspective-specific encoding improves task recall over a perspective-independent representation under a matched budget. Falsify or narrow the claim if a conditioned global challenger performs equally well or better. Distinguish logical perspective separation from physical BU separation.

**H2 — Recursive localization economy.** Qualified closure bounds reduce native calls without losing eligible answers. Falsify the implementation if any certified exclusion removes a true answer; reject the economic advantage if total lifecycle cost is not reduced.

**H3 — Residual-guided discovery.** Residual-driven investigation identifies more independently qualified structural corrections per evidence budget than random or native-profile-only selection. Falsify if the gain disappears under held-out evaluation or merely rewards encoding repair.

**H4 — Temporal interpretability.** Versioned native observations and aligned computational frames improve the ability to distinguish real relational changes from representation changes. Falsify if reviewers cannot reliably distinguish injected changes or if alignment introduces misleading trajectories.

These hypotheses concern computational and analytical performance, not a claim that geopolitical outcomes are predictable from distances. Pre-register tasks, thresholds, budgets, and negative-result reporting. Preserve unsuccessful perspectives and competing explanations.

## 15. Relay opportunities and conclusion

This extension opens research interfaces to geographical information systems, network science, computational social science, international political economy, and the broader SI research program. Established methods in those fields are important baselines; no novelty or superiority claim is made for clustering, network analysis, multidimensional scaling, or geographical visualization themselves.

Potential Relay Pieces include dynamic closure membership learning, directional dependency planes, cross-closure bridge acquisition, perspective selection under uncertainty, and recursive closure encoding at multiple granularities. MES-SI offers a conceptual connection through selective calling across organizational planes; DGML-IFL offers a research route for learning investigation methods from failures; LMSI offers a language-mediated interface for explaining evidence and structural disagreements. These connections remain proposed integrations.

Related repository assets: [MSCWEA-007](../papers/MSCWEA-007-Encoding-Residual-Driven-Structural-Evolution.md), [MSCWEA-009](../papers/MSCWEA-009-Perspective-Governed-Encoding-and-Learning.md), [EX-006](../examples/EX-006-Perspective-Selection-and-Rollback-Lab.md), [EXT-003](EXT-003-Non-Euclidean-Directional-and-Multi-Plane-Encoding.md), and [open residuals](../research/OPEN-RESIDUALS-AND-RELAY.md).

The central opportunity is to make structural geography computationally accessible without confusing a map with the world it represents. A closure is an intelligence object with internal structure, not merely a point; a perspective is a governed interpretation, not an invisible parameter; a residual is a research opening, not an automatic verdict.

> Locate geographically. Compare structurally. Encode selectively. Preserve overlapping closures. Verify natively. Evolve with evidence.
