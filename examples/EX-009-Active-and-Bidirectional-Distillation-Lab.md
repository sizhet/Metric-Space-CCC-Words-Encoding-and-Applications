# EX-009 — Active and Bidirectional Distillation Lab

**Series:** Metric Space CCC Words Encoding and Applications (MSCWEA)  
**Authors:** Sizhe Tan & GPT-Obot  
**Release:** v0.1.0  
**Status:** Synthetic executable reference experiment; open validation  
**License:** Apache-2.0

## 1. Purpose

This lab investigates whether independently evolving Professional Brain Units (BUs) can exchange useful structural intelligence without merging their entire knowledge bases or computational coordinate systems. It operationalizes Base–Guest Intelligence Distillation (BGID) and Residual-Driven Active Distillation (RDAD) as small, inspectable transactions.

The proposed mechanism is not conventional neural-network teacher–student compression. Here, a guest supplies explicit structural observations, evidence or methods; a base independently qualifies candidate deltas and decides whether to assimilate them. Both units may alternate roles.

The primary hypothesis is that selective, bidirectional transfer can improve validated task coverage while preserving local capabilities. A second hypothesis is that residual-directed calling can reduce acquisition costs relative to indiscriminate transfer. Neither hypothesis is established by the synthetic fixture alone.

![Base–Guest and bidirectional intelligence distillation](../figures/Fig-010-Base-Guest-and-Bidirectional-Distillation.png)

## 2. Research connections

Read alongside [MSCWEA-012](../papers/MSCWEA-012-Base-Guest-and-Bidirectional-Intelligence-Distillation.md), [SPEC-009](../specs/SPEC-009-Base-Guest-Distillation-Protocol.md), [SPEC-010](../specs/SPEC-010-Incremental-Encoding-and-Preservation-Gates.md), and [EX-008](EX-008-All-in-One-versus-Professional-BU-Lab.md).

The lab uses the native structural plane as the authority for declared comparisons, the computational plane as an optional localization accelerator, and the perspective control plane to govern compatibility. No vector proximity is treated as independent evidence. CDE governs candidate changes; Two-Ways CCC motivates checking supporting and opposing evidence. The simplified checks below are not a full implementation of either framework.

## 3. Synthetic professional populations

BU A specializes in functional substitution; BU B specializes in maintenance planning. Both have a small shared functional CCC contract, `functional-v1`, over synthetic UTN identifiers. Their other professional knowledge remains local. The shared contract defines a normalized symmetric dissimilarity in [0,1], not a certified metric. No triangle inequality is assumed.

Each unit has one protected local relationship and one unresolved task. An independent synthetic oracle supplies reference distances for the shared contract. This oracle is separate from the guest payload and represents a controlled test fixture, not real-world evidence.

| Pair | Reference distance | Initial A | Initial B | Role |
|---|---:|---:|---:|---|
| Q–A | 0.10 | 0.10 | unknown | A protected relationship |
| R–B | 0.20 | unknown | 0.20 | B protected relationship |
| Q–X | 0.15 | unknown | 0.15 | A learning demand |
| R–Y | 0.25 | 0.25 | unknown | B learning demand |
| Q–Z | 0.90 | unknown | unknown | Negative-transfer control |

Unknown is not zero, infinity, or evidence of absence. All identifiers are already aligned for this fixture. Real UTN resolution remains a separate compatibility gate.

## 4. Transfer payload and authority

A payload is a versioned candidate observation, not a command to overwrite the base. A production payload should include source BU and version, UTN pair, CCC and perspective identifiers, pre-fold evidence references, folded distance, uncertainty, provenance roots, and permitted scope. Method payloads additionally require input/output contracts and independent task tests.

This experiment implements only observation payloads. The broader protocol permits UTN, CCC, evidence, neighborhood, closure, perspective, residual and method distillation. The receiver owns commit authority, but its existing beliefs are not automatically correct. A genuine correction to protected knowledge requires a separately authorized structural revision rather than a silent overwrite.

## 5. Active calling and learning demand

Define a task-specific unresolved set $U_b$ for base $b$. A demand is a typed request for an observation that can reduce an unresolved task residual. In this fixture, a missing required observation is the residual signal; it is not a numerical encoding error.

A simple calling score is

