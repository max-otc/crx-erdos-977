# Erdős Problem #977, factorial variant: Lean 4 proof

Unconditional Lean proof: the abc input is a theorem of openai/math (release of 12 Dec 2026), and the Lean build passes with standard axioms. Palomar entry [PALOMAR-2026-12-09-000033](https://palomar-registry.org/entry.html?id=PALOMAR-2026-12-09-000033) (markprizmic1-source/erdos977-abc-lean) proves the same variant with the abc conjecture as a hypothesis.

**Result.** `Challenge.lean` states, and `Solution.lean` proves, the factorial variant of Erdős Problem 977 in its formal-conjectures form (`Erdos977.erdos_977.variants.factorial`, commit 599cfdf): P(n! + 1)/n → ∞, where P(m) is the greatest prime factor of m. Axioms: propext, Classical.choice, Quot.sound. `Nat.maxPrimeFac` is the Mathlib definition; `AbcCond.Erdos977.fcMaxPrimeFac_eq` proves that it equals the formal-conjectures definition at every n.

**Proof.** R. Murty and S. Wong (2002) proved that the abc conjecture implies P(n! + 1) > (1 + o(1)) n log n. `Derivations.lean` holds the derivation from the constant form of abc, after Murty–Wong: radical(m) ≤ 4^P(m), and abc on 1 + n! = n! + 1 with radical(n!) ≤ 4^n rules out P(n! + 1) ≤ kn for large n, for every k. The lemmas it uses come from the Erdős 936 derivation in the same file (method of CrowdMath 2020, arXiv:2005.07321, and Cushing–Pascoe 2016, arXiv:1611.01192); its theorems are not compared here. For 2^n − 1 the main problem was proved by C. L. Stewart (Acta Math. 2013). The abc input is `OAI.NumberTheory.ABC.abc.variants.lt_constant_mul` from openai/math (https://github.com/openai/math, commit 0a7d702).

**OAI/.** The import closure of `OAI.NumberTheory.ABC.Main` (507 files), copied from `lean/` of openai/math at commit 0a7d702 with the changes listed in `OAI/PATCHES.md`, under its Apache-2.0 licence (`OAI/LICENSE`). `OAI/SHA256SUMS` lists the files.

**Build.** Lean v4.35.0-rc2, Mathlib `065356127b1d`: `lake exe cache get && lake build`. `OAI/PATCHES.md` lists the changes to the openai/math files for this toolchain.

**License.** Apache-2.0 (`LICENSE`). Definitions and statements copied from formal-conjectures (Google DeepMind) are under its Apache-2.0 licence.

Max Guillabert (CRX), 12 December 2026.
