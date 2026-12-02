# EXT-001 — Humanistic Concepts and Logic as Digital Computing Objects

**Series:** Metric Space CCC Words Encoding and Applications (MSCWEA)  
**Authors:** Sizhe Tan & GPT-Obot  
**Release:** v0.1.0  
**Status:** Research extension; proposed architecture and open hypotheses  
**License:** Apache-2.0

## Abstract

Humanistic concepts are often expressed through language, historical interpretation, normative reasoning, and context-dependent comparison. Their meanings cannot generally be reduced to a universal numerical scale. Nevertheless, selected relationships among such concepts can be represented as explicit digital observations, evaluated through structural comparison, and organized into computational spaces. This extension proposes a pathway from language-mediated humanistic intelligence to evidence-linked digital structural intelligence using Universal Type and Name (UTN), CCC observations, Scoring Trees, perspective-governed folding, and Euclidean encoding. The central proposal is relational computability rather than total semantic quantification. Euclidean representations serve as computational instruments for discovery and localization; native structures retain the evidence, logical distinctions, disagreement, and authority necessary for interpretation. The extension identifies applications, failure modes, preservation requirements, and a falsifiable bottom-up research program. It does not claim to solve humanistic reasoning or establish universal numerical measures of human values.

## 1. Research motivation: a relational entry point

A familiar obstacle to digital treatment of humanistic intelligence is the question: what number should represent justice, dignity, freedom, responsibility, or trust? The question assumes that computation must begin with an absolute scalar representation of each concept. MSCWEA proposes a different entry point.

> We need not first determine how to digitize a humanistic concept in its entirety. We can begin by investigating how selected structural relationships between concepts can be digitized.

For example, a researcher may compare two definitions of responsibility with respect to agency, obligation, attribution, and remedy. Such comparisons may be partially operationalized even when neither definition admits a universal numerical value. The comparison is an object of research in its own right.

This approach is an instance of riding an available computational instrument while searching for a more adequate intelligence architecture. Existing numerical methods are useful without being treated as the final ontology of humanistic intelligence.

## 2. From language to structural computation

The proposed pathway is:

```text
Humanistic concepts, texts, and arguments
    -> UTN identity and contextual structural expression
    -> Native CCC observations and Scoring Trees
    -> Perspective-governed metric or relational space
    -> Evidence-linked Euclidean computational plane
    -> Localization, comparison, and candidate discovery
    -> Native verification, interpretation, and reversible evolution
```

![Native CCC to Euclidean Encoding](../figures/Fig-002-Native-CCC-to-Euclidean-Encoding.png)

Language is an expressive and communicative medium. Native structural expression provides inspectable comparison objects. Euclidean encoding provides an efficient computational representation for selected relationships. These are complementary functions, not interchangeable definitions of intelligence.

The return path matters as much as the forward path. A numerical neighborhood may initiate a question, but an answer requires examination of the original definitions, contexts, evidence, and reasoning. A coordinate alone cannot reconstruct those materials.

See [MSCWEA-003](../papers/MSCWEA-003-Evidence-Linked-Euclidean-Words-Encoding.md) and [SPEC-001](../specs/SPEC-001-UTN-CCC-Distance-Observation-Schema.md).

## 3. Humanistic concepts as UTN objects

A word is not necessarily a concept identity. The same word can express different concepts across languages, historical periods, disciplines, and communities. Different words can express related concepts without being interchangeable.

A candidate concept record should therefore retain a stable UTN identifier, labels and aliases, definition versions, source references, applicable contexts, granularity, and unresolved distinctions. These are proposed application fields, not a replacement for the existing UTN or Subject-SOS specifications.

A distinction must be maintained among a lexical label, a concept definition, an empirical claim about that concept, and a normative commitment. For instance, a description of how an institution uses the word fairness is not an endorsement of that institution's definition.

Concept identity alignment should be qualified independently of coordinate proximity. Translation, synonymy, analogy, and conceptual equivalence are distinct candidate relationships. An uncertain translation may be retained as an explicit relation rather than committed as an identity merge.

## 4. CCC observations and partial relational quantification

Let $u_i$ and $u_j$ be versioned concept objects and $p$ a qualified Perspective View. A comparison observation can be represented schematically as

$$
O_{ij}^{(p)}=(u_i,u_j,p,Z_{ij},F_p,d_{ij},E_{ij},V_{ij}).
$$

