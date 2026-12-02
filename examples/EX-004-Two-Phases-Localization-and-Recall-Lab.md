# EX-004 — Two-Phases Localization and Recall Lab

**Series:** Metric Space CCC Words Encoding and Applications (MSCWEA)  
**Authors:** Sizhe Tan & GPT-Obot  
**Release:** v0.1.0  
**Status:** Bottom-up synthetic experiment; partial executable validation  
**License:** Apache-2.0

## 1. Purpose

This laboratory tests whether a Euclidean computational plane can reduce native CCC evaluation work without sacrificing the ability to discover the correct native relationships. It separates candidate generation from final judgment, and distinguishes a mathematically qualified exclusion from a heuristic omission.

The primary question is not whether vector search is fast in isolation. It is whether the complete localization process preserves qualified intelligence at an acceptable lifecycle cost.

Read [MSCWEA-006](../papers/MSCWEA-006-Euclidean-Assisted-Two-Phases-Localization.md), [SPEC-002](../specs/SPEC-002-Euclidean-Encoding-and-Distortion-Contract.md), and [SPEC-004](../specs/SPEC-004-Two-Phases-Localization-Contract.md) before extending this experiment.

![Euclidean-assisted two-phases localization](../figures/Fig-004-Euclidean-Assisted-Two-Phases-Localization.png)

*Conceptual architecture; not a measured performance diagram.*

## 2. Experimental scope and controls

Use one query UTN Q, twelve candidate UTNs, one fixed Perspective, one CCC definition, and one immutable observation snapshot. Smaller distances mean closer relationships. All values use the same dimensionless scale. The computational plane is one-dimensional, with Q at zero and candidate coordinates given below. Native distances are synthetic oracle values, not measurements of real concepts.

Phase 0 is fixed manually. Phase 1 computes vector distances and selects candidates. Phase 2 calls the native oracle for selected candidates only. The exhaustive baseline calls the oracle for every candidate. The evaluator may access the full oracle to calculate recall, but the search policy must not inspect uncalled native values.

The fixture is intentionally small and adversarial. It is not an embedding-training benchmark or evidence that a particular real-world CCC admits a certified distortion bound.

## 3. Input fixture

| UTN | Coordinate / vector distance | Native distance | Signed residual (native minus vector) |
|---|---:|---:|---:|
| W01 | 0.10 | 0.24 | +0.14 |
| W02 | 0.20 | 0.22 | +0.02 |
| W03 | 0.30 | 0.12 | -0.18 |
| W04 | 0.40 | 0.20 | -0.20 |
| W05 | 0.55 | 0.48 | -0.07 |
| W06 | 0.70 | 0.72 | +0.02 |
| W07 | 0.85 | 0.80 | -0.05 |
| W08 | 1.00 | 1.05 | +0.05 |
| W09 | 1.15 | 1.10 | -0.05 |
| W10 | 1.30 | 1.35 | +0.05 |
| W11 | 1.45 | 1.40 | -0.05 |
| W12 | 1.60 | 1.62 | +0.02 |

Use threshold T = 0.20 inclusive and K = 2. Stable ties are resolved by UTN ID.

Each observation should ultimately resolve to its SPEC-001 observation ID, version, comparison context, pre-folding structure and evidence. This lab uses an in-memory oracle as a minimal substitute; it does not implement the full evidence registry.

## 4. Exhaustive native baseline

Let $U$ denote the declared candidate universe, $D_i$ the native distance, and $\widehat D_i$ the vector distance. The native threshold answer is

$$A_T=\{i\in U:D_i\le T\}.$$

The native top-K answer is the first K objects ordered by $(D_i,\mathrm{UTN}_i)$. Both tasks return W03 and W04 in this fixture. The exhaustive baseline performs twelve native evaluations and is the reference for correctness, not necessarily the preferred production algorithm.

## 5. Fixed vector Top-K challenger

Select the K smallest vector distances and verify only those candidates. Here Phase 1 selects W01 and W02. Neither is a true native top-two result. Re-ranking cannot recover W03 or W04 because they were never called.

This is a deliberately constructed failure case: candidate recall is zero even though every vector distance is close to its native counterpart in absolute terms. A small absolute error can still reverse rankings when native distance margins are small.

A heuristic search may be useful under a budget, but MUST report partial coverage rather than claiming deterministic completeness.

## 6. Certified threshold exclusion

Assume an independently qualified bound $|D_i-\widehat D_i|\le\epsilon_i$ for each candidate in the current context and snapshot. Define

$$L_i=\max(0,\widehat D_i-\epsilon_i),\qquad U_i=\widehat D_i+\epsilon_i.$$

If $L_i>T$, the candidate cannot satisfy the native threshold. Conversely, every native threshold match must satisfy $L_i\le T$. Therefore the safe candidate set contains all native matches, provided the universe is covered and the bound is valid.