$$s(g,p)=\frac{\widehat{\Delta U}(g,p)}{\widehat C(g,p)}.$$

The numerator estimates independently validated task gain, and the denominator estimates acquisition and qualification cost. Both estimates must be learned or calibrated in a real system. Here, the guest inventory is explicitly provided and each delivered payload costs one unit. Inventory discovery is assumed free only for the toy accounting; production comparisons must charge for it.

The active caller requests only the missing task pair. It may receive no response, conflicting evidence, or an incompatible observation. Such outcomes remain explicit residuals rather than fabricated answers.

## 6. Experiment A — Passive versus active transfer

Use identical initial snapshots and a guest stream containing four payloads in order: incompatible perspective, false Q–Z observation, valid but irrelevant R–B observation, and valid Q–X observation. The passive baseline processes the stream in arrival order. The active strategy requests Q–X using the known inventory.

With a budget of two delivered payloads, passive transfer does not resolve A's demand, while active transfer can resolve it with one delivery. With an unrestricted four-payload budget, passive transfer also resolves the demand. This illustrates the possible value of routing under a deliberately unfavorable stream order, not an unbiased estimate of active superiority. Randomized order, routing mistakes, missing inventories and discovery costs must be tested later.

## 7. Experiment B — Bidirectional distillation

Starting from independent snapshots, A calls B for Q–X and B calls A for R–Y. Each observation is independently verified and committed to its receiver. The original source retains its observation. Neither unit imports the entire other registry.

Define task coverage as the fraction of required pairs whose committed values agree with the independent reference within tolerance. Initially, combined coverage is 0/2. After A receives Q–X, coverage is 1/2; after B receives R–Y, it is 2/2. Both protected local observations must remain unchanged.

Bidirectionality is an exchange of roles, not a requirement for equal traffic or simultaneous transactions. A later round may be asymmetric or may produce no qualified gain. The system should stop calling when expected gain no longer justifies cost.

## 8. Experiment C — Adversarial and incompatible guests

The receiver must distinguish the following outcomes:

| Payload | Expected disposition | Reason |
|---|---|---|
| Q–X = 0.15, compatible | ACCEPT | Independently verified demand |
| Q–Z = 0.10 | REJECT | Independent reference is 0.90 |
| Q–A = 0.70 | REJECT | Protected relation and reference conflict |
| Q–X under geographic-v1 | BRANCH | Different comparison meaning; retain separately |
| Q–X with receiver's own evidence root | DEFER | No independent corroboration from the echo |
| Unknown reference pair | DEFER | Qualification evidence unavailable |
| Valid duplicate | NO_CHANGE | No additional task gain |

BRANCH in this lab is a disposition recommendation, not an executed creation of a new perspective. DEFER does not imply falsehood. An echoed evidence root may still be useful for retrieval but cannot count as a new independent confirmation. A guest may also provide a genuinely novel opposing observation; the base should preserve it for investigation even when assimilation is refused.

## 9. Preservation and assimilation gates

Let $K_b$ denote the committed native registry, $P_b$ its protected subset, and $T_b$ its required tasks. A candidate $K'_b$ is admissible only if the declared compatibility and independent evidence gates pass, and

$$K'_b|_{P_b}=K_b|_{P_b},\qquad coverage(K'_b,T_b)\ge coverage(K_b,T_b).$$

The equality is a strict fixture-specific policy. Production systems may allow independently justified corrections under separate revision authority. Candidate validation must precede commit. A validated observation is not yet a validated method or proof of durable learning: assimilation requires subsequent local task execution without relying on the guest response.

For this lab, assimilation is demonstrated only as local retrieval of the accepted observation after the guest is disconnected. It does not demonstrate generalization, autonomous learning, or method transfer.

## 10. Executable reference experiment

Save the following as `ex009.py` and run with Python 3.10 or later. No third-party packages are required. The code uses in-memory snapshots, an exact synthetic reference, and a declared payload cost model.

