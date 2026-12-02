# EXT-006 — Assimilation Intelligence and Collective Learning

**Series:** Metric Space CCC Words Encoding and Applications (MSCWEA)  
**Authors:** Sizhe Tan & GPT-Obot  
**Release:** v0.1.0  
**Status:** Proposed research extension; synthetic demonstration; open validation  
**License:** Apache-2.0

## 1. Abstract

The ability to obtain intelligence from another system is distinct from the ability to incorporate that intelligence into one's own operational structure. This extension proposes Assimilation Intelligence as a research object: the capability to qualify, adapt, integrate, independently apply, preserve, and further evolve intelligence acquired from external sources. Collective Learning is then considered as an ecology of locally evolving intelligence populations connected by selective, evidence-governed transfers, rather than as the accumulation of all knowledge in a single representation. MSCWEA supplies computational localization, evidence-linked CCC observations, and residual-driven calling; Base–Guest Distillation supplies a transfer protocol; Constrained Delta Evolution (CDE) supplies a candidate governance mechanism. The proposed architecture is not an empirical claim that distributed learning is universally superior to centralized learning.

## 2. From acquisition to assimilation

An external answer can solve an immediate task without improving the recipient's persistent capability. A stored answer can improve retrieval without teaching a general method. A reusable procedure can improve independent execution without enabling independent method evolution. These distinctions matter when evaluating Growing Intelligence.

| Capability | Operational question |
|---|---|
| Localization | Can the Base find a relevant Guest? |
| Distillation | Can it extract a useful intelligence payload? |
| Qualification | Can it establish compatibility and evidence? |
| Assimilation | Can it incorporate the payload into a local capability? |
| Evolution | Can it detect limitations and improve that capability? |
| Relay | Can it transmit the qualified capability and its limitations to others? |

Assimilation is not a requirement for every useful interaction. A reliable external specialist may remain preferable to a costly local implementation. The Base must be able to distinguish dependence that is intentional from dependence that is mistaken for local learning.

![Base–Guest and bidirectional distillation](../figures/Fig-010-Base-Guest-and-Bidirectional-Distillation.png)

## 3. Assimilation Intelligence as a structural object

A candidate Assimilation Unit references an incoming payload, a local target structure, the intended capability, the applicable Perspective, an adaptation procedure, a validation plan, and a preservation policy. It also records source and root evidence identities, dependencies, scope, version, and explicit leftovers. This is an interface proposal, not a replacement for the existing Subject-SOS or MTU organization.

The object of learning can be a UTN definition, CCC observation, rule, method, Calling Path, Perspective, residual, or composition interface. Assimilation may change the local representation of a payload without changing the meaning of its qualified claim. If meaning changes, a new claim and qualification are required. Unknown relations must remain unknown rather than being filled by numerical convenience.

The Base retains commit authority over its own state. This authority does not imply epistemic superiority over the Guest. An unresolved contradiction can remain a Guest reference, an alternative Perspective, or a research residual rather than becoming a local fact.

## 4. Qualification and maturity

The following maturity labels apply to a declared capability and scope, not to an entire BU.

| Level | Required demonstration |
|---|---|
| A0 — Acquired | Payload and provenance are available; no independent capability is claimed. |
| A1 — Independent Execution | The Base executes the qualified operation without the original Guest. |
| A2 — Scoped Generalization | The Base succeeds on independently specified, held-out tasks within the declared scope. |
| A3 — Method Evolution | The Base localizes a failure and qualifies a useful method modification or replacement. |

A Guest-disabled test must disable the relevant remote dependency, including indirect calls. Local copies of approved artifacts are allowed and should be declared. A learned calling strategy may itself qualify at A1 while the underlying problem-solving capability remains external. A finite held-out test does not establish unrestricted generalization. A3 requires actual evidence of a successful evolution, not merely a design that permits evolution.

## 5. Assimilation as constrained Delta evolution

Let $B_v$ denote a versioned Base and $p$ a Guest payload. An adaptation operator proposes a Delta $\delta=A(B_v,p)$, producing candidate $B'=B_v\oplus\delta$. Commit requires independently qualified evidence, semantic compatibility, and all applicable hard preservation gates.

For a protected task $t$, let $L_t$ be a loss measured on a fixed evaluation contract. A candidate must satisfy both $L_t(B')\le b_t$ and $L_t(B')-L_t(B_v)\le\tau_t$, where the absolute budget and regression tolerance are established before evaluation. An improved aggregate score cannot compensate for a failed hard gate. Missing gate evidence is NOT_ASSESSED, not PASS.