Use a uniform bound of 0.20 in this closed synthetic fixture. Its validity is checked exhaustively by the evaluator. This is an oracle-assisted fixture qualification, not a method for certifying unseen queries. W01–W04 survive; W05–W12 can be excluded. Native verification returns W03 and W04. Equality at the boundary is retained.

A vector radius search with radius $T+\epsilon$ is equivalent for a uniform bound and exact search. Approximate search requires independent coverage accounting.

## 7. Adaptive native Top-K

Visit candidates in increasing lower-bound order. Maintain the K best verified native results and their current worst distance $\tau$. Before K results exist, no candidate can be excluded by this rule. Once K results exist, stop only when every unvisited candidate has lower bound strictly greater than $\tau$.

Strict inequality preserves ties; an implementation may use a stronger tie-aware certificate only if it proves the ordering of tied IDs. With exact lower-bound ordering, the next lower bound certifies all remaining candidates. With ANN ordering it does not.

The fixture visits W01–W04 and returns W03 and W04. The native cutoff evolves from 0.24 to 0.22 to 0.20. This illustrates feedback from Phase 2 into Phase 1, rather than a one-shot pipeline.

## 8. Metrics and accounting

For a nonempty reference answer A and candidate set C, candidate recall is $|C\cap A|/|A|$. Candidate precision is $|C\cap A|/|C|$ for nonempty C. Final recall is computed separately on the returned result. For empty denominators report not applicable, not an invented perfect score. Exact top-K agreement requires the correct ordered list under the declared tie rule.

Record the universe size, candidate IDs, verified IDs, excluded IDs with certificates, unresolved IDs, native calls, vector calls, index costs and result qualification. A failed native call remains unresolved. A missing vector or bound cannot authorize exclusion; use native fallback or report partial coverage.

## 9. Executable Python reference

Python 3, standard library only. The following code is a minimal deterministic simulation. The native array is shared for compactness; search decisions use native values only for visited candidates. The initial bound assertion and final recall calculations belong to the evaluator, not the search policy.

```python
import math
x=[.10,.20,.30,.40,.55,.70,.85,1.0,1.15,1.30,1.45,1.60]
d=[.24,.22,.12,.20,.48,.72,.80,1.05,1.10,1.35,1.40,1.62]
e=.20
ids=list(range(len(x)))
assert all(abs(a-b)<=e+1e-12 for a,b in zip(x,d))
rank=lambda S: sorted(S,key=lambda i:(d[i],i))
L=lambda i:max(0,x[i]-e)
k=2; T=.20
truth=rank(ids)[:k]; threshold=[i for i in ids if d[i]<=T]
fixed=sorted(ids,key=lambda i:(x[i],i))[:k]
safe=[i for i in ids if L(i)<=T+1e-12]
verified=[i for i in safe if d[i]<=T]
seen=[]
for i in sorted(ids,key=lambda i:(L(i),i)):
    if len(seen)>=k and L(i)>d[rank(seen)[k-1]]+1e-12: break
    seen.append(i)
adaptive=rank(seen)[:k]
recall=lambda a,b:len(set(a)&set(b))/len(b) if b else None
assert truth==[2,3] and threshold==[2,3]
assert recall(fixed,truth)==0 and verified==threshold and adaptive==truth
assert len(safe)==4 and len(seen)==4
for name,c,result,target in [('exhaustive',ids,truth,truth),('fixed',fixed,rank(fixed),truth),('threshold',safe,verified,threshold),('adaptive',seen,adaptive,truth)]:
    print(name,len(c),recall(c,target),recall(result,target),result)
# Deliberately invalid bound: candidate 3 is wrongly excluded.
wrong=[i for i in ids if max(0,x[i]-.05)<=T+1e-12]
assert recall(wrong,threshold)==0
# Equality is not a safe exclusion, including ties in top-k.
assert max(0,.4-.2)<=T+1e-12
# Simulated ANN omission must be accounted for separately.
ann=[i for i in safe if i!=2]
assert recall(ann,threshold)==.5
print('All embedded assertions passed.')
```

## 10. Reference results

The embedded script was executed for this release artifact. All its assertions passed. IDs in the script output are zero-based; indices 2 and 3 correspond to W03 and W04.

| Policy | Native calls | Candidate recall | Final recall | Qualification within fixture |
|---|---:|---:|---:|---|
| Exhaustive native | 12 | 1.00 | 1.00 | Deterministic complete |
| Fixed vector Top-2 | 2 | 0.00 | 0.00 | Heuristic partial |
| Certified threshold | 4 | 1.00 | 1.00 | Deterministic complete |
| Adaptive native Top-2 | 4 | 1.00 | 1.00 | Deterministic complete |

The threshold and top-K tasks happen to share the same answer here, but are distinct contracts. The two qualified policies reduce native calls by eight, or 66.67%, compared with the exhaustive baseline. This is a call-count result, not a wall-clock speedup.

## 11. Negative controls and explicit leftovers

**Invalid bound:** replace 0.20 with 0.05 without qualification. Both true threshold matches are omitted. The script confirms zero candidate recall. Production MUST reject the unqualified bound rather than publish a complete result.

