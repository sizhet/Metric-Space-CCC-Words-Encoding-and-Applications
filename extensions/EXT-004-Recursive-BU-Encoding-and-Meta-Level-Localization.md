# EXT-004 — Recursive BU Encoding and Meta-Level Localization

**Series:** Metric Space CCC Words Encoding and Applications (MSCWEA)  
**Authors:** Sizhe Tan & GPT-Obot  
**Release:** v0.1.0  
**Status:** Proposed research extension; synthetic reference experiment  
**License:** Apache-2.0

## Abstract

MSCWEA initially treats named objects and their CCC observations as inputs to evidence-linked computational encoding. This extension proposes that a Brain Unit (BU), including its methods, operational boundaries, evidence and performance history, can itself become a named object at a higher organizational granularity. A population of BUs can consequently support its own native relational space, computational representations, and Two-Phases Localization. The resulting meta-level localization does not replace object-level computation: it selects and coordinates the intelligence capable of performing that computation. Recursive organization may enable selective calling, professional branching, bidirectional distillation and economical growth without requiring a single homogeneous encoding. The proposal is a research hypothesis, not a demonstrated general routing or autonomous intelligence system.

## 1. From Object Encoding to Intelligence Encoding

An ordinary MSCWEA observation describes a relationship between two UTN objects under a declared CCC contract. Nothing in that abstraction requires the objects to be elementary concepts. They may be methods, closures, BUs, or qualified compositions of BUs.

A BU has a dual role: it executes intelligence at one level and is an object of comparison at another. This distinction makes it possible to search for the appropriate intelligence before searching for the answer itself. A query about a structural dependency, for example, may first localize a directional-graph specialist, then invoke its native search procedure.

This extension builds on [MSCWEA-010](../papers/MSCWEA-010-Federated-Professional-Encoding-BU-Ecology.md), [MSCWEA-011](../papers/MSCWEA-011-Cross-BU-Alignment-Bridging-and-Reversible-Merge.md), and [SPEC-007](../specs/SPEC-007-Encoding-BU-and-Cross-BU-Bridge-Interfaces.md).

![Federated professional encoding ecology](../figures/Fig-008-All-in-One-versus-Professional-BU-Ecology.png)

## 2. The BU as a First-Class Structural Object

A proposed meta-level descriptor is

$$B=(I,V,P,C,M,E,R,H,S),$$

where identity $I$ and version $V$ identify a BU snapshot; $P$ references its Perspective contracts; $C$ describes qualified capabilities; $M$ references methods and representations; $E$ references evidence; $R$ specifies resource and operational constraints; $H$ records task-conditioned performance history; and $S$ records lifecycle state.

This is a descriptor interface, not a replacement for existing Subject-SOS role organization. The descriptor must link to that organization where applicable. Capability claims must distinguish advertised, experimentally qualified, expired, and unknown capabilities. A self-description from an LLM or another BU is a candidate claim, not independent validation.

A BU may expose multiple capabilities and versions. A stable UTN identity is not evidence that all versions have the same behavior. Runtime availability, authorization and resource budgets must be checked independently of geometric proximity.

## 3. Native BU-to-BU CCC

A meta-level CCC observation may compare two BUs in terms of method compatibility, coverage overlap, complementary expertise, shared evidence, transferability, cost or failure patterns. Each comparison requires a declared perspective, task family, scale, observation time, version and evidence reference.

For a task family $t$ and perspective $p$, write

$$D^{(p,t)}_{ij}=d_{CCC}(B_i,B_j\mid p,t).$$

This notation does not imply a mathematical metric. Complementarity is not necessarily similarity; transfer from $B_i$ to $B_j$ may be asymmetric; shared evidence can make two BUs correlated rather than independently corroborating. Missing observations are unknown, not zero distances.

A symmetric capability-profile distance may be encoded into a Euclidean plane when qualified. Directional transfer, logical prerequisites and evidence dependence should remain separate relations or use appropriate alternative representations. See [EXT-003](EXT-003-Non-Euclidean-Directional-and-Multi-Plane-Encoding.md).

## 4. Recursive Granularity and Composition

| Level | Objects being localized | Example output |
|---|---|---|
| L0 | Domain objects | Candidate UTN entities |
| L1 | Methods | Candidate graph or metric search |
| L2 | Professional BUs | Qualified method providers |
| L3 | BU compositions or ecologies | Candidate coordinated workflow |