Here $Z_{ij}$ denotes the pre-folding comparison structure, $F_p$ the declared folding policy, $d_{ij}$ the resulting distance-like observation, $E_{ij}$ the evidence references, and $V_{ij}$ the version and provenance information. Actual implementation must conform to SPEC-001 rather than treating this shorthand as a normative schema.

For a simple declared comparison with aligned normalized components, one possible folding policy is

$$
d_{ij}=\sum_{k=1}^{m}w_k\delta_k(u_i,u_j),\qquad w_k\geq0,\quad\sum_k w_k=1.
$$

This is a candidate policy, not a universal humanistic distance. Missing components must not silently become zero. An observation may instead be incomplete, interval-valued, or withheld from encoding. Evidence confidence, uncertainty, and optimization weight must remain distinguishable.

The resulting relation may fail symmetry or triangle inequality. Only qualified metric observations should be called a metric space. Directional, signed, conditional, and nonmetric relations remain native objects even when a selected symmetric projection is encoded.

## 5. Bottom-up illustrative fixture: three notions of fairness

Consider three deliberately simplified, fictional concept definitions:

- E: equal allocation regardless of individual circumstances.
- N: allocation according to assessed need.
- C: allocation according to assessed contribution.

For illustration, define three attributes: equal-share emphasis, need emphasis, and contribution emphasis. Assign E=(1,0,0), N=(0,1,0), C=(0,0,1). These are stipulated toy definitions, not measurements of actual philosophical traditions.

Use weighted L1 distance with two candidate perspectives:

| Component | P1: equal-share/need emphasis | P2: equal-share/contribution emphasis |
|---|---:|---:|
| Equal-share | 0.4 | 0.4 |
| Need | 0.5 | 0.1 |
| Contribution | 0.1 | 0.5 |

| Pair | Pre-fold differences | P1 distance | P2 distance |
|---|---|---:|---:|
| E,N | (1,1,0) | 0.9 | 0.5 |
| E,C | (1,0,1) | 0.5 | 0.9 |
| N,C | (0,1,1) | 0.6 | 0.6 |

The nearest neighbor of E changes from C to N. This is a consequence of the declared comparison policy, not a discovery that one theory of fairness is morally preferable. Indeed, increasing the weight of an attribute makes differences on that attribute more consequential; it does not reward the concept that emphasizes it.

Both triangles satisfy the triangle inequality and admit exact two-dimensional Euclidean representations. With E=(0,0), N=(a,0), and C=(x,y), use

$$
x=\frac{a^2+b^2-c^2}{2a},\qquad y=\sqrt{b^2-x^2},
$$

where $a=d(E,N)$, $b=d(E,C)$, and $c=d(N,C)$. P1 yields approximately C=(0.388889,0.314270); P2 yields C=(0.700000,0.565685). The coordinates are not comparable across the two frames without an appropriate alignment and semantic contract.

A drilldown on E,N must recover the component differences, weights, definitions, and the fact that the data are stipulated. It must not infer the components from the scalar distance alone. The example demonstrates perspective dependence even with zero embedding distortion.

## 6. Humanistic logic is richer than distance

Distance is a useful comparison instrument, not a universal logical connective. Humanistic reasoning includes implication, negation, contradiction, analogy, causality, obligation, permission, exceptions, and interpretation.

For example, two propositions may share nearly identical vocabulary while one negates the other. An obligation may imply a conditional duty without implying its converse. A causal explanation may be asymmetric even when semantic similarity is symmetric. A normative prohibition cannot be inferred from geometric separation.

The native plane should preserve typed propositions and argument relations, including their scope, conditions, provenance, and counterarguments. Euclidean localization can retrieve potentially relevant propositions; a qualified logical or structural procedure must evaluate them.

Two-Ways CCC can organize supporting and opposing evidence for a candidate claim. Absence of supporting evidence is not automatically evidence of negation. A contradiction between sources may reflect different contexts or definitions and should not be collapsed before investigation.

## 7. Perspective governance and the right to disagree

![Perspective Control and Lifecycle](../figures/Fig-007-Perspective-Control-and-Lifecycle.png)

Every computational representation is a projection of both the object and the selected comparison perspective. Perspective governance is therefore indispensable for humanistic applications.

A Perspective View should declare its subject, purpose, object scope, comparison rules, evidence policy, folding policy, and version under the existing governance architecture. A researcher must be able to inspect which distinctions are emphasized, which are excluded, and which remain unresolved.

Cross-perspective differences are not automatically errors. A historical, legal, economic, or ethical perspective may legitimately emphasize different relations. A numerical average of incompatible views may erase rather than reconcile their differences.

