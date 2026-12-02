# EX-008 — All-in-One versus Professional BU Lab

**Series:** Metric Space CCC Words Encoding and Applications (MSCWEA)  
**Authors:** Sizhe Tan & GPT-Obot  
**Release:** v0.1.0  
**Status:** Synthetic computational example; open empirical validation  
**License:** Apache-2.0

## 1. Research purpose

This laboratory compares three organizational architectures for evidence-linked CCC encoding: a unified global encoding, independent professional Brain Units (BUs), and a federated ecology with selective cross-BU bridges. It asks when professional specialization preserves useful intelligence and when global integration offers a better computational tradeoff.

The experiment is not a comparison of trained large language models. All-in-One refers here to a shared coordinate representation and retrieval service. Professional BU refers to a scoped native CCC contract, encoding, and retrieval service. The fixture isolates a representation bottleneck and a cross-domain discovery bottleneck; neither is asserted to characterize every real intelligence system.

![All-in-One versus Professional BU Ecology](../figures/Fig-008-All-in-One-versus-Professional-BU-Ecology.png)

## 2. Governing principles

- Native observations remain authoritative for their declared scope, subject to independent evidence review.
- A missing cross-BU observation is unknown, not zero or infinity.
- Coordinate proximity is a calling signal, not a structural decision.
- Local preservation and cross-domain discovery are separate objectives.
- A global model may preserve multiple perspectives through conditioning, separate heads, or sufficient dimensions. Such alternatives must be included in a fair comparison.
- No architecture is qualified merely by minimizing average distortion.

See [MSCWEA-010](../papers/MSCWEA-010-Federated-Professional-Encoding-BU-Ecology.md), [SPEC-007](../specs/SPEC-007-Encoding-BU-and-Cross-BU-Bridge-Interfaces.md), and [SPEC-008](../specs/SPEC-008-Reversible-Merge-and-Compatibility-Gates.md).

## 3. Synthetic native fixture

Four shared UTN identities Q, A, B and C have two independent, normalized feature coordinates. P and R are artificial perspectives, not claims about actual words or human concepts.

| UTN | P coordinate | R coordinate |
|---|---:|---:|
| Q | 0 | 0 |
| A | 1 | 4 |
| B | 4 | 1 |
| C | 6 | 6 |

Define the native distance in each perspective as the absolute difference of its declared feature. Both are exact one-dimensional metrics on this fixture. Every observation has a stable pair ID, perspective ID, version v1, and a reference to the corresponding two synthetic feature records. These records are ground truth only for this laboratory.

| Pair | P | R | Equal-weight folded distance |
|---|---:|---:|---:|
| Q,A | 1 | 4 | 2.5 |
| Q,B | 4 | 1 | 2.5 |
| Q,C | 6 | 6 | 6 |
| A,B | 3 | 3 | 3 |
| A,C | 5 | 2 | 3.5 |
| B,C | 2 | 5 | 3.5 |

The equal-weight fold is itself a valid metric here. It is a third comparison contract, not a replacement for P or R. Its native evidence must retain both component distances.

## 4. Competing architectures

**G — All-in-One, unconditioned:** store one scalar coordinate per identity, use the arithmetic mean of the two feature coordinates, and retrieve with absolute distance. This deliberately restricted baseline is not claimed to be an optimal global embedding.

**S — Specialist:** store one scalar coordinate per identity per perspective. Route a task to its declared perspective. No cross-BU calling is enabled.

**H — Hybrid:** use the same specialist coordinates and add an explicit bridge registry and calling coordinator. A bridge has source and target identities, task scope, evidence reference, version and status. A bridge authorizes candidate discovery, not acceptance.

**G+ — Conditioned global challenger:** store both feature coordinates in a single service and select the appropriate component for each task. Enable the same bridge registry as H. This is an important control: organizational separation alone need not improve mathematical representation.

G has four stored scalar coordinates; S, H and G+ each have eight, excluding metadata and bridge records. Thus the first comparison is a resource tradeoff, not a matched-capacity claim. H and G+ are matched in this fixture for coordinate count and bridge content.

## 5. Experiment A — Local intelligence preservation

For each perspective and each query identity, retrieve one nearest other identity. Use alphabetical identity order to break ties consistently. The native reference is the nearest identity under the declared perspective. Report top-1 recall over all eight query/perspective combinations.

For representation error use all six unordered pairs in each perspective, with equal observation weights:

$$R_{ij}^{(p)}=D_{ij}^{(p)}-\widehat D_{ij}^{(p)},\qquad
\mathrm{RMSE}=\sqrt{\frac{1}{12}\sum_{p,i<j}(R_{ij}^{(p)})^2}.$$

Report maximum absolute error separately. These are task-relative errors, not necessarily errors relative to the folded contract. G is evaluated against P and R because the task requests those contracts. A separate fold-specific evaluation must not be substituted for this one.

For Q, P prefers A and R prefers B. A single perspective-independent top-1 answer cannot satisfy both. This impossibility holds regardless of dimension if the retrieval ranking is independent of perspective. It does not apply to conditioned global models.

## 6. Experiment B — Cross-BU discovery

