# EXT-005 — LLM as Guest Intelligence and Method Distillation

**Series:** Metric Space CCC Words Encoding and Applications (MSCWEA)  
**Authors:** Sizhe Tan & GPT-Obot  
**Release:** v0.1.0  
**Status:** Research extension; proposed architecture and synthetic conformance fixture; open validation  
**License:** Apache-2.0

## 1. Research motivation

Large language models (LLMs) exhibit substantial capabilities in language-mediated problem solving, analogy, code generation, classification, and method proposal. These capabilities motivate a research question: can a Structural Intelligence (SI) system selectively acquire reusable methods from an LLM without making the LLM a permanent dependency of every acquired capability?

MSCWEA approaches this question through Base–Guest Intelligence Distillation (BGID). A professional Brain Unit (BU) acts as the Base, while an LLM acts as a Guest supplying candidate intelligence. The Base retains responsibility for its native structures, evidence, qualification policy, and committed state. The Guest can be more capable than the Base in proposing a method; this does not confer authority to commit the method.

This extension connects MSCWEA with Language-Mediated Structural Intelligence (LMSI), Method Evolution and Transfer (MET), Dynamic and Growing Method Learning through Iterative Falsification and Localization (DGML-IFL), and the Calling-Path Intelligence research direction. It is a proposed integration, not a claim that these systems have already been implemented together.

![Base–Guest and bidirectional intelligence distillation](../figures/Fig-010-Base-Guest-and-Bidirectional-Distillation.png)

## 2. Distillation beyond parameter transfer

Conventional model distillation often trains a student model using teacher outputs, distributions, or representations. Structural method distillation instead targets explicit, independently executable or inspectable artifacts. These approaches are complementary rather than mutually exclusive.

| Distillation target | Candidate structural artifact | Qualification mechanism |
|---|---|---|
| Concept | UTN definition or candidate distinction | Identity and scope checks |
| Relation | CCC observation or comparison proposal | Native evidence and alignment |
| Rule | Conditional rule with exceptions | Counterexamples and constraint checks |
| Method | Typed procedure or executable operator | Independent task execution |
| Calling path | Ordered or branching method calls | Replay and intervention tests |
| Perspective | Candidate comparison policy | Scope and sensitivity evaluation |
| Residual | Counterexample or unexplained observation | Reproduction and localization |

A generated artifact is not automatically acquired intelligence. The distinction between proposal, qualification, commitment, and assimilation is central to this extension. A useful explanation can remain a Guest reference without becoming a native method.

## 3. Base and Guest roles

The Base maintains a versioned UTN registry, native CCC observations, applicable Perspective Views, Scoring Trees, method inventory, protected capabilities, and a residual registry. These are logical responsibilities; a minimal implementation may use ordinary local files and Python functions.

The Guest receives a bounded learning demand and returns candidate artifacts. It may act in four roles:

- Complementary: fill an identified capability gap.
- Adversarial: generate counterexamples or challenge an existing assumption.
- Alternative: propose a different representation, method, or perspective.
- Exploratory: identify a potentially valuable gap that the Base has not yet recognized.

Roles are scoped to a transaction. An LLM may serve as the Base in a different workflow, with SI supplying structured evidence as Guest. Neither role implies universal epistemic superiority. An LLM's self-reported confidence is not independent evidence of correctness.

## 4. Residual-driven active calling

A learning demand originates from a reproducible failure, missing method, excessive cost, insufficient recall, unexplained distortion, or unresolved evidence conflict. The Base localizes the demand before selecting a Guest. A candidate request includes:

```yaml
learning_demand:
  id: LD-001
  base_version: B-17
  task: exact threshold localization
  residual: excessive native comparison calls
  native_contract: symmetric metric with certified lower bounds
  required_output: candidate method and preconditions
  protected_capabilities: [complete_threshold_recall]
  budget: bounded
  evidence_policy: independent native verification
  allowed_actions: [propose, challenge, explain]
```

A possible calling policy ranks Guest and payload candidates by expected validated utility divided by expected lifecycle cost. Estimates must include uncertainty, failed calls, verification, integration, and maintenance. Hard preservation and security constraints are not tradeable for utility. Exploration receives a separately controlled budget so that a Base does not learn only what it already knows to request.

This is a concrete connection to Mountain Echo Search: deciding which intelligence to call, what to request, and when to stop is itself a learnable method.

## 5. Language as an intelligence transfer interface

LMSI treats language as a candidate universal intermediate representation for intelligence transfer. In this extension, natural language is the negotiation and explanation interface; typed structural artifacts are the execution and governance interface.