Phase 0 Perspective Localization should select or propose views appropriate to a task. Competing views can remain active when the task is contested. Qualification is scope-specific and requires independent evidence; it is not a declaration of universal validity.

See [SPEC-006](../specs/SPEC-006-Perspective-View-Lifecycle-and-Rollback.md) and [EX-006](../examples/EX-006-Perspective-Selection-and-Rollback-Lab.md).

## 8. Euclidean encoding and explicit residuals

Given a compatible set of scalar observations, a computational plane may optimize weighted stress, maximum absolute distortion, or a constrained combination. For an observed pair,

$$
R_{ij}^{(p)}=d_{ij}^{(p)}-\|x_i^{(p)}-x_j^{(p)}\|.
$$

A positive residual indicates compression; a negative residual indicates stretching. Neither sign establishes conceptual equivalence or the need for a branch. Residuals may arise from limited dimensions, inconsistent observations, mixed contexts, or inadequacy of the chosen representation.

The distinction between folding loss and encoding loss is essential. A zero encoding residual says only that a scalar observation is faithfully represented. It does not establish that the folding retained all meaningful distinctions. If the pre-folding structure is multidimensional, preservation requires the structure itself, not merely a scalar residual.

Residual patterns can call for new evidence, revised alignment, alternative perspectives, or computational repair. Native definitions must not be changed merely to improve embedding fit.

## 9. Humanistic method computing

The proposed research program extends beyond representing concepts to representing methods of investigation. Candidate method objects include conceptual differentiation, historical contextualization, comparative interpretation, argument reconstruction, contradiction localization, and analogy transfer.

A method record should identify its prerequisites, calling path, evidence requirements, expected output, stopping conditions, and known failures. A successful method on one concept family is a candidate for transfer, not proof of validity in another family.

For example, a procedure for distinguishing legal responsibility from causal responsibility might suggest an investigation of moral responsibility. The transferred procedure must preserve differences in the applicable rules and sources. Its success can be assessed by whether it discovers independently qualified distinctions without introducing false equivalences.

This connects the extension to Method Evolution and Transfer (MET), DGML-IFL, and the broader SI method-learning research program. The connection is architectural and remains open to validation.

## 10. Language Scaling and LLM cooperation

The Language-Mediated Structural Intelligence (LMSI) research direction treats language as a potential universal intelligence intermediate representation. MSCWEA adds a computational route for selected relationships expressed through that medium.

An LLM may propose candidate UTN definitions, comparison dimensions, alignments, counterarguments, and methods. Native structural tools can record these proposals, identify inconsistencies, perform numerical localization, and call for independent verification. Qualified results can be returned to the language plane as explanations or structured learning material.

A candidate loop is Language -> Structure -> Computation -> Verified Structure -> Language. This is not a claim that LLM embeddings implement CCC or that explicit CCC captures all intelligence in an LLM. Both representations have distinct strengths and failure modes.

External LLM proposals should retain provenance and should not be counted as independent corroboration merely because they are repeated by multiple prompts or agents. The base intelligence must qualify any proposed structural Delta before assimilation.