These levels are illustrative, not a mandatory hierarchy. A method may call a BU, and a BU may delegate to another method. A composition can expose a qualified interface and become a new object without losing its internal dependency graph.

A recursive closure descriptor must preserve membership, boundary conditions, dependencies, composition semantics and evidence. A centroid of member capabilities does not establish collective competence: a pipeline may fail because a single mandatory stage is absent. Nor does the union of advertised capabilities prove that those capabilities can interoperate.

## 5. Meta-Level Encoding and Task Representation

Let $z_i$ denote a computational representation of BU $B_i$. A task $q$ may be represented by $z_q$ only if the task-to-BU comparison contract defines a compatible feature space. A BU-to-BU embedding alone does not provide a valid out-of-sample task encoder.

A candidate routing score can be expressed as

$$s(q,B_i)=\|z_q-z_i\|_2.$$

This score is a localization signal, not a guarantee of suitability. A separate native evaluation checks task scope, method availability, evidence, cost and operational constraints. In particular, an excellent domain specialist may lack a required method or may be unavailable.

For sparse observations, active calling can acquire missing capability evidence instead of demanding a complete BU-to-BU matrix. An explicit uncertainty record must accompany inferred or unobserved relationships. Different task families may require different meta-level planes.

## 6. Recursive Two-Phases Localization

Phase 0 selects the task perspective, comparison contract and candidate representation. Meta-level Phase 1 localizes promising BUs or compositions. Meta-level Phase 2 evaluates their native capability contracts and qualifies the calling plan. Only then does a selected BU perform its own object-level localization and native verification.

```mermaid
flowchart TD
 Q[Task and constraints] --> P[Phase 0: perspective and representation]
 P --> M1[Meta Phase 1: BU candidates]
 M1 --> M2[Meta Phase 2: native capability checks]
 M2 --> O1[Selected BU: object localization]
 O1 --> O2[Native object verification]
 O2 --> R[Result and residual registry]
 R --> P
```

The final arrow represents a possible subsequent learning iteration, not an unconditional runtime loop. Each call must have a termination condition, a budget and an accountable result. Meta-level selection does not certify the domain answer; the domain verifier retains that responsibility.

![Two-Phases Localization](../figures/Fig-004-Euclidean-Assisted-Two-Phases-Localization.png)

## 7. Safe Exclusion and Meta-Level Recall

If a task-conditioned native scalar distance $d(q,B_i)$ and its surrogate $\hat d(q,B_i)$ have a certified bound $|d-\hat d|\leq\epsilon_i$, then

$$L_i=\max(0,\hat d(q,B_i)-\epsilon_i)$$

is a valid lower bound for nonnegative native distance. For a threshold $\tau$, exclude only when $L_i>\tau$. This bound does not certify capability, authorization, utility or availability. Those require separate checks. Observed training residuals are not certificates for unseen tasks.

For a closed benchmark, let $G(q)$ be the set of independently qualified BUs and $C(q)$ the candidates retained by the meta search. Candidate recall is $|G\cap C|/|G|$ when $G$ is nonempty; report empty ground-truth cases separately. A successful downstream answer does not prove high routing recall, because alternative competent providers may have been missed.

For recursive calls, end-to-end success must be measured directly. Multiplication of marginal recalls is not generally valid without independence; conditional stage success probabilities may instead be multiplied by the chain rule.

## 8. Calling–Echoing–Grouping at the Meta Level

The Mountain Echo Search (MES-SI) research direction suggests that choosing which mountain to call is itself intelligence. A meta-level BU index is a candidate organizational plane for that choice.

A calling request should carry task identity, perspective, required capabilities, budget, deadline, evidence requirements and a visited-call context. Echoes should identify the responding BU and version, proposed methods, scope, confidence or uncertainty, evidence and cost. Grouping may retain competing answers, complementary providers or explicit unresolved alternatives.

A BU that cannot answer directly may propose a qualified relay. A coordinator must prevent unbounded delegation using a depth limit, call budget, cycle detection and cancellation policy. Deduplication should not discard distinct perspectives merely because their names or coordinates are similar.

## 9. Meta-Level Residuals and Method Learning

Different residuals require different localization strategies:

| Residual | Candidate investigation |
|---|---|
| Encoding residual | Representation, dimensionality or observation coverage |
| Routing omission | Candidate generation, index, perspective or capability descriptor |
| Qualification failure | Stale claims, missing evidence or incompatible method |
| Execution failure | Native method, implementation or task assumptions |
| Composition failure | Interface mismatch, dependency or coordination |
| Cost overrun | Calling policy, resource model or delegation depth |