A proposed pipeline is:

```text
Native residual → Language-mediated learning demand
 → LLM candidate response → Typed structural proposal
 → Native qualification → Versioned method registry
 → Independent execution → New residuals
```

UTN identity resolution prevents accidental conflation of similarly named concepts. Artificial languages, schemas, and controlled vocabularies may improve the precision of requests and responses. The original language artifact should remain accessible alongside the parsed structure. Parsing failures, ambiguous names, and unrepresented constraints are explicit leftovers, not silent defaults.

Language Scaling is a research hypothesis about expanding useful language-mediated capabilities. It is not a guarantee that every new vocabulary or schema improves model performance.

## 6. Method transfer unit and Calling Path

A candidate Method Transfer Unit (MTU) should contain at least:

```yaml
method_candidate:
  id: MTU-001
  source: guest-response-reference
  input_contract: metric observations and certified bounds
  output_contract: verified threshold matches
  preconditions: [valid_bounds, stable_snapshot]
  steps: [localize_candidates, verify_natively, report_coverage]
  fallback: exhaustive_native_search
  known_failure_modes: [stale_bounds, missing_candidates]
  evidence_roots: []
  qualification_status: CANDIDATE
```

The schema is illustrative and does not replace the MET or Subject-SOS specifications. A Calling Path records relevant method invocations, dependencies, branching, and outcomes. It can become a learning object through replay, slicing, substitution, and counterfactual intervention.

A chain-of-thought-like explanation is not necessarily a faithful execution trace, nor is a successful trace automatically a general method. This proposal relies on observable artifacts and externally testable behavior, not access to private model reasoning. The Base may request a concise rationale, executable procedure, assumptions, and counterexamples instead.

## 7. Native qualification and adversarial testing

The qualification pipeline separates syntax, identity, semantic scope, executable behavior, evidence, and preservation. Candidate code must run only in an appropriately isolated environment with explicit permissions and resource limits. Guest text and code are untrusted inputs, including instructions embedded in retrieved documents.

A method is tested against independently specified expected outcomes, not merely another explanation from the same Guest. Multiple LLM responses may improve proposal diversity, but correlated models or repeated citations do not establish independent evidence. Provenance must identify common evidence roots.

Qualification includes positive fixtures, boundary cases, counterexamples, invalid inputs, and held-out tasks. A method that succeeds only on its proposal examples remains experimental. The Base may ACCEPT, ADAPT, PRESERVE_AS_GUEST, BRANCH, REJECT, or DEFER according to SPEC-009. A qualified artifact must still pass the current Base version's preservation gates before commitment.

## 8. Distillation versus assimilation

Distillation extracts a candidate useful artifact. Qualification establishes evidence for a scoped capability. Assimilation converts a qualified artifact into a locally usable capability. These are separate milestones.

A minimal assimilation test disables the Guest and executes the committed method on a held-out task using only the declared local dependencies. A stronger test varies task size, input distribution, and admissible context. A still stronger test verifies that the Base can diagnose failure and improve or replace the method without requiring the original Guest.

A stored prompt that always requires an LLM is a reusable calling method, not an independently assimilated native solver. Such a method may nevertheless be valuable; its dependency must be explicit. Local independence is a property of a specified capability, not a claim of general autonomy.

## 9. Worked example: exact threshold localization

Consider a Base BU that evaluates native distances from a query to every object. A Guest proposes filtering candidates using a computational distance estimate $\hat d_i$ and an error bound $\epsilon_i$. For a certified bound covering the current query and snapshot,

$$|d_i-\hat d_i|\leq\epsilon_i,$$

we obtain the lower bound

$$L_i=\max(0,\hat d_i-\epsilon_i).$$

For a threshold $\tau$, an object can be safely excluded if $L_i>\tau$. Remaining objects undergo native verification. Equality must not be excluded for an inclusive threshold. If the bound is missing, stale, or merely empirical, the exact method falls back to native evaluation for that object.

A competing Guest proposal excludes every object with $\hat d_i>\tau$. This is cheaper in some cases but unsafe. The Base must reject it when exact recall is protected.

The following deterministic fixture uses hand-authored stand-ins for Guest proposals. No live LLM is called. Distances and certified bounds are synthetic; the fixture verifies its bounds exhaustively before use. The production method cannot infer certification from this test.