Related research: [Language-Mediated Structural Intelligence](https://github.com/sizhet/Language-Mediated-Structural-Intelligence), [Method Evolution and Transfer](https://github.com/sizhet/Method-Evolution-and-Transfer), and [DGML-IFL](https://github.com/sizhet/Dynamic-Growing-Method-Learning-and-Iterative-Localization).

## 11. Candidate applications

| Application | Computational contribution | Required native safeguard |
|---|---|---|
| Concept genealogy | Retrieve historical neighbors and candidate branches | Dates, primary sources, contextual definitions |
| Comparative philosophy | Locate comparable argument structures | Preserve premises, objections, and incompatible commitments |
| Translation research | Suggest concept alignments | Bilingual contextual verification; no automatic identity merge |
| Legal research | Retrieve potentially relevant doctrines | Jurisdiction, authority, date, exceptions, expert review |
| Social and geopolitical research | Compare multi-closure relationships | Directionality, data provenance, perspective disclosure |
| Digital humanities | Explore large corpora and relational patterns | Source criticism, sampling limitations, interpretive review |
| Method learning | Retrieve transferable investigation procedures | Independent task validation and negative-transfer tests |

These are research opportunities, not claims of demonstrated deployment. Existing digital humanities, computational social science, knowledge graphs, argument mining, and metric learning already address overlapping problems. MSCWEA must establish any incremental contribution through controlled comparisons rather than asserting novelty from terminology.

## 12. Digital computation is not digital adjudication

The following boundaries are mandatory for this proposed application:

- Computable does not mean fully quantifiable.
- Comparable does not mean universally rankable.
- Encodable does not mean semantically equivalent.
- Folding does not authorize discarding evidence.
- Numerical optimization does not establish moral correctness.
- Decision support does not replace legitimate human judgment.

Humanistic concepts can concern persons, communities, rights, and unequal power. An encoding may inherit source bias, exclusion, or historical prejudice. Missing observations must not be interpreted as inferior value. No scalar representation should be used to assign human worth or automatically adjudicate rights.

Where applications affect people, appropriate consent, privacy, access control, contestability, and domain-specific review are necessary. A qualified research representation is not automatically qualified for high-stakes use.

## 13. Bottom-up MVP and evaluation

Begin with 20–50 versioned concept definitions from a bounded, documented corpus. Select two or three explicitly declared perspectives. Record a small set of independently reviewed pair observations, including disagreement and missing evidence. Construct separate computational planes and compare exhaustive native retrieval with Euclidean-assisted Two-Phases Localization.

Use a held-out set of concept pairs and investigation tasks. Freeze definitions and evaluation criteria before evaluating the encoding. Avoid using the same generated comparisons as both training evidence and independent ground truth. Include a lexical retrieval baseline, a conventional text embedding baseline, and a native structured comparison baseline. Equalize access to evidence and report build, annotation, query, and verification costs separately.

| Test | Expected observation or falsification condition |
|---|---|
| T01 Identity | Ambiguous labels remain distinct until qualified |
| T02 Traceability | Every displayed observed distance resolves to its native record |
| T03 Missingness | Unknown components never silently become zero |
| T04 Perspective | The stipulated fairness fixture reverses nearest-neighbor order |
| T05 Logical boundary | Negated propositions are not accepted as equivalent solely by proximity |
| T06 Recall | Candidate recall is measured against exhaustive qualified native search |
| T07 Preservation | Protected distinctions survive encoding updates |
| T08 Counterevidence | Opposing evidence remains independently inspectable |
| T09 Cost | Annotation and verification costs are included in comparison |
| T10 Negative transfer | Incompatible transferred methods are rejected or deferred |
| T11 Rollback | Prior qualified views can be restored without losing independent evidence |
| T12 Contestability | A reviewer can locate and challenge a disputed comparison policy |

These are proposed acceptance tests, not completed runtime tests. The fairness fixture is an analytic illustration. No real humanistic corpus, human-subject study, or comparative performance benchmark has been executed for this extension.

## 14. Open hypotheses and Relay opportunities

H1: Evidence-linked CCC encoding improves the traceability of concept retrieval relative to a vector-only baseline at comparable retrieval quality. H2: Perspective-conditioned encoding preserves task-relevant distinctions better than an unconditioned representation under specified resource budgets. H3: Encoding residuals enrich the yield of independently qualified conceptual investigations relative to random or native-profile-only calling at equal cost. H4: Explicit method records improve transfer of investigation procedures across concept families without unacceptable negative transfer.

Each hypothesis can fail. Annotation overhead may exceed retrieval savings; native comparisons may be too inconsistent for useful encoding; lexical or conventional embedding baselines may perform equally well; residuals may primarily identify computational artifacts. These outcomes should be retained as negative results, not hidden by changing the evaluation criteria.

Relay opportunities include multilingual concept identity, uncertainty-aware folding, argument graph integration, cross-perspective disagreement localization, historical concept drift, and independent professional BUs for specialized humanistic domains. The latter can cooperate through qualified bridges and selective distillation without imposing a universal perspective.

See [EXT-002](EXT-002-Geopolitical-and-Multi-Closure-Structural-Intelligence.md), [EXT-003](EXT-003-Non-Euclidean-Directional-and-Multi-Plane-Encoding.md), and [MVP validation roadmap](../research/MVP-VALIDATION-ROADMAP.md).

## 15. Conclusion

MSCWEA offers a proposed route for bringing selected humanistic relationships into digital computation without requiring the complete numerical reduction of humanistic meaning. Its potential contribution lies in the cooperation of language, native structural expression, perspective-governed numerical encoding, evidence resolution, and reversible learning.

The research ambition is not to replace humanistic interpretation with numbers, but to make selected structures more accessible to computational investigation while preserving the distinctions that make interpretation meaningful.

> Encode relationships for computation. Preserve meanings for understanding. Keep disagreement visible. Let evidence govern evolution.