A task-conditioned selection regret can be defined as $\max_{B\in G(q)}U(q,B)-U(q,B_{selected})$ when the qualified alternatives and comparable utility are known. Otherwise report observed challenger improvement, not a claimed global optimum.

MET and DGML-IFL provide research directions for learning the calling policy from such failures. A routing residual is not automatically evidence that the selected BU should be modified; the error may lie in the coordinator or task representation.

## 10. Recursive Distillation and Evolution

A meta-level BU can learn which external BUs provide useful observations, methods or counterexamples. Base–Guest Distillation can then operate on both domain intelligence and meta-level calling intelligence. For example, a specialist may acquire a validated routing rule from a guest without importing its domain encoding.

The candidate evolution operators include descriptor refinement, bridge acquisition, method addition, professional branching, composition, suspension and reactivation. Merge is optional. CDE governance requires a versioned candidate delta, independent qualification, preservation gates, commit authority and rollback. Changes to a provider's capability contract invalidate dependent routing qualifications until rechecked; independent observations remain preserved.

A higher-level coordinator is not epistemically superior merely because it controls routing. Its own performance and claims must be subject to independent evaluation.

## 11. Bottom-Up Reference Experiment

The following closed synthetic fixture represents four BUs by two declared capability-profile coordinates. The query is at the origin. Native distance differs from vector distance by at most 0.2 in this fixture. A required directional capability is independently checked.

| BU | Coordinates | Native distance | Required capability |
|---|---|---:|---|
| A | (0.1, 0) | 0.15 | No |
| B | (0.3, 0) | 0.12 | Yes |
| C | (0.5, 0) | 0.35 | Yes |
| D | (1.0, 0) | 0.90 | Yes |

The threshold is 0.4. The qualified set is B and C. Fixed vector Top-1 selects A, which fails the capability check. Certified threshold localization retains A, B and C and safely excludes D. These bounds are verified by exhaustive inspection of the fixture only, not derived for unknown BUs.

A second fixture demonstrates composition: two providers may collectively advertise search and verification but cannot form a valid pipeline if their interface versions disagree. A third fixture illustrates bounded delegation in a cyclic call graph.

## 12. Executable Python Reference

Python 3 standard library only. Save the block as `ext004_lab.py` and run `python ext004_lab.py`.

```python
from math import hypot

rows = {
    'A': ((0.1, 0), 0.15, False),
    'B': ((0.3, 0), 0.12, True),
    'C': ((0.5, 0), 0.35, True),
    'D': ((1.0, 0), 0.90, True),
}
epsilon, threshold = 0.2, 0.4
scores = {k: hypot(*v[0]) for k, v in rows.items()}
assert all(abs(scores[k]-v[1]) <= epsilon+1e-12
           for k, v in rows.items())

def verify(candidates):
    return {k for k in candidates
            if rows[k][1] <= threshold and rows[k][2]}

def recall(candidates, truth):
    return len(set(candidates) & truth)/len(truth) if truth else None

truth = verify(rows)
fixed = sorted(rows, key=lambda k: (scores[k], k))[:1]
retained = [k for k in rows
            if max(0, scores[k]-epsilon) <= threshold+1e-12]
assert truth == {'B', 'C'}
assert fixed == ['A'] and verify(fixed) == set()
assert retained == ['A', 'B', 'C']
assert verify(retained) == truth
assert recall(fixed, truth) == 0
assert recall(retained, truth) == 1
assert recall([], set()) is None

# Composition: capability union alone is insufficient.
search = {'capability': 'search', 'output': 'schema-v1'}
verifier = {'capability': 'verify', 'input': 'schema-v2'}
def compatible(a, b):
    return a['output'] == b['input']
assert not compatible(search, verifier)
assert compatible(search, {**verifier, 'input': 'schema-v1'})

# Bounded relay traversal, one call per node in this toy policy.
graph = {'A': ['B'], 'B': ['A', 'C'], 'C': ['D'], 'D': []}
def relay(start, budget, max_depth):
    queue = [(start, 0)]
    visited, calls = set(), []
    while queue and len(calls) < budget:
        node, depth = queue.pop(0)
        if node in visited or depth > max_depth:
            continue
        visited.add(node)
        calls.append(node)
        queue.extend((n, depth+1) for n in graph[node])
    return calls
assert relay('A', 3, 5) == ['A', 'B', 'C']
assert relay('A', 10, 1) == ['A', 'B']
assert relay('A', 0, 5) == []
print('Exhaustive:', len(rows), sorted(truth))
print('Fixed Top-1:', len(fixed), recall(fixed, truth))
print('Bounded:', len(retained), recall(retained, truth))
print('All 13 assertions passed.')
```