Candidate outcomes include ACCEPT, ADAPT, PRESERVE_AS_GUEST, BRANCH, REJECT, and DEFER, consistent with SPEC-009. A qualified candidate commits against the exact evaluated baseline. A stale baseline requires requalification. Rollback should restore the affected capability and revalidate dependent changes without discarding later independent intelligence. The MVP may use an in-memory manifest; durable atomic transactions and concurrent conflict handling are separate implementation obligations.

## 6. Learning how to assimilate

Assimilation procedures themselves can become Method Learning Objects. A Base may learn that one Guest's vocabulary requires an explicit UTN adapter, that another Guest's methods require a domain restriction, or that a particular evidence type needs independent reproduction. These are candidate meta-methods, not permanent trust assignments to the Guest.

A residual-driven loop is proposed:

1. Detect a task, representation, or capability residual.
2. Form an explicit learning demand with scope and budget.
3. Localize and call candidate Guests using relevant computational planes.
4. Extract competing payloads and preserve their provenance.
5. Qualify adaptation candidates against native evidence and counterexamples.
6. Commit only qualified Deltas; test local execution and generalization.
7. Record assimilation failures and update the calling or adaptation method.
8. Relay qualified artifacts and explicit limitations.

Failure localization should distinguish a poor Guest selection, a wrong payload, an incompatible interface, an incorrect adaptation, inadequate evidence, and a failure of the local execution method. These failures imply different learning actions.

## 7. Collective Learning as a multi-population ecology

Consider a collection of independently versioned Professional BUs. Each has a native structural plane, one or more computational planes, and a Perspective control mechanism. Their intelligence inventories may overlap without sharing a coordinate system. A directed Relay edge denotes a possible transfer, not an assertion of equivalence or trust.

A BU can be a Base in one transaction and a Guest in another. Bidirectionality does not require equal payload volumes, synchronized releases, or immediate reciprocity. Local specialization can survive selective transfer. The ecology can also include human experts, traditional algorithms, LLMs, and independently maintained research repositories.

Collective Learning requires more than communication. At least one recipient must obtain a qualified capability improvement, or the collective must obtain a verified composition capability that no member could previously supply alone. These two outcomes should be measured separately. A distributed capability is not automatically an assimilated local capability.

![Professional BU ecology](../figures/Fig-008-All-in-One-versus-Professional-BU-Ecology.png)

## 8. Evidence lineage and circular learning

If A relays a claim to B, and B relays the same claim to C, C has not thereby obtained two independent confirmations. A later relay from C back to A must not increase confidence merely because it arrived through a different BU. Root evidence identities and derivation dependencies must survive transfer and adaptation.

A provenance DAG can represent derivations even when the communication network contains cycles. Repeated evidence roots are deduplicated for independence accounting. Distinct root identifiers alone do not establish statistical independence: shared instruments, datasets, assumptions, and upstream sources may create dependence. The production evidence policy must address those relationships explicitly.

Contradictory evidence must remain accessible. Two-Ways CCC provides a candidate organization for supporting and opposing evidence; neither majority voting nor repeated relay substitutes for native qualification. A new independent experiment may justify a confidence update, but only under a declared evidence policy.

## 9. Intelligence diversity and negative transfer

An assimilation policy that accepts every compatible payload can still damage a specialist through resource contention, inappropriate generalization, or Perspective dilution. Preservation must include critical native relationships, task performance, evidence resolution, and diversity commitments. A long-tail capability relative to one Base may be central to another population.

Three alternatives to full assimilation are particularly useful: keep a callable Guest reference; adapt only a qualified subset; or create a professional branch with a separate Perspective or representation. Global reconstruction remains a challenger when incremental adaptations accumulate unacceptable residuals. No strategy is universally preferred.

Diversity should be measured through distinct qualified capabilities, task-conditioned behavior, and preserved Perspectives rather than through raw vocabulary counts or coordinate differences. Redundant implementations may be valuable for fault tolerance or independent verification. Conversely, artificial diversity without useful capability is not a research success.

## 10. Evolutionary economy

A candidate objective is qualified capability gain divided by total lifecycle cost, provided all hard gates pass. Costs include discovery, calls, evidence acquisition, adaptation, validation, local execution, maintenance, indexing, and rollback. Repeated tasks may make assimilation economical; rare tasks may favor continued Guest calling.

