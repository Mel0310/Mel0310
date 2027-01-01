# IRIS1414 — XOR, affine reasoning and strategic transfer

[🇫🇷 Version française intégrale](xor-research.fr.md) · [English index](README.en.md)

Historical project discussions, December 24, 2026. Reported benchmarks require original protocols and independent reproduction.

## Step 34: affine reasoning
Gaussian elimination over GF(2): 500/500 concordant checks reported. Example: 10 variables, 18 CNF clauses, 9 affine equations, rank 9, zero enumerated assignments. For a consistent affine system with n variables and rank r, the number of solutions is 2^(n-r); here 2. Scope: affine constraints, not arbitrary CNF or general SAT. The implementation's reported index/clause limits do not establish a general 64-variable solver.

## Step 35: contradiction
A reduced equation 0=1 certifies inconsistency of an affine system. Lean certification attempt failed; do not describe it as a formally verified proof.

## Step 40A and 50B: confrontation and transfer
Horn, 2-SAT, affine and hybrid methods were compared; reported Z3 2/2, Lean 0. Unequal budgets limit comparison.
50B XOR CNF [[1,2],[-1,-2]] has two solutions; renamed [[9,10],[-9,-10]] also has two. UNSAT [[1],[-1]] has zero; SAT [[1,2]] has three. Structural renaming preserves satisfiability and counts when bijective. Reported scope <=8 active variables; Lean/Z3 unavailable in that environment.

## Step 51C67: strategic learning
72 training and 72 test instances, zero reported canonical overlap, 72/72 correct. Learned policy selected reference for small XOR and affine hybrid for larger XOR. Reported mean times: learned 4.183 ms, reference 4.541 ms, systematic 44.713 ms. Finite benchmark <=8 variables; no general complexity or energy claim.

## Step 51C68 and ecosystem relevance
Target graph links hypotheses, proofs, refutations, interpretations, strategies and transfer conditions while preserving independent memories. MERA can use strategy evidence; HyperNet can transfer bounded results. Integration is a research objective, not proof of end-to-end deployment.

## Limits
XOR-SAT is polynomial-time solvable by Gaussian elimination; arbitrary SAT is NP-complete. These experiments do not resolve P versus NP. Publish exact generators, seeds, hardware, timing protocol, certificates and held-out comparisons before stronger claims.