Create a separate task: find all qualified remote alternatives for a local object L. The remote BU contains X, Y, Z. Independent native task evidence declares X and Y qualified, Z unqualified. This is a binary task predicate, not a metric distance.

The bridge registry contains L→X and L→Z, both active candidate links. L→Y is intentionally missing. A bridge is neither a positive nor a negative task judgment. The independent verifier accepts X and rejects Z.

Compare exhaustive remote verification (three calls), isolated S (no remote calls), and H/G+ (two remote calls via bridges). The unconditioned G coordinate service has no remote bridge in this fixture; report its cross-task capability as not assessed rather than inventing coordinates for L, X, Y, Z.

The initial hybrid result is partial: one of two true alternatives is discovered. Acquire an additional independently sourced bridge L→Y, then repeat. Recall improves, but the number of remote verifications rises to three. This illustrates that greater integration need not reduce per-query work. Bridge acquisition and maintenance also have costs.

A production coordinator must report unsearched remote scope and must not label the initial result complete. In this closed fixture, completion after the added bridge follows from enumerating all three remote candidates, not from bridge existence alone.

## 7. Experiment C — Preservation and negative transfer

Use a hard local gate: top-1 recall must be 1.0 and maximum task-relative distortion must not exceed 0.25. These thresholds are illustrative policy choices, not universal constants.

G fails the gate. S, H and G+ pass. Suspend L→X and repeat the remote search with the initial registry: only Z is verified and no qualified alternative is returned. The local coordinates and native observations remain unchanged. This demonstrates a scoped bridge suspension, not a full persistent rollback implementation.

A bridge should be suspended if its source version becomes stale, its scope changes, or evidence is invalidated. Reinstatement requires a fresh compatibility check. Independent native evidence remains available for review.

## 8. Runnable reference experiment

Python 3.10+; standard library only. Save the following block as `ex008.py` and run `python ex008.py`. No external data or network access is required.

```python
from itertools import combinations
from math import sqrt, isclose

ids = ('Q', 'A', 'B', 'C')
P = dict(zip(ids, (0, 1, 4, 6)))
R = dict(zip(ids, (0, 4, 1, 6)))
native = {'P': P, 'R': R}
mean = {i: (P[i] + R[i]) / 2 for i in ids}

def distance(coords, a, b):
    return abs(coords[a] - coords[b])

def nearest(coords, q):
    return min((i for i in ids if i != q),
               key=lambda i: (distance(coords, q, i), i))

def evaluate(views):
    errors, hits = [], []
    for p, truth in native.items():
        pred = views[p]
        for a, b in combinations(ids, 2):
            errors.append(distance(truth, a, b) - distance(pred, a, b))
        for q in ids:
            hits.append(nearest(pred, q) == nearest(truth, q))
    return (sqrt(sum(e*e for e in errors)/len(errors)),
            max(map(abs, errors)), sum(hits)/len(hits))

architectures = {'G': {'P': mean, 'R': mean},
                 'S': native, 'H': native, 'G+': native}
results = {name: evaluate(v) for name, v in architectures.items()}
for name, (rmse, maximum, recall) in results.items():
    print(name, f'RMSE={rmse:.6f}', f'MAX={maximum:.6f}',
          f'RECALL={recall:.3f}')
assert nearest(P, 'Q') == 'A'
assert nearest(R, 'Q') == 'B'
assert nearest(mean, 'Q') == 'A'
assert results['G'][2] < 1
assert results['G'][1] > .25
assert all(results[n] == (0, 0, 1) for n in ('S', 'H', 'G+'))

def gate(result):
    return result[1] <= .25 and result[2] == 1
assert not gate(results['G'])
assert all(gate(results[n]) for n in ('S', 'H', 'G+'))

remote = {'X': True, 'Y': True, 'Z': False}
truth = {k for k, v in remote.items() if v}
bridges = {'X': 'ACTIVE', 'Z': 'ACTIVE'}

def verify(candidates):
    candidates = set(candidates)
    accepted = {i for i in candidates if remote[i]}
    return accepted, len(candidates), len(accepted & truth)/len(truth)

def call(registry):
    return verify(i for i, status in registry.items() if status == 'ACTIVE')

baseline = verify(remote)
isolated = verify([])
initial = call(bridges)
expanded = call({**bridges, 'Y': 'ACTIVE'})
suspended = call({**bridges, 'X': 'SUSPENDED'})
for name, result in [('exhaustive', baseline), ('isolated', isolated),
                     ('hybrid_initial', initial), ('hybrid_expanded', expanded),
                     ('hybrid_suspended', suspended)]:
    print(name, sorted(result[0]), result[1], result[2])
assert baseline == ({'X', 'Y'}, 3, 1)
assert isolated == (set(), 0, 0)
assert initial == ({'X'}, 2, .5)
assert expanded == baseline
assert suspended == (set(), 1, 0)
assert evaluate(native) == results['H']
print('All embedded assertions passed.')
```

## 9. Result interpretation

The restricted global representation cannot preserve conflicting perspective-specific rankings. Specialist and conditioned global representations both preserve the two contracts exactly. Consequently this fixture supports perspective separation, not a universal preference for distributed deployment.