```python
from dataclasses import dataclass
from copy import deepcopy
from math import isclose, isfinite

REF = {'Q-A': .10, 'R-B': .20, 'Q-X': .15,
       'R-Y': .25, 'Q-Z': .90}
CONTRACT = 'functional-v1'

@dataclass(frozen=True)
class Payload:
    pair: str
    value: float
    root: str
    contract: str = CONTRACT

@dataclass
class BU:
    name: str
    data: dict
    protected: dict
    demand: str
    roots: set
    version: int = 0

    def coverage(self):
        return int(self.demand in self.data and
                   isclose(self.data[self.demand], REF[self.demand],
                           abs_tol=1e-9))

    def receive(self, p):
        if p.contract != CONTRACT:
            return 'BRANCH'
        if not isfinite(p.value) or not 0 <= p.value <= 1:
            return 'REJECT'
        if p.root in self.roots:
            return 'DEFER'
        if p.pair not in REF:
            return 'DEFER'
        if not isclose(p.value, REF[p.pair], abs_tol=1e-9):
            return 'REJECT'
        if p.pair in self.data and isclose(self.data[p.pair], p.value,
                                           abs_tol=1e-9):
            return 'NO_CHANGE'
        candidate = deepcopy(self)
        candidate.data[p.pair] = p.value
        if any(candidate.data.get(k) != v
               for k, v in self.protected.items()):
            return 'REJECT'
        if candidate.coverage() < self.coverage():
            return 'REJECT'
        self.data = candidate.data
        self.roots.add(p.root)
        self.version += 1
        return 'ACCEPT'


def initial():
    return (BU('A', {'Q-A': .10, 'R-Y': .25}, {'Q-A': .10},
               'Q-X', {'a-local', 'a-y'}),
            BU('B', {'R-B': .20, 'Q-X': .15}, {'R-B': .20},
               'R-Y', {'b-local', 'b-x'}))


def stream():
    return [Payload('Q-X', .15, 'geo', 'geographic-v1'),
            Payload('Q-Z', .10, 'bad-z'),
            Payload('R-B', .20, 'b-local'),
            Payload('Q-X', .15, 'b-x')]


def passive(base, budget):
    deliveries = stream()[:budget]
    return [base.receive(p) for p in deliveries], len(deliveries)


def active(base, inventory):
    if base.coverage():
        return 'NO_DEMAND', 0
    p = next((p for p in inventory if p.pair == base.demand
              and p.contract == CONTRACT), None)
    return (base.receive(p), 1) if p else ('NO_RESPONSE', 0)


p, _ = initial()
assert passive(p, 2) == (['BRANCH', 'REJECT'], 2)
assert p.coverage() == 0 and p.version == 0
full, _ = initial()
assert passive(full, 4)[1] == 4 and full.coverage() == 1
act, _ = initial()
assert active(act, stream()) == ('ACCEPT', 1)
assert act.coverage() == 1
assert active(act, stream()) == ('NO_DEMAND', 0)
print('Passive budget 2: coverage 0/1, deliveries 2')
print('Passive budget 4: coverage 1/1, deliveries 4')
print('Active: coverage 1/1, deliveries 1')

a, b = initial()
assert a.coverage() + b.coverage() == 0
assert active(a, [Payload('Q-X', b.data['Q-X'], 'b-x')]) == ('ACCEPT', 1)
assert a.coverage() + b.coverage() == 1
assert active(b, [Payload('R-Y', a.data['R-Y'], 'a-y')]) == ('ACCEPT', 1)
assert a.coverage() + b.coverage() == 2
assert a.data['Q-A'] == .10 and b.data['R-B'] == .20
assert 'Q-A' not in b.data and 'R-B' not in a.data
assert a.version == b.version == 1
print('Bidirectional coverage: 0/2 -> 1/2 -> 2/2')

snapshot = deepcopy(a)
controls = [
    (Payload('Q-Z', .10, 'bad-z'), 'REJECT'),
    (Payload('Q-A', .70, 'bad-a'), 'REJECT'),
    (Payload('Q-X', .15, 'geo', 'geographic-v1'), 'BRANCH'),
    (Payload('Q-X', .15, 'a-local'), 'DEFER'),
    (Payload('Q-W', .30, 'unknown'), 'DEFER'),
    (Payload('Q-X', .15, 'independent-copy'), 'NO_CHANGE'),
    (Payload('Q-X', float('nan'), 'invalid'), 'REJECT'),
]
for payload, expected in controls:
    assert a.receive(payload) == expected
    assert a == snapshot
    print(payload.pair, expected)
assert active(initial()[0], []) == ('NO_RESPONSE', 0)
# Disconnect guest: local observation remains available.
del b
assert a.coverage() == 1
print('All embedded assertions passed.')
```