```python
from dataclasses import dataclass
from math import isfinite

@dataclass(frozen=True)
class Row:
    name: str
    native: float
    estimate: float
    bound: float | None


def exhaustive(rows, threshold):
    return {r.name for r in rows if r.native <= threshold}, len(rows)


def unsafe(rows, threshold):
    candidates = [r for r in rows if r.estimate <= threshold]
    return exhaustive(candidates, threshold)


def bounded(rows, threshold, certified=True):
    candidates = []
    for r in rows:
        valid = (certified and r.bound is not None
                 and isfinite(r.bound) and r.bound >= 0
                 and isfinite(r.estimate))
        if not valid or max(0.0, r.estimate-r.bound) <= threshold:
            candidates.append(r)
    return exhaustive(candidates, threshold)


def fixture_certificate(rows):
    # Offline synthetic oracle; not part of online localization cost.
    return all(r.bound is not None and
               abs(r.native-r.estimate) <= r.bound + 1e-12
               for r in rows)


training = [Row('A', .25, .25, .25), Row('B', .5, .75, .25),
            Row('C', .75, .75, .25), Row('D', 1., 1., .25),
            Row('E', 1.5, 1.5, .25), Row('F', 2., 2., .25)]
heldout = [Row('G', .125, .375, .25), Row('H', .5, .75, .25),
           Row('I', .625, .625, .25), Row('J', 1.25, 1.25, .25),
           Row('K', 2., 2., .25)]
tau = .5
assert fixture_certificate(training)
assert fixture_certificate(heldout)
truth, n = exhaustive(training, tau)
wrong, w = unsafe(training, tau)
right, k = bounded(training, tau)
assert truth == {'A', 'B'}
assert wrong == {'A'}
assert right == truth
assert (n, w, k) == (6, 1, 3)

# A minimal versioned registry: reject unsafe candidate; commit safe one.
registry = {'version': 0, 'method': exhaustive}
assert wrong != truth
assert registry['version'] == 0
registry = {'version': 1, 'method': bounded}
# Guest is not needed by the committed local function.
answer, calls = registry['method'](heldout, tau)
assert answer == exhaustive(heldout, tau)[0] == {'G', 'H'}
assert calls == 3
assert bounded(heldout, tau, certified=False) == exhaustive(heldout, tau)
missing = [Row('M', .25, 10., None)]
assert bounded(missing, tau) == ({'M'}, 1)
print('Training exhaustive:', n, sorted(truth))
print('Training unsafe:', w, sorted(wrong))
print('Training bounded:', k, sorted(right))
print('Held-out bounded:', calls, sorted(answer))
print('All 12 assertions passed.')
```

The expected training results are six native calls for exhaustive search, one for unsafe filtering (50% recall), and three for certified filtering (100% recall). The held-out fixture requires three rather than five native calls with complete recall. Missing or unqualified bounds trigger fallback. These counts exclude certificate acquisition, index construction, Guest calling, and method qualification costs. They are not end-to-end speed measurements.

The fixture demonstrates the logic of proposal rejection and scoped local assimilation. It does not demonstrate automatic extraction of a method from LLM weights or natural-language output.

## 10. Evidence-linked method encoding

A method may itself become a UTN object and participate in CCC comparisons: input compatibility, output equivalence, constraint coverage, empirical cost, robustness, and failure profile. Its evidence-linked descriptor can be encoded in a computational plane to support fast method localization.

Method proximity is a calling signal, not a proof of substitutability. Two procedures with similar benchmark scores may have incompatible preconditions. Conversely, methods with different implementations may satisfy the same contract. Native verification and explicit leftovers remain essential.

This connects the extension to [recursive BU encoding](EXT-004-Recursive-BU-Encoding-and-Meta-Level-Localization.md) and [non-Euclidean representation selection](EXT-003-Non-Euclidean-Directional-and-Multi-Plane-Encoding.md). The same method may appear in multiple planes, with separate evidence and qualification scope.

## 11. Bidirectional intelligence flow

The Base can return structured counterexamples, verified method contracts, and residual reports to the LLM. The Guest may use these artifacts in the current context to improve its next proposal. This is bidirectional intelligence transfer at the interface level; it does not imply that the LLM's parameters or durable memory have changed.

A persistent improvement on the Guest side would require a separately specified mechanism, such as a versioned external method library, retrieval system, or authorized training pipeline, followed by independent evaluation. The Base should disclose only information necessary for the learning demand, respecting privacy, licensing, and confidentiality constraints.

A professional BU may also preserve alternative Guest methods as separate branches. Bidirectional flow does not require full merge or convergence to a single representation.

## 12. Evolution, cost, and rollback