The bridge experiment exposes a different bottleneck: discovery coverage. A perfect local representation does not guarantee cross-domain recall. A bridge can improve discovery without merging coordinate systems, yet incomplete bridges can miss true answers. The independent verifier rejects the false candidate Z.

The expected cross-task outcomes are:

| Strategy | Native remote calls | Accepted | Recall |
|---|---:|---|---:|
| Exhaustive | 3 | X,Y | 1.0 |
| Isolated | 0 | none | 0.0 |
| Initial hybrid | 2 | X | 0.5 |
| Expanded hybrid | 3 | X,Y | 1.0 |
| Suspended bridge | 1 | none | 0.0 |

G+ with the same bridge policy has the same outcomes as H. No measured latency or memory superiority is implied.

## 10. Lifecycle economics

For a declared workload W, compare total cost over a common horizon:

$$C_{life}=C_{build}+C_{update}+C_{bridge}+C_{route}+C_{query}+C_{verify}+C_{audit}+C_{rollback}.$$

Report actual bytes, CPU time, peak memory, network traffic where applicable, and human evidence-acquisition effort separately before converting to a common cost unit. Count shared native evidence once only when genuinely reused. Do not treat the four versus eight scalar coordinates as total storage. Bridge metadata and duplicate indexes may dominate small systems.

For an incremental update affecting one perspective, S/H can in principle update only its local artifact. G+ can do the same if its components are independently maintained. A coupled global representation may require broader updates, but this depends on the algorithm and must be measured rather than assumed.

Compare validated task gain per lifecycle cost only after hard preservation gates pass. Report Pareto frontiers when cost and quality cannot be reduced to a defensible common scalar.

## 11. Extended experimental design

Use three or more BUs, varying shared UTN overlap, perspective conflict, bridge density, query mix, update frequency, and long-tail prevalence. Hold out queries and bridge evidence from model selection. Compare global weighted MDS, conditioned global models, independent local MDS, and hybrid bridge search at matched total memory and compute budgets as well as matched quality targets. Include a global model with sufficient capacity and a no-conflict workload where shared encoding may be economical.

Report per-BU and worst-BU recall, critical pair error, cross-domain recall, unknown coverage, update cost, and recovery cost. Use repeated seeded trials and uncertainty intervals. Separate construction costs from amortized query costs. No ANN acceleration is measured by the reference script.

## 12. Acceptance tests

| ID | Requirement | Reference coverage |
|---|---|---|
| T01 | P and R disagree on Q nearest neighbor | Executable |
| T02 | Deterministic tie handling | Executable |
| T03 | Global restricted representation loses local recall | Executable |
| T04 | Global restricted representation fails max-error gate | Executable |
| T05 | Specialist exact local representation | Executable |
| T06 | Hybrid preserves specialist local quality | Executable |
| T07 | Conditioned global challenger matches specialists | Executable |
| T08 | Hard gate rejects G | Executable |
| T09 | Exhaustive remote reference | Executable |
| T10 | Isolated remote discovery limitation | Executable |
| T11 | Sparse bridge has incomplete recall | Executable |
| T12 | False bridge candidate rejected natively | Executable (initial accepted set) |
| T13 | Expanded bridge recovers full fixture recall | Executable |
| T14 | Suspension changes remote result without local loss | Executable |
| T15 | Versioned evidence and compatibility enforcement | Planned |
| T16 | Persistent rollback and independent delta preservation | Planned |
| T17 | Matched-resource lifecycle benchmarking | Planned |
| T18 | Coverage and provenance audit across distributed services | Planned |

## 13. Falsification and negative results

The broad ecology hypothesis is weakened if conditioned global systems consistently match or exceed hybrid quality at lower lifecycle cost across representative held-out workloads. It is also weakened if routing and bridge overhead erase local-update savings, or if bridge coverage cannot be maintained economically. Conversely, a global representation should not be declared adequate if it violates critical local gates despite excellent aggregate scores.

Record negative results with workload, budget, architecture version, scope and evidence. Do not change the native contract merely to improve a favored architecture's score. The toy fixture establishes logical counterexamples and control-flow behavior only.

## 14. Reproducibility and open residuals

Suggested output directory: `runs/EX-008/<run-id>/`, containing fixture version, architecture manifest, results JSON, bridge registry snapshot, gate decisions and execution environment. The reference script prints results; persistent output, evidence registry and transactional rollback remain implementation work. The architecture and thresholds are author-proposed experimental choices. No real-world semantic data, trained model, distributed service, or measured scaling law is supplied.

## 15. Relay directions

Bridge selection, routing, and the decision to merge or preserve a specialist can themselves become method-learning objects. Compare selective active calling with random bridge acquisition under equal evidence budgets. Study when a guest can improve a base without degrading its critical local capabilities. Continue with [EX-009](EX-009-Active-and-Bidirectional-Distillation-Lab.md) and [EX-010](EX-010-Incremental-Encoding-and-Long-Tail-Branching-Lab.md).

> Preserve professional intelligence. Integrate selectively. Compare at equal budgets. Let evidence decide the architecture.