For an illustrative fixed-cost model, external execution costs $c_g$ per task, local execution costs $c_l$, and assimilation costs $F$ once. If $c_g>c_l$, the local route becomes strictly cheaper after $k>F/(c_g-c_l)$ tasks. This excludes maintenance and uncertainty; a production policy must include them. Cost advantage alone does not establish capability equivalence.

Collective experiments should compare independent BUs, passive sharing, active distillation, local assimilation, and a capacity-matched centralized or conditioned-global challenger. Account for shared infrastructure and duplicated verification. Report local and collective gains, failure rates, preservation violations, and lifecycle costs separately.

## 11. Bottom-up synthetic laboratory

A small deterministic fixture illustrates method assimilation without a live LLM. A Guest proposes an exact interval-counting method and an unsafe shortcut. The Base has an independent enumeration oracle and a protected signed-sum capability. The method counts integers in an inclusive interval, with reversed intervals defined as empty. Training and held-out cases are manually specified. A second BU receives a qualified artifact, and a provenance echo is checked. This fixture demonstrates control flow, not autonomous method discovery.

```python
from dataclasses import dataclass
from math import floor

@dataclass(frozen=True)
class Payload:
    name: str
    roots: frozenset
    method: object

def oracle(lo, hi):
    return len(range(lo, hi + 1))

def exact(lo, hi):
    return max(0, hi - lo + 1)

def unsafe(lo, hi):
    return max(0, hi - lo)

train = [(1, 3), (4, 4), (5, 2)]
held = [(-4, -1), (-2, 2), (0, 0), (8, 3)]
protected = [-3, 1, 7]
base = {'sum': sum}
original = dict(base)

def qualify(payload, cases):
    return all(payload.method(a, b) == oracle(a, b) for a, b in cases)

good = Payload('inclusive_count', frozenset({'experiment-1'}), exact)
bad = Payload('unsafe_count', frozenset({'proposal-2'}), unsafe)
assert not qualify(bad, train)
assert qualify(good, train)
candidate = dict(base, count=good.method)
assert candidate['sum'](protected) == original['sum'](protected)
base = candidate
# No Guest object is required by the installed pure local function.
del good, bad
assert all(base['count'](a, b) == oracle(a, b) for a, b in held)
assert base['count'](4, 4) == 1
assert base['count'](5, 2) == 0
assert base['sum'](protected) == 5

# Relay lineage: repeated roots do not add independent root count.
roots_A = frozenset({'experiment-1'})
roots_B = roots_A
roots_C = roots_B
assert len(roots_A | roots_B | roots_C) == 1
new_root = frozenset({'experiment-2'})
assert len(roots_A | new_root) == 2  # distinct IDs, not proof of independence

# A separate recipient qualifies the same local artifact on its own cases.
recipient_cases = [(10, 12), (-5, -5)]
recipient = {'count': base['count']}
assert all(recipient['count'](a,b) == oracle(a,b) for a,b in recipient_cases)

# Roll back only the affected capability; preserve an independent addition.
base['maximum'] = max
base.pop('count')
assert 'count' not in base and base['sum'](protected) == 5
assert base['maximum'](protected) == 7

F, cg, cl = 12, 5, 2
first_cheaper = floor(F / (cg - cl)) + 1
assert first_cheaper == 5
assert F + 4 * cl == 4 * cg
assert F + 5 * cl < 5 * cg
print('Training qualification: exact accepted; shortcut rejected')
print('Guest-disabled held-out cases: 4/4')
print('Recipient independent cases: 2/2')
print('Repeated relay roots: 1; distinct root IDs after addition: 2')
print('Rollback: affected method removed; independent capability preserved')
print('First strictly cheaper task count:', first_cheaper)
```

Expected output is the six lines printed above. The oracle is deliberately simple and independent of the proposed formula. The fixture does not demonstrate that a real Guest discovered the method, that root evidence is statistically independent, or that the recipient can evolve the method. The protected sum test is a narrow regression check, not a complete preservation suite. The rollback is a dictionary operation, not a durable transaction. The cost units are illustrative, not measured runtime.

## 12. Candidate acceptance criteria