The Base uses CDE-style transactions to propose, test, and commit method deltas. Each delta records the baseline version, dependencies, evidence, qualification scope, protected capabilities, and rollback target. A stale baseline requires requalification. Rollback of a method must not erase independently acquired evidence or unrelated later intelligence; dependent artifacts require explicit review.

A lifecycle evaluation should compare direct LLM calling, reusable prompt workflows, qualified local methods, and existing conventional algorithms under matched task and resource constraints. A useful economic measure is validated task utility divided by total lifecycle cost, with hard preservation gates applied first. For a fixed task, local assimilation may amortize an initial qualification cost over repeated calls; this advantage is conditional on method validity, frequency of reuse, and maintenance burden.

## 13. MVP roadmap and acceptance criteria

MVP-0 uses hand-authored Guest responses, typed method descriptors, deterministic fixtures, and a local registry. MVP-1 adds a live LLM adapter with bounded structured output and independent verification. MVP-2 adds multiple Guests, residual-driven calling, held-out evaluation, and versioned rollback. MVP-3 studies autonomous method slicing, cross-BU relay, and lifecycle economics.

| ID | Acceptance criterion | Current status |
|---|---|---|
| A01 | Synthetic native bounds checked independently | Fixture covered |
| A02 | Unsafe proposal loses recall and is rejected | Fixture covered |
| A03 | Certified candidate preserves exact recall | Fixture covered |
| A04 | Inclusive threshold boundary preserved | Fixture covered |
| A05 | Local method works on held-out fixture | Fixture covered |
| A06 | Missing bound triggers native fallback | Fixture covered |
| A07 | Uncertified snapshot triggers fallback | Fixture covered |
| A08 | Live LLM response parsed with explicit leftovers | Planned |
| A09 | Provenance deduplicates correlated evidence | Planned |
| A10 | Sandbox enforces execution permissions | Planned |
| A11 | Stale version cannot commit | Planned |
| A12 | Rollback preserves independent later deltas | Planned |
| A13 | Matched-budget active versus passive evaluation | Planned |
| A14 | Guest-disabled generalization across task families | Planned |

Fixture coverage is not production conformance. In particular, the simple registry is not an atomic persistent transaction implementation.

## 14. Testable hypotheses and falsification

H1 — Residual-driven Guest calling improves validated gain per lifecycle cost over passive proposal streams. Falsify by matched-budget trials showing no improvement or systematic loss of valuable exploratory discoveries.

H2 — Typed method distillation increases independent local task coverage compared with storing language explanations alone. Falsify if held-out execution gains disappear when the Guest is disabled or if equivalent conventional methods achieve the same gain at lower cost.

H3 — Independent qualification and preservation gates reduce negative transfer compared with unconditional acceptance. Measure both prevented failures and false rejection of useful methods; falsify if the gates provide no net reliability improvement under comparable constraints.

H4 — Evidence-linked method encoding improves method localization without unacceptable omission. Falsify if candidate recall, verification cost, or protected task performance fails predefined thresholds against exhaustive and conventional retrieval baselines.

These hypotheses require actual LLM experiments, held-out task families, multiple seeds where applicable, explicit resource budgets, and publication of negative results. The mathematical bound in Section 9 is established reasoning under its assumptions; the architectural and economic hypotheses remain open.

## 15. Conclusion and Relay invitation

LLMs offer a promising source of candidate method intelligence. SI offers a proposed route for making selected artifacts explicit, independently testable, reusable, and evolvable. The research opportunity is not to claim that all implicit LLM intelligence can be extracted, but to identify which capabilities can be transferred under which contracts, with what evidence and at what cost.

Priority Relay directions include method slicing from observable execution traces, controlled artificial languages for method proposals, independent counterexample generation, provenance-aware multi-Guest collaboration, and empirical comparison of local assimilation with continued LLM calling.

**Propose through language. Qualify through evidence. Assimilate through independent execution. Evolve through residuals.**

### Repository navigation

- [Base–Guest and bidirectional distillation](../papers/MSCWEA-012-Base-Guest-and-Bidirectional-Intelligence-Distillation.md)
- [Base–Guest distillation protocol](../specs/SPEC-009-Base-Guest-Distillation-Protocol.md)
- [Incremental encoding and preservation gates](../specs/SPEC-010-Incremental-Encoding-and-Preservation-Gates.md)
- [Active and bidirectional distillation lab](../examples/EX-009-Active-and-Bidirectional-Distillation-Lab.md)
- [Next extension: Assimilation Intelligence and Collective Learning](EXT-006-Assimilation-Intelligence-and-Collective-Learning.md)