## 11. Results and interpretation

| Strategy | Required task coverage | Delivered payloads | Protected relations |
|---|---:|---:|---|
| Passive, budget 2 | 0/1 | 2 | Preserved |
| Passive, budget 4 | 1/1 | 4 | Preserved |
| Active A | 1/1 | 1 | Preserved |
| Bidirectional A and B | 2/2 | 2 | Preserved |

For the same single resolved demand, the active fixture uses 75% fewer delivered payloads than the full passive stream. This is a count, not a measured speedup or lifecycle cost reduction. The bidirectional row has two tasks and must not be compared directly to the one-task rows as a cost ratio.

The independent oracle is intentionally perfect and the active inventory intentionally informative. These assumptions isolate protocol behavior but make the experiment unsuitable as evidence of autonomous semantic discovery. The protected-conflict control is rejected by the oracle before the preservation gate; an isolated preservation-gate fault injection remains necessary.

## 12. Transaction, rollback and provenance requirements

A production transaction should bind the candidate to base and guest snapshot identifiers, verify evidence ancestry, record all gate results, and atomically switch the active manifest only after authorization. Rejected and deferred payloads should remain in an audit registry with their reasons. The toy code leaves committed state unchanged for rejected payloads but does not persist an audit registry.

Rollback should restore the affected manifest and revalidate dependent deltas while preserving independently qualified later intelligence. A guest withdrawal need not invalidate a locally verified observation unless the qualification depends on withdrawn evidence. Concurrent writes, stale snapshots, provenance cycles across multiple hops and replay of independent deltas require separate tests.

## 13. Acceptance tests

| ID | Requirement | Reference coverage |
|---|---|---|
| T01 | Independent initial registries | Executable |
| T02 | Missing demand not counted as success | Executable |
| T03 | Passive budget enforced | Executable |
| T04 | Active demand resolved | Executable |
| T05 | Bidirectional role exchange | Executable |
| T06 | Protected values retained | Executable |
| T07 | No full registry merge | Executable |
| T08 | False payload rejected | Executable |
| T09 | Incompatible perspective disposition | Executable |
| T10 | Direct evidence-root echo deferred | Executable |
| T11 | Missing independent reference deferred | Executable |
| T12 | Duplicate does not change committed state | Executable |
| T13 | Invalid numerical payload rejected | Executable |
| T14 | No-response residual retained | Executable |
| T15 | Local retrieval after guest disconnect | Executable |
| T16 | Isolated preservation-gate failure | Pending |
| T17 | Persistent atomic commit and stale-version rejection | Pending |
| T18 | Multi-hop provenance cycle detection | Pending |
| T19 | Dependency-aware rollback and replay | Pending |
| T20 | Independent method generalization test | Pending |

## 14. Falsification and next experiments

Compare passive, randomized, active and bidirectional policies under equal total budgets. Randomize stream order, guest reliability, inventory accuracy, overlap and demand frequency. Charge routing, verification, storage, communication, update and rollback costs. Report coverage, false acceptance, protected-task regression, independent evidence gain and cost per validated gain. Use held-out tasks and independently constructed references rather than guest agreement as ground truth.

The active hypothesis is weakened if routing overhead consistently exceeds saved acquisition costs or active selection misses important unexpected evidence. The bidirectional hypothesis is weakened if cross-population exchange increases negative transfer, reduces specialist diversity, or fails to outperform independent learning at matched resources. Include a passive exploration budget to discover residuals that the current base cannot articulate. Report negative results rather than tuning away failures.

## 15. Relay and conclusion

The next lab, [EX-010](EX-010-Incremental-Encoding-and-Long-Tail-Branching-Lab.md), extends the accepted-delta mechanism into incremental encoding, preservation gates and long-tail branching. Future relay work should test guest method payloads, independent assimilation qualification, adaptive calling policies, multi-population provenance and local versus global reconstruction.

The intended ecology is not a collection of permanently isolated specialists, nor a single compulsory merged intelligence. It is a population of independently accountable units whose roles, bridges and transfer strategies may evolve with evidence.

> Call according to residuals. Verify independently. Distill selectively. Assimilate locally. Preserve diversity.