| ID | Criterion | Coverage in fixture |
|---|---|---|
| AC-01 | Reject a method failing native qualification | Demonstrated |
| AC-02 | Accept a method passing declared cases | Demonstrated |
| AC-03 | Preserve protected local operation | Demonstrated, narrow |
| AC-04 | Execute without original Guest | Demonstrated, pure local function |
| AC-05 | Pass held-out scoped cases | Demonstrated, finite |
| AC-06 | Recipient performs its own qualification | Demonstrated, finite |
| AC-07 | Deduplicate repeated root IDs | Demonstrated |
| AC-08 | Preserve independent addition during rollback | Demonstrated, in memory |
| AC-09 | Detect correlated evidence with different root IDs | Planned |
| AC-10 | Enforce semantic and Perspective compatibility | Planned |
| AC-11 | Qualify an independently evolved method | Planned |
| AC-12 | Handle concurrent version conflicts and durable rollback | Planned |
| AC-13 | Compare capacity-matched collective architectures | Planned |
| AC-14 | Measure total lifecycle costs and negative transfer | Planned |

A demonstrated criterion applies only to the fixture and is not production conformance. A release must retain negative results and explicitly identify unassessed gates.

## 13. Testable hypotheses and falsification

**H1 — Assimilation economy.** For recurring, stable task families, qualified local assimilation can reduce lifecycle cost relative to repeated Guest execution at matched task quality. Reject or restrict this hypothesis if adaptation, validation, and maintenance costs erase the advantage over the specified horizon.

**H2 — Selective collective growth.** Under matched resources and workloads, selective bidirectional assimilation can improve collective task coverage while preserving specialist performance. Counterevidence includes no coverage gain, unacceptable local regression, or a conditioned-global challenger that dominates both quality and cost.

**H3 — Residual-driven assimilation learning.** Explicit failure localization can improve subsequent adaptation selection relative to unguided retries. Test on held-out failure families; reject if the residual policy provides no reproducible improvement or causes systematic omissions.

**H4 — Provenance-aware learning.** Root-aware evidence accounting can reduce false confidence caused by repeated relay compared with message-count-based aggregation. Test on controlled dependency graphs, including distinct but correlated roots; root deduplication alone is not sufficient for this broader claim.

Pre-register workloads, budgets, preservation thresholds, evaluation splits, and stopping conditions. Separate exploratory tuning from confirmatory evaluation. Report uncertainty and failure cases, not only successful transfers.

## 14. MVP roadmap and Relay opportunities

MVP-0 implements the local fixture and an immutable payload manifest. MVP-1 adds two professional BUs, explicit learning demands, independent qualification, provenance lineage, and guest-disabled held-out evaluation. MVP-2 adds competing adaptation methods, negative transfer, alternative Perspectives, and a versioned rollback mechanism. MVP-3 compares centralized, federated, and hybrid ecologies using equal resource budgets and longitudinal workloads.

Research opportunities include assimilation-method encoding for fast localization; active versus exploratory distillation; recursive assimilation of BU composition methods; cross-population preservation contracts; independent evidence acquisition; and the conditions under which a local method should remain a remote service. A collective repository can publish qualified methods, rejected proposals, counterexamples, and reproducible validation artifacts as distinct Relay objects.

Related internal documents:

- [MSCWEA-012 — Base–Guest and Bidirectional Intelligence Distillation](../papers/MSCWEA-012-Base-Guest-and-Bidirectional-Intelligence-Distillation.md)
- [MSCWEA-014 — Multi-Population Intelligence Scaling and Evolution](../papers/MSCWEA-014-Multi-Population-Intelligence-Scaling-and-Evolution.md)
- [SPEC-009 — Base–Guest Distillation Protocol](../specs/SPEC-009-Base-Guest-Distillation-Protocol.md)
- [SPEC-010 — Incremental Encoding and Preservation Gates](../specs/SPEC-010-Incremental-Encoding-and-Preservation-Gates.md)
- [EX-009 — Active and Bidirectional Distillation Lab](../examples/EX-009-Active-and-Bidirectional-Distillation-Lab.md)
- [EXT-005 — LLM as Guest Intelligence and Method Distillation](EXT-005-LLM-as-Guest-Intelligence-and-Method-Distillation.md)

## 15. Conclusion

The proposed distinction between acquisition, distillation, assimilation, evolution, and relay provides a way to evaluate growing intelligence without conflating external access with internal learning. Collective Learning may support an ecology in which qualified intelligence flows across independently evolving populations, while native evidence, specialist capabilities, and meaningful disagreement remain preserved. MSCWEA offers a candidate computational infrastructure for locating and transferring such intelligence; the effectiveness of the complete ecology remains an open empirical question.

> Acquire selectively. Qualify independently. Assimilate locally. Evolve continuously. Relay with provenance. Preserve diversity.
