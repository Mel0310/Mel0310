# Research highlights / Résultats scientifiques marquants

Updated / Mise à jour : 2027-01-02.

[🇫🇷 Version française intégrale](research-highlights.fr.md)

This register summarizes historical experiments and mathematical work. Reported tests are not newly reproduced here; private archives and source code are not included. / Ce registre synthétise les expériences historiques et les travaux mathématiques. Les tests rapportés ne sont pas rejoués ici ; les archives et moteurs privés ne sont pas publiés.

## 1. From critical inquiry to executable reasoning / De l'esprit critique au raisonnement exécutable

The central question is whether a system can investigate both a proposition and its negation, identify necessary and sufficient conditions, compare representations, and retain validated methods rather than merely memorize answers.

| Historical stage | Reported observation |
|---|---|
| 23 | 42/42 contradictions detected |
| 26 | 84/84 certificates |
| 29A → 29B | Retrograde search: 0/3 → 3/3; corrected bidirectional search remained more expensive than direct search |
| 49C | 10,000 comparisons across 40 configurations |
| 51C65 | 48/48 stable metacognitive checks |
| 51C66 | 16/16 controls, 80/80 trials; verdicts invariant across five tested framings |
| 51C67 | 72/72 reported strategy-learning and confrontation checks; zero canonical overlap reported |

Example: the clause x ∨ y has three satisfying Boolean assignments. Its affine hull over F₂ contains four assignments. The implication from the clause to its affine hull holds, but the reverse fails at (0,0). A representation can therefore preserve a necessary condition while losing sufficiency.

La confrontation rétrograde n'est pas présumée supérieure : le moteur direct demeure une référence. Les mécanismes RBE, MPE, MEE, MERA et l'apprentissage stratégique doivent être évalués séparément de leur raccordement actuel.

## 2. Mathematics and transfer / Mathématiques et transfert

- **P versus NP:** affine residue classes, structural decomposition, SAT, Tseitin/parity experiments, and falsification of candidate invariants. See [Evidence](evidence.md) for the rank identity. The general problem remains open.
- **Collatz:** finite residue-class elimination, collision and descent experiments, and related sequences. A historical depth-20 result reports approximately 97.39% elimination in its tested classification; this is not a proof of convergence.
- **LeftToSolve:** historical work includes A262922, A182560, A351871 and A269304, formal verification and exploratory sequence analysis. Contribution and acceptance status must be checked against upstream records before claiming external validation.
- **Dec 27–28 results documented in recovered original outputs:** Collatz, 2,114 matching classes at depth 16, two falsified hypotheses, four valid compiled Lean certificates reused for depth-8 classes on Windows; A269304, 6/6 sub-results, five engines without Qwen and MCP cache retrieval of the statement. Direct LeftToSolve API access separately confirmed on Dec 28 morning. [Evidence, scope and limitations](evidence.md#nuit-du-27-au-28-décembre-2026--certificats-lean-et-lefttosolve).
- **Cycle 617:** historical verifier reports 960 task-instance answers, 300 disjoint base classes and regression/integrity checks against cycle 615. Transfer is conditional; solver-only baselines can be faster.
- **MathLab V0.20:** reported filter calls changed from 1,044 to 797 in number theory, 464 to 437 in graph theory, and 9 to 9 in SAT, without reported divergence in exclusions. No universal transfer advantage follows.

### Worked mathematical example / Exemple démontré

For every natural number n, 6 divides n(n²+k) if and only if k ≡ 5 (mod 6).

Necessity: set n=1, so 6 divides 1+k. Sufficiency: write n(n²+k) = (n−1)n(n+1) + (k+1)n. The product of three consecutive integers is divisible by 6, and the second term is divisible by 6 when k ≡ 5. For every excluded k, n=1 is a counterexample.

This elementary proof illustrates the methodology; it is not claimed as a novel mathematical theorem.

## 3. OBSCURA: negative results matter / Les résultats négatifs comptent

The SIE1 historical counter-audit reports recalculation of 72,576 forecast horizons and 864 series, with scores agreeing to approximately 10⁻¹⁵. These are synthetic worlds, not validated real-world predictions.

SME2 cross-links helped when their assumed directions were correct but could degrade results otherwise. Nominal 90% interval coverage was reported at 75% even with correct links and around 25–42% in other cases. A simple 40/30/30 score matched the more complex family-based SME score in the four tested worlds. The full SME2 source and its 55 tests were not available to the cited historical counter-audit.

Conclusion: retain independent engines, provenance, abstention and conditional exchange. Complexity must earn its place against simple baselines.

## 4. Cognitive architecture and resource use / Architecture cognitive et ressources

Historical development includes contextual language correction, E5/MiniLM semantic routing, typed grammar, persistent session context, strategic learning, external research with provenance, and conditional exchange among IRIS1414, MathLab and OBSCURA. Mistral was explored as an offline language-training aid rather than a required mathematical solver.

Reported language tests include 21/21 per application and 82/82 cross-system checks. These are bounded historical tests, not evidence that all capabilities remain connected in the current interface.

Resource research distinguishes exact reuse, adaptive selection, compression, and experimental fractal/synchronization-inspired mechanisms. Counts of calls, candidates and elapsed times are not measurements of electricity or carbon emissions.

## 5. Reproducibility roadmap / Feuille de route

1. Preserve the recovered Dec 27–28 original outputs and complete versioned protocols, manifests, Lean sources and compiled objects for independent replay.
2. Distinguish proof, finite computational observation, failed hypothesis and open question.
3. Re-run independent baselines and held-out tests; report failures and total costs.
4. Verify upstream contributions and third-party licenses.
5. Publish only reviewed, authorized artifacts; preserve private engines and sites.

Sources: historical IRIS1414 and MathLab development records dated December 2026, including the 29A–51C67 sequence, MathLab V0.20, Cycle 617 and the SIE1/SME2 counter-audit. Original private records are not redistributed. See also [methodology](methodology.md), [history](history.md), and [limitations](research-limitations.md).
