# IRIS1414 — Scientific positioning and testable originality

[Home](../README.en.md) · [Research portfolio](README.en.md) · [Version française](scientific-positioning.fr.md)

*Comparative literature note — 2 January 2027. Independent research led by Melvin Michiels, with AI assistance in synthesis, implementation and auditing.*

## Central research question

**Can a system learn to select, confront, verify, reuse and revise its reasoning methods without necessarily invoking a language model?**

IRIS1414 explores this through local reasoning, mathematical engines, complex-system observation and conditional exchange. Its philosophical principles include critical inquiry, multiple perspectives, retrograde confrontation and revision in light of evidence. See [philosophy](philosophy.md) and [methodology](methodology.md).

This is a non-exhaustive functional comparison, not evidence of intellectual priority, direct historical influence, equivalence or general superiority.

## 1. Selected scientific milestones (1979–2025)

| Year | Reference | Established research direction | IRIS1414 comparison |
|---|---|---|---|
| 1979 | [Doyle — A Truth Maintenance System][tms] | Record justifications and revise beliefs under contradiction | Revisable memory, dependencies and provenance |
| 1987 | [Laird, Newell, Rosenbloom — SOAR][soar] | Cognitive architecture and learning | Local orchestration and strategic learning |
| 1991 | [Russell, Wefald — Principles of Metareasoning][meta] | Select computations by utility and cost | MERA, engine selection, budgets and stopping |
| 1994 | [Epstein — FORR][forr] | Learn from collaborating, potentially disagreeing heuristics | Multiple perspectives and strategy confrontation |
| 2000 | [Tashman — Out-of-sample tests of forecasting accuracy][tashman] | Temporal out-of-sample evaluation and rolling origins | Journal Infini and sealed forecasts |
| 2006–2008 | [Solar-Lezama et al. — CEGIS][cegis] | Synthesis guided by counterexamples from a checker | Exploration, falsification and adaptation in MathLab |
| 2008 | [Xu et al. — SATzilla][sat] | Per-instance SAT solver selection | MERA and selection among direct, affine and hybrid methods |
| 2023 | [Gao et al. — PAL][pal] | Language model produces programs, external interpreter computes | Separation of language and computation |
| 2023 | [Chen, Zaharia, Zou — FrugalGPT][frugal] | LLM cascades balancing quality and cost | Computational frugality and conditional LLM calls |
| 2024 | [Trinh et al. — AlphaGeometry][alpha] | Neural model guides symbolic deduction | Interaction between representations and proofs |
| 2024 | [Lu et al. — The AI Scientist][scientist] | Experimental automation of research stages with LLMs | Deferred exploration and bounded research loop |
| 2025 | [Ong et al. — RouteLLM][route] | Routing between LLMs by cost and quality | Adaptive routing among heterogeneous engines |

The authors are not presumed to have directly inspired the project. Its own [documented history](history.md) is distinct.

## 2. From critical inquiry to executable mechanisms

```mermaid
flowchart TD
    P["Philosophy: confront assumptions and revise with evidence"] --> A["Understand request and preserve context"]
    A --> B["Select engines by utility, cost and scope"]
    B --> C["Explore hypotheses, negations and representations"]
    C --> D["Check proofs, tests or counterexamples"]
    D --> E{"Applicable and verified?"}
    E -->|Yes| F["Keep result, provenance and limits"]
    E -->|No| G["MERA: diagnose failure or limitation"]
    G --> H{"Budget and new approach?"}
    H -->|Yes| B
    H -->|No| I["Stop and record difficulty"]
    I -. "Authorized later resumption" .-> A
    F -. "Conditional reuse" .-> A
```

This diagram describes the target architecture, not a fully certified production implementation. A valid sub-result within a rejected hypothesis must be justified separately.

## 3. Potential differentiation and how to test it

| Related work | IRIS1414 design hypothesis | Discriminating experiment |
|---|---|---|
| Truth maintenance | Revise strategies as well as facts, recording cost and scope | Compare fact memory versus strategy memory on unseen tasks |
| FORR / cognitive architectures | Confront representations, necessary and sufficient conditions, and conditionally transfer across independent applications | Remove confrontation and introduce misleading transfers |
| Metareasoning / SATzilla | Select, compose and reuse heterogeneous local engines; retain unresolved tasks for later exploration | Compare fixed methods, oracle selection, adaptive portfolio and composition, including total cost |
| PAL / LLM-based systems | Local interpretation and routing may avoid LLM calls entirely on supported tasks | Compare coverage, exactness, abstention, LLM calls and end-to-end costs |
| AlphaGeometry / counterexample-guided synthesis | Use mathematical research failures to adapt strategies in other engines within bounded protocols | Held-out families, with and without failure memory |
| The AI Scientist | Deferred research under budget, stop and independent validation, without automatic promotion | Test interruption, persistence, refusal, regression and human intervention |
| Out-of-sample forecasting | Link dated hypothesis memory to strategy diagnostics and scientific cooperation | Sealed predictions and simple baselines on held-out periods |

Related systems may contain additional similar mechanisms. The table proposes hypotheses for testing, not exclusive claims about their limitations.

### A different orchestration emphasis

```mermaid
flowchart LR
    subgraph A["Example: LLM-centred orchestration"]
      U1["Request"] --> L1["LLM"]
      L1 --> O1["Tools / computation"]
      O1 --> L1
    end
    subgraph B["IRIS1414: local orchestration under study"]
      U2["Request"] --> R["Diagnosis and routing"]
      R --> M["Specialized engines"]
      R -. "Optional support" .-> L2["LLM"]
      M --> V["Validation"]
      V --> J["Revisable memory"]
      J -. "Adaptation" .-> R
    end
```