The reference implements closed-fixture routing, interface equality and bounded graph traversal only. It does not train an embedding, discover capabilities, execute real distributed BUs or implement a production authorization policy. The toy deduplication key is a node identity; production calls need task, perspective and version context.

## 13. Economics and Acceptance Criteria

Compare exhaustive native capability evaluation, fixed vector routing, certified candidate search, and learned routing under equal task and resource budgets. Count descriptor acquisition, embedding construction, index maintenance, calls, native verification, communication, failed executions, audit and rollback. Meta-localization is useful only when its overhead is justified by qualified task outcomes or other declared benefits.

| ID | Acceptance criterion | Reference coverage |
|---|---|---|
| A01 | Fixture bound holds | Executable |
| A02 | Exhaustive qualified set reproduced | Executable |
| A03 | Nearest BU can fail native capability gate | Executable |
| A04 | Safe exclusion retains all qualified fixture BUs | Executable |
| A05 | Empty ground truth handled explicitly | Executable |
| A06 | Incompatible composition refused | Executable |
| A07 | Compatible interface accepted in toy fixture | Executable |
| A08 | Cycle, budget and depth limits respected | Executable |
| A09 | Versioned evidence resolution | Planned |
| A10 | Independent task verification | Planned |
| A11 | Stale capability invalidation | Planned |
| A12 | Recursive composition and rollback | Planned |
| A13 | Equal-budget lifecycle comparison | Planned |
| A14 | Held-out routing generalization | Planned |

The synthetic reduction from four to three native capability checks is not a measured runtime speedup. Fixture construction and certification costs must be included in a real benchmark.

## 14. Testable Hypotheses and Falsification

**H1 — Meta-localization economy.** Evidence-linked BU encoding reduces native capability checks at matched recall and total lifecycle budget. Falsify the claimed advantage if exhaustive or simple rule routing performs as well or better on held-out tasks.

**H2 — Recursive composition.** Qualified composition descriptors improve discovery of multi-BU solutions. Falsify if descriptor aggregation systematically hides mandatory dependencies or yields no gain over flat search.

**H3 — Residual-driven calling learning.** Learning from localized routing failures improves held-out selection utility. Falsify if improvements disappear under temporal splits, independent evaluation or distribution shifts.

**H4 — Selective ecological growth.** Meta-level routing and distillation permit specialist growth without unacceptable loss of core intelligence. Falsify if communication, verification and maintenance costs outweigh gains, or if conditioned global challengers dominate at equal budgets.

Use predeclared task distributions, held-out providers, version changes, adversarial claims, missing observations and repeated trials. Report negative results and uncertainty. Do not infer universal superiority from a four-provider fixture.

## 15. MVP Roadmap and Relay Invitation

Start with an in-process registry of three to five manually described BUs, a fixed task contract, independent capability tests and exhaustive ground truth. Add a computational index only after the native interface conforms. Next introduce multiple perspectives, missing bridges, version changes and incompatible compositions. Compare against rule-based and conditioned global challengers. Finally investigate active calling, learned routing and reversible distillation with explicit lifecycle costs.

Related assets: [SPEC-004](../specs/SPEC-004-Two-Phases-Localization-Contract.md), [SPEC-006](../specs/SPEC-006-Perspective-View-Lifecycle-and-Rollback.md), [SPEC-009](../specs/SPEC-009-Base-Guest-Distillation-Protocol.md), [EX-007](../examples/EX-007-Cross-BU-Alignment-and-Bridge-Lab.md), [EX-008](../examples/EX-008-All-in-One-versus-Professional-BU-Lab.md), and [EX-009](../examples/EX-009-Active-and-Bidirectional-Distillation-Lab.md).

Open Relay opportunities include task-to-BU encoding, capability calibration, multi-provider planning, certified recursive exclusion, delegation governance and cross-ecology interoperability. Relevant established baselines include hierarchical planning, mixture-of-experts routing, service discovery, algorithm selection and metric indexing; the proposed integration must be compared against these rather than claiming novelty for routing itself.

> Encode intelligence as an object. Localize the intelligence before localizing the answer. Verify at every necessary level. Grow recursively without losing accountability.