**ANN omission:** remove W03 from the otherwise safe candidate set. Recall falls to 0.5. The distance certificate does not certify ANN coverage. A complete result requires exact enumeration, a certified index, or a fallback that resolves the omitted region.

**Version drift:** change the native snapshot, Perspective or encoding version. The old certificate is invalid unless its scope explicitly covers the new state. Do not silently reuse it.

**Budget exhaustion:** stop after two native calls. Retain the unverified candidate IDs, the current cutoff and the reason for stopping. Do not label them safely excluded.

## 12. Lifecycle economics

A simplified cost model is

$$C_{native}=N c_n,\qquad C_{two}=N c_v+K_v c_n+C_o,$$

where $K_v$ is the actual number verified, $c_v$ the vector comparison cost, $c_n$ the native evaluation cost, and $C_o$ the amortized overhead of encoding, qualification, indexing, updates and coordination per query. Benefit requires $(N-K_v)c_n>Nc_v+C_o$.

For illustration only, let $c_n=100$, $c_v=1$, $C_o=50$ cost units. The baseline costs 1200 and the qualified policy costs 462, a ratio of approximately 2.60. If overhead rises above 788 units, the qualified policy loses its cost advantage. These are hypothetical costs, not benchmark measurements. In practice measure cold and warm queries, update frequency, certificate acquisition, memory and tail latency. Include the cost of the exhaustive fixture qualification when evaluating a real certificate strategy.

## 13. Acceptance tests

| ID | Test | Expected outcome | Status |
|---|---|---|---|
| A01 | Exhaustive top-K | W03, W04 | Executed |
| A02 | Exhaustive threshold | W03, W04 | Executed |
| A03 | Fixed Top-K counterexample | Recall 0 | Executed |
| A04 | Closed fixture bound | All residual magnitudes <= 0.20 | Executed |
| A05 | Safe threshold candidates | Four candidates | Executed |
| A06 | Threshold result | Exact native agreement | Executed |
| A07 | Adaptive top-K | Exact native agreement | Executed |
| A08 | Adaptive call count | Four calls | Executed |
| A09 | Invalid bound negative control | Recall 0 | Executed |
| A10 | Inclusive boundary | Equality retained | Executed |
| A11 | Simulated ANN omission | Recall 0.5 | Executed |
| A12 | Unqualified bound publication | Reject complete claim | Planned |
| A13 | Stale version | Invalidate certificate | Planned |
| A14 | Missing vector or native value | Fallback or explicit leftover | Planned |
| A15 | Budget exhaustion | Partial result and unresolved IDs | Planned |
| A16 | Native ties at cutoff | Stable ordering; no unsafe exclusion | Planned |
| A17 | Evidence drilldown | Resolve exact observation version | Planned |
| A18 | Lifecycle benchmark | Include build, update and qualification costs | Planned |

Executed refers to the embedded fixture assertions or their directly printed results, not full SPEC-004 conformance.

## 14. Reproducibility and next experiments

Extract the Python block into `ex004.py` and run `python ex004.py`. No network, GPU or external package is required. Preserve the fixture, code revision, interpreter version and stdout in an experiment manifest. For a production extension, store observation IDs and certificate scopes alongside the candidate ledger; keep evaluation ground truth separate from search inputs.

Next, generate larger reproducible synthetic datasets with varying native rank margins, error distributions, sparse observations and query novelty. Compare exact vector search, ANN with oversampling, adaptive expansion and exhaustive native evaluation under matched budgets. Report recall versus native-call count and total cost. Use held-out queries to evaluate empirical bounds; do not relabel them deterministic certificates. Include cases where exhaustive search is cheaper or where no useful bound exists.

Falsification: any missed native answer under a claimed deterministic complete result invalidates the implementation or its assumptions. If total lifecycle cost is not lower at matched correctness, the economic hypothesis is not supported in that regime. Record negative results rather than discarding them.

## 15. Research relay and conclusion

A missed candidate is a potential learning signal: investigate whether the cause is an encoding residual, wrong Perspective, inadequate index coverage, stale qualification or an unsuitable candidate policy. Learn the selection and expansion method only through independently evaluated improvements. Native observations remain authoritative for the declared comparison context; neither the index nor the learned policy may overwrite them.

Related: [EX-001](EX-001-Small-CCC-Distance-Matrix-Encoding-Lab.md), [EX-002](EX-002-Minimax-Distortion-and-Evidence-Drilldown-Lab.md), [EX-003](EX-003-UTN-Merge-and-Branch-Investigation-Lab.md), [MVP roadmap](../research/MVP-VALIDATION-ROADMAP.md), and [negative results](../research/FALSIFICATION-AND-NEGATIVE-RESULTS.md).

> Localize rapidly. Preserve candidate recall. Verify natively. Account for every unresolved relationship.

The laboratory establishes a small executable mathematical control loop, not a general proof of acceleration or a complete runtime implementation.