Many hybrid architectures already exist. The diagram illustrates a possible design emphasis, not a dichotomy between IRIS1414 and all existing AI.

## 4. A cross-domain question: when should knowledge be reused?

```mermaid
flowchart TD
    Q["Keep, reuse, revise or abandon?"]
    Q --> I["IRIS1414: reasoning strategies"]
    Q --> M["MathLab: invariants and representations"]
    Q --> O["OBSCURA: models and contexts"]
    Q --> E["ÆONLUCIRIS: simulated protection policies"]
    I --> V["Compare validity, cost, uncertainty and scope"]
    M --> V
    O --> V
    E --> V
    V --> R["Reuse, recompute, abstain or refute"]
```

This methodological convergence does not imply a single deployed application or fully operational bridges.

For instance, the Boolean clause x ∨ y accepts three assignments; its affine hull contains all four. The affine representation preserves a necessary condition, not a sufficient one: (0,0) refutes the reverse implication. This elementary mathematical example illustrates why conditional transfers require scope checks. [Mathematical details](xor-research.md).

## 5. Public experimental indications and open questions

| Experiment | Historical observation | Research question |
|---|---|---|
| V14 | 810 direct candidates, 418 with IRIS, 324 without failure memory; same error 0.505 | When does memory or diagnosis reduce rather than increase computation? |
| AB.8 | Mean squared error 1.529250 baseline; 0.493259 both classical and cooperative methods | When does cooperation exceed a simple comparator? |
| 70Q-OBSCURA | 105,000 → 42,000 group evaluations, MSE +0.96%; fixed and conditional selection equivalent | Does contextual adaptation add a benefit? |
| 51C67 | 72/72 reported checks; disjoint learning/test sets reported | Does strategy selection generalize out of distribution? |
| L17.5 | Two polynomial equations solved by composition/reuse without LLM calls; overall candidate validation negative | Is composition generalizable and safe under execution constraints? |
| S11 | 403/3,300 simulated schedules changed, net confidentiality unchanged | When does reactivation of older evidence help under changing regimes? |

These are bounded historical observations, not energy measurements or independent replications. See [evidence](evidence.md), [cooperation](ecosystem-cooperation.md), [autonomy](bounded-autonomy.md) and [public S11 JSON](aeonluciris/s11.json).

## 6. Proposed comparative research programme

- **H1 — Selection:** local adaptive routing can reduce total cost at comparable accuracy and coverage on unseen families.
- **H2 — Memory:** memory is useful depending on contextual stability, relevance and retrieval cost.
- **H3 — Confrontation:** counterexamples and scope checks can reduce silent transfer errors, at a potentially measurable overhead.
- **H4 — Bounded autonomy:** composition and deferred resumption can cover some previously unsupported tasks without LLM calls, within explicit validation, budget and stop conditions.

Use simple baselines, ablations, disjoint task families, an independent final test, complete cost measurements, failures, abstentions and redacted public traces. All hypotheses are falsifiable and none is universally established. See the [validation matrix in French](validations.fr.md).

## References

- Doyle, J. (1979). *A Truth Maintenance System*. Artificial Intelligence. [DOI][tms].
- Laird, J. E., Newell, A., Rosenbloom, P. S. (1987). *SOAR: An architecture for general intelligence*. Artificial Intelligence. [DOI][soar].
- Russell, S., Wefald, E. (1991). *Principles of metareasoning*. Artificial Intelligence. [DOI][meta].
- Epstein, S. L. (1994). *For the right reasons: The FORR architecture for learning in a skill domain*. Cognitive Science. [DOI][forr].
- Tashman, L. J. (2000). *Out-of-sample tests of forecasting accuracy: an analysis and review*. International Journal of Forecasting. [DOI][tashman].
- Solar-Lezama, A. et al. (2006–2008). Counterexample-guided inductive synthesis; [author's MIT course with original publication history][cegis].
- Xu, L., Hutter, F., Hoos, H. H., Leyton-Brown, K. (2008). *SATzilla: Portfolio-based Algorithm Selection for SAT*. JAIR 32, 565–606. [Paper][sat].
- Gao, L. et al. (2023). *PAL: Program-aided Language Models*. ICML. [PMLR][pal].
- Chen, L., Zaharia, M., Zou, J. (2023). *FrugalGPT: How to Use Large Language Models While Reducing Cost and Improving Performance*. [Preprint][frugal].
- Trinh, T. H. et al. (2024). *Solving olympiad geometry without human demonstrations*. Nature. [DOI][alpha].
- Lu, C. et al. (2024). *The AI Scientist: Towards Fully Automated Open-Ended Scientific Discovery*. [Preprint][scientist].
- Ong, I. et al. (2025). *RouteLLM: Learning to Route LLMs from Preference Data*. ICLR. [Paper][route].

[tms]: https://doi.org/10.1016/0004-3702(79)90008-0
[soar]: https://doi.org/10.1016/0004-3702(87)90050-6
[meta]: https://doi.org/10.1016/0004-3702(91)90015-C
[forr]: https://doi.org/10.1016/0364-0213(94)90017-5
[tashman]: https://doi.org/10.1016/S0169-2070(00)00065-0
[cegis]: https://people.csail.mit.edu/asolar/SynthesisCourse2020/Lecture10.htm
[sat]: https://s.aaai.org/Papers/JAIR/Vol32/JAIR-3214.pdf
[pal]: https://proceedings.mlr.press/v202/gao23f
[frugal]: https://arxiv.org/abs/2305.05176
[alpha]: https://doi.org/10.1038/s41586-023-06747-5
[scientist]: https://arxiv.org/abs/2408.06292
[route]: https://proceedings.iclr.cc/paper_files/paper/2025/hash/5503a7c69d48a2f86fc00b3dc09de686-Abstract-Conference.html
