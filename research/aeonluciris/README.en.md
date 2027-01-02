# ÆONLUCIRIS — Digital protection and resilience

![Animated Æ shield](aeonluciris.gif)

Research update: January 2, 2027. Provisional project name.

ÆONLUCIRIS helps people check and protect documents on their own computer. The goal is to make it easy to spot changes, keep a record and encrypt a copy without specialist knowledge.

## Visual identity

<p align="center">
  <img src="assets/AEONLUCIRIS_Logo_Anime.gif" width="256" alt="ÆONLUCIRIS animation: eight nodes, an eye and a shield assemble, then the motto appears." />
</p>

**Protect. Preserve. Connect.** — The animation symbolizes protection, continuity and cooperation. It does not represent a security measurement or certification.

[Original MP4 animation (9.4 seconds, silent; French text)](assets/AEONLUCIRIS_Logo_Anime.mp4) · [Static PNG emblem](assets/AEONLUCIRIS_Bouclier.png) · [Vector SVG emblem](assets/AEONLUCIRIS_Bouclier.svg)

## Start here

![Windows launcher with AeonCrypt and AeonVault available](lanceur.webp)

Choose **AeonVault → Comparer → Exemple** to try the fictional contract. Choose **AeonCrypt** to encrypt a copy. The original remains readable. Test restoration separately before relying on the copy.

## What changed in the contract?

![Side-by-side comparison of two fictional contracts. Removed text is struck through on the left and new text is underlined on the right.](contrat-guide-rc5-p4.png)

*Excerpt from the French ÆONLUCIRIS guide, version 1.0 RC5, page 4, January 1, 2027.*

In this fictional example, the amount changes from **€1,500 to €9,500** and the term from **12 to 36 months**. The words “Sans indemnité” disappear and a heading for Article 5 appears. That makes two edits, one deletion and one addition.

The comparison covers extracted DOCX, PDF and TXT text. It excludes layout, images and footnotes. A scan without readable text cannot establish a match. Metadata and local traces alone cannot identify who made the edits.

The RC5 guide describes two available modules. **AeonVault** groups documents, compares versions, records observations, checks signed seals and exports reports. **AeonCrypt** makes a password-encrypted copy. AeonWatch, AeonCivic and AeonGate are planned modules in this launcher.

## Does wearing a watch change typing rhythm?

Across 16 phrase trials, the median of each trial’s median interval between accepted characters was 120 ms with a watch and 115 ms without. Both groups had a median of six errors. The watch was a reported condition, not a sensor. Trial order, comfort and practice prevent a causal conclusion.

In 16 separate trials with fictional codes, 13 incorrect attempts occurred at six positions. Waiting for successful corrections would have triggered six updates. These counts describe workload. They do not demonstrate stronger encryption or validate biometric identification. [Timing example and full protocol in French](essais.md#frappe-au-clavier-et-chiffrement)

## Research results

This experimental research investigates document integrity, recovery, cryptographic agility, usability and defensive monitoring. It extends the IRIS1414 methodology of comparing strategies, recording failures and checking results.

| Experiment | Reported observation | Limitation |
|---|---|---|
| J14 | Two modifications, one addition and one deletion in a fictional contract | Extracted text only; no attribution |
| A06–A14-F | Local typing and correction exercises | No biometric validation |
| NR01 | 94 matching file hashes, 79 syntactically valid scripts, 960 matching S09/S10 replays on Windows | Not a complete functional replay |
| S10.1 | 10 successful checks, eight policies, 2,400 simulated trajectories | No real-world security probability |
| S11 | 13 checks passed on Windows and Linux | No net change in simulated confidentiality |

## Does older evidence help?

S11 retains eight policies and compares a 36-month window with a variant that gives corroborated older evidence 20% weight. Both have a budget of 43 renewals over 516 months. Across 11 scenarios with 300 trajectories each, 403 schedules changed. One simulated confidentiality win and one loss left both policies at 70.27%. Simulated integrity was 80.91% and 81.09%, respectively. These experiments do not establish a general advantage.

All 64 historical rows and 48 paired comparisons matched S10.1. Windows and Linux produced identical results. [Scenario data](s11.json) · [Further experiments in French](essais.md)

### Earlier S10.1 results on eight scenarios

The simulated 12-month memory window achieved 71.08% confidentiality versus 70.83% without memory. No general statistical superiority was established. The 18-month policy uses 28 renewals rather than 43.

[French documentation](README.md) · [Offline French HTML (ZIP)](https://raw.githubusercontent.com/Mel0310/Mel0310/main/research/aeonluciris/guide-html.zip)

No certified security product or new cryptographic primitive is claimed. Private archives, individual data and secrets are excluded. Actual integration with IRIS1414 and MathLab remains pending.
