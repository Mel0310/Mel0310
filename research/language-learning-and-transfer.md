# IRIS1414 — Language learning and scientific transfer

[🇫🇷 Version française intégrale](language-learning-and-transfer.fr.md) · [English index](README.en.md)

Retrospective research note based on December 29–31 project discussions. All benchmark figures below are historical reported results, not independently replicated.

## Language learning
51C4.2: 7/11, approximately 4.2 ms. 51C5.1: 11/11 without Qwen. 51C69: IRIS 54/54 versus Qwen 37/54 on the reported benchmark; task distribution and comparison protocol require verification. EXP: assimilation 11/12, new domain 5/5, approximately 20 ms, zero LLM calls. These do not establish general language competence.
Target architecture: Mistral as optional language teacher; IRIS validates candidate knowledge; A/B representations, EXP, MiniLM/E5 and persistent memory support local execution. Exact teacher-training lineage is not established.
L15.2: 16 routing requests, initialization 3256.945 ms, total 3503.895 ms; complementary embedding behavior with shared errors. L15.5: 6/7 checks; automate-to-machine remained unresolved.

## Scientific transfer and OBSCURA
OBSCURA remains independent from Personal AI. Historical 70P-OBSCURA experiment reported 21,000 synthetic forecast horizons, 17 configurations, 3/3 Windows checks and 1.857 s. Partial selection traded reduced computation for approximately 0.96% reported error increase; metric definition requires verification.
SIE1 reported causal-origin change -7.5% and causal-diffusion change +39.8%; exact metrics and protocol must be recovered before interpretation. Negative results are retained. Synthetic forecasts do not establish real-world predictive accuracy.
R24.8 reported cache calls 22,393 to 928 (95.86% reduction), 12.75x reported speedup; verification flag remained false. Do not equate call counts with energy.

## Metacognition and reproducibility
MERA records successes, errors and limits. R62 reportedly contains 12 modules and 5,699 lines; configured activation is not proof of execution. R20 reported 80/80 validations, 74 archives checked by SHA/CRC, 13,319 entries and 833 sources after 281 additions. These are inventory and test reports, not independent scientific validation.
Next: recover exact protocols, compare isolated components, hold out unseen tasks, verify cross-engine provenance and publish sanitized reproducible examples. Private source code and archives remain unpublished.
