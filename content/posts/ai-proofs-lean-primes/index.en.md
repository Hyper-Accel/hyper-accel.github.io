---
date: '2026-12-10T10:00:00+09:00'
title: 'How to Trust an AI-Written Proof: Concatenated Primes and the Lean Kernel'
cover:
  image: "images/cover.webp"
  alt: "Lean 4 checks the decimal normality proof, conditional theorems, and a refutation. The infinitude conjecture remains open."
  caption: ""
  relative: true
authors: [Jaeho Choi]
tags: ["Lean4", "Math", "Formal Verification", "AI Agents", "Theorem Proving", "Mathlib", "Prime Numbers", "Continuous AI"]
categories: ["Engineering Culture"]
summary: "With AI agents and Lean 4, I proved the decimal normality of the Copeland–Erdős constant and formalized conditional results and refutations on the infinitude of Smarandache–Wellin primes."
description: "What I learned formalizing two concatenated-prime problems with AI agents and Lean 4—and how complete proofs, conditional theorems, counterexamples, and axiom audits map back to reviewing AI-written production code."
keywords: ["Lean 4", "formal verification", "AI agents", "Copeland–Erdős", "Smarandache–Wellin", "normal number", "Lean Blueprint", "axiom audit"]
comments: true
---

Hi—I'm Jaeho Choi on the Compiler team at HyperAccel.

Suppose someone hands you a 17-million-line Lean library and says it proves a major theorem. Nobody is reading 17 million lines by hand, so what do you check? That question went live on November 20, 2026, when Levent Alpöge released a Lean proof of the Riemann Hypothesis (RH), reportedly built with AI assistance.[^news] The next day, the Lean Focused Research Organization (Lean FRO) and the Mathlib Initiative confirmed the 17-million-line scale and certified both statement and proof.[^rh] Instead of reading tactics, they checked the theorem statement against Mathlib's already-reviewed RH statement with two tools (Mathlib is Lean's community math library) and re-verified the exported proof using Lean and independent checkers.

That split sums up what Lean's kernel gives you. Under your definitions and axioms, the kernel checks that a proof term has the type of the declared proposition. Full stop. It has no idea whether that proposition says what you meant.

To test that boundary myself, I paired with AI agents in Lean 4 on two problems built from the exact same sequence (`2, 3, 5, 7, 11, …`): stick a decimal point in front and you get an eighty-year-old theorem (decimal normality of the Copeland–Erdős constant); read the prefixes as integers and you hit an open conjecture (infinitude of Smarandache–Wellin primes). All Lean snippets below are trimmed excerpts from those two repositories, omitting some proof bodies and surrounding context.

---

## A Proof All the Way to QED: 0.2357111317…

### Normality as string search, and types as API contracts

Put the primes after a decimal point and you get `0.2357111317192329…`, which Copeland and Erdős proved **normal in base ten** in their [1946 paper](https://doi.org/10.1090/S0002-9904-1946-08657-7). Think of it as substring search: for every non-empty pattern of length $k$, count its occurrences in the first $M$ digits (counting overlaps, so `11` appears twice in `111`) and divide by $M$. If that ratio converges to $10^{-k}$ as $M \to \infty$ for every $k > 0$ and every pattern, the number is normal.

I started with a classical theorem to see how much of the work I could hand off to AI agents and where I had to lock things down first. In Lean, a base-$b$ digit is `Fin b` ($0$ through $b-1$), a proposition is `Prop`, `d` is a digit stream, `w` is a pattern of length `k`, and `Tendsto … atTop (𝓝 …)` states convergence as $M$ grows:

~~~lean
def NormalDigits {b : ℕ} (d : ℕ → Fin b) : Prop :=
  ∀ k : ℕ, 0 < k → ∀ w : Fin k → Fin b,
    Tendsto (fun M ↦ (Words.occurrenceCount (List.ofFn w)
      (List.ofFn (fun i : Fin M ↦ d i)) : ℝ) / (M : ℝ))
      atTop (𝓝 (1 / (b : ℝ) ^ k))
~~~

The top-level theorem asserts that `copelandErdos` lies in $[0, 1)$ and its standard base-10 expansion satisfies `NormalDigits`:

~~~lean
def NormalInBase (b : ℕ) [NeZero b] (x : ℝ) : Prop :=
  0 ≤ x ∧ x < 1 ∧ NormalDigits (Real.digits x b)

noncomputable def copelandErdos : ℝ := Real.ofDigits (Digits.primeDigits 10 (by decide))

theorem copelandErdos_normal : NormalInBase 10 copelandErdos :=
  normalInBase_of_normalDigits (by decide) _ (normalDigits_primeDigits 10 (by decide))
~~~

Treat everything after the colon as an API contract. To be sure it didn't quietly prove something weaker, four things have to hold: overlapping hits count, the denominator is the full prefix length $M$, convergence holds across *all* prefix lengths (including mid-prime cuts like `23571`, not just clean boundaries like `2357`), and the digits are the real number's actual standard decimal expansion.

### Freezing contracts before delegating

![Copeland–Erdős proof map, from exceptional digits through arbitrary prefixes to the standard decimal expansion.](images/copeland-erdos-proof-map.en.webp#wide "Exceptional digit share → arbitrary prefixes → standard expansion (f6652f9)")

A fourth-moment bound shows badly skewed digit blocks are rare; Chebyshev's lower bound floors the total digit count so exceptional digits shrink to share zero; and Bertrand's postulate bounds the next prime's length against the prefix so convergence lifts from prime boundaries to arbitrary $M$. Chebyshev and Bertrand are the two results reused from Mathlib.

We split design from implementation: a design agent worked out the paper proof, hypotheses, and quantifiers, while an implementation agent filled in one module at a time under **frozen theorem contracts** it couldn't weaken without contract review.[^models] I owned the target and acceptance bar (build, axiom audit, paper-proof diff). Local counting modules went smoothly; boundary transitions like lifting prime boundaries to all prefixes got checked directly against the paper proof.

### A backwards API (`Real.ofDigits` ↔ `Real.digits`) and testing the auditor

Two very programmer-shaped snags showed up near the end. First, we had proved normality for the prime digit stream, whereas `NormalInBase` talks about `Real.digits copelandErdos 10`. Mathlib gives `Real.ofDigits_digits` (`ofDigits (digits x b) = x`), not the reverse `Real.digits (Real.ofDigits d) b = d`—because even in $[0, 1)$, `0.24999… = 0.25000…` and the standard expansion forbids an infinite tail of 9s. Just like serialization, `decode (encode x) = x` doesn't guarantee `encode (decode s) = s`. Because zeros recur arbitrarily far out in any normal stream, proving `digits_copelandErdos` (`Real.digits copelandErdos 10 = Digits.primeDigits 10 (by decide)`) closed the gap.

Second, a Lean `axiom` introduces an unproved premise and the kernel still type-checks everything built on it. So `CopelandErdosAudit.lean` walks every module, runs `collectAxioms` transitively, and fails with `throwError` if anything outside Lean's three standard axioms (`propext`, `Classical.choice`, `Quot.sound`) appears:

~~~lean
let env ← getEnv
let allowed : List Name := [``propext, ``Classical.choice, ``Quot.sound]
let mut mods : Nat := 0
let mut decls : Nat := 0
let mut used : NameSet := {}
let mut bad : Array MessageData := #[]
for i in [:env.header.moduleNames.size] do
  let mod := env.header.moduleNames[i]!
  unless (`CopelandErdos).isPrefixOf mod do continue
  mods := mods + 1
  for c in env.header.moduleData[i]!.constNames do
    decls := decls + 1
    let axs ← collectAxioms c
    used := axs.foldl NameSet.insert used
    let extra := axs.filter (· ∉ allowed)
    unless extra.isEmpty do
      bad := bad.push m!"{c} ({mod}): {extra.toList}"
if mods == 0 then
  throwError "Axiom audit: no CopelandErdos module was imported"
unless bad.isEmpty do
  throwError m!"Axiom audit failed: {bad.size} declarations use nonstandard axioms\
    {indentD (MessageData.joinSep bad.toList Format.line)}"
~~~

We tested the auditor by planting a temporary private axiom (`auditCoverageProbe`) and a theorem using it—and discovered that in Lean 4.35, a plain `import` hides private declarations! Switching the audit file to `import all` and adding a separate inventory check across all 23 library files made the probe fail with exit code 1 naming both declarations. On the real build, all 23 library files and the root module came back clean with `[Quot.sound, Classical.choice, propext]`.

That closed the real-number side. Drop the decimal point and read the same primes as integers, and the story flips completely.

---

## Same Primes, Open Problem: 2, 23, 235, 2357

### Are infinitely many of them prime?

Concatenating primes as integers gives `2, 23, 235, 2357, 235711, …`—the **Smarandache–Wellin sequence**. Whether infinitely many terms are prime is open, much like the infinitude of [Mersenne primes](https://www.mersenne.org/primes/). `W (n + 1)` shifts `W n` left by the next prime's digit length and adds it ($23 \times 10 + 5 = 235$), and `SWInfinitude` says another prime term appears past every index `N`:

~~~lean
noncomputable def W : ℕ → ℕ
  | 0 => 0
  | n + 1 => 10 ^ digitsLen (Nat.nth Nat.Prime n) * W n + Nat.nth Nat.Prime n

def SWInfinitude : Prop := ∀ N : ℕ, ∃ n : ℕ, N < n ∧ (W n).Prime
~~~

Entry [A046035](https://oeis.org/A046035) in the On-Line Encyclopedia of Integer Sequences (OEIS) lists only eight prime indices: 1, 2, 4, 128, 174, 342, 435, and 1429. [MathWorld's probable-prime table](https://mathworld.wolfram.com/IntegerSequencePrimes.html) (dated November 29, 2025) reports no new candidates through index 4 million, and a separate probabilistic model in our research plan puts the expected wait for one more prime around index $10^{10}$–$10^{12}$. We dropped brute-force search and used computation only to check distributional assumptions.

When you can't close the theorem, you change the deliverables: (1) formalized definitions, recurrences, and congruences, (2) crisp statements of each strategy's open lemmas, (3) conditional theorems under named hypotheses, and (4) a record of dead ends and counterexamples.

> Progress is judged by shrinking external hypotheses, resolving open implications, and ruling out wrong strategies, more than by the number of theorems.

Our research plan also checked whether the distribution estimates we'd need could come from RH or its generalizations; as of the plan's record, we found no implication to `SWInfinitude`.

### Naming assumptions—and watching Lean kill a bad one

We banned both `sorry` and new axioms in proved library theorems. Unproved hypotheses live as named `def … : Prop` arguments passed explicitly into conditional theorems. For example, fix $m \ge 2$ coprime to 10: `IntervalOneRuns m` asserts that for every sufficiently large $x$, $[x, 3x]$ contains $m$ consecutive primes all $\equiv 1 \pmod m$, and `IntervalOneRunsAll` asks for this across every such $m$. Our [literature review](https://github.com/Maokami/smarandache-wellin-lean/blob/8d4c3a5/docs/literature/2026-11-11-maynard-general-q1.md) derives it from the counting step in Maynard's Theorem 3.3 proof. Pass it in as `h`, and Lean proves infinitely many `W n` avoid any finite prime set `S`:

~~~lean
/-- Assumption: `IntervalOneRuns m` for every `m ≥ 2` coprime to `10`. -/
def IntervalOneRunsAll : Prop :=
  ∀ m : ℕ, 2 ≤ m → m.Coprime 10 → IntervalOneRuns m

theorem avoid_finset_of_intervalOneRunsAll
    (h : IntervalOneRunsAll) (S : Finset ℕ)
    (hS : ∀ q ∈ S, q.Prime) (N : ℕ) :
    ∃ n : ℕ, N < n ∧ ∀ q ∈ S, ¬ q ∣ W n
~~~

The catch: **Lean happily type-checks a conditional theorem whose premise is false.** To tackle 3-prime sets, I introduced `WindowBlocks3 q r s` (WB3): for consecutive primes like 7, 11, 13, form `B n = 711`, `B (n + 1) = 1113`, and `B3 n = 71113`, and assume arbitrarily large `n` exist where none of `q`, `r`, `s` divides any of those three blocks. `avoid_three_of_windowBlocks3` passed both build and axiom audit—and then in the very same [pull request (PR #11)](https://github.com/Maokami/smarandache-wellin-lean/pull/11), we proved WB3 fails whenever 3 is in `{q, r, s}`. Base-10 concatenation mod 3 is just addition, and primes $\ne 3$ are $\equiv 1$ or $2 \pmod 3$: differing neighbors give a pair divisible by 3 (`711`), matching remainders give a triple divisible by 3. At $n = 0$, 23, 35, and 235 escape 3, but our Lean lemma forces a multiple of 3 for every $n \ge 3$, killing the "arbitrarily large $n$" clause. We dropped WB3 as a general 3-prime strategy:

~~~lean
theorem not_windowBlocks3_of_three {q r s : ℕ}
    (h3 : 3 = q ∨ 3 = r ∨ 3 = s) : ¬ WindowBlocks3 q r s
~~~

### Dodging small primes isn't primality

Avoiding every finite prime set doesn't imply primality either. To dodge `S = {2, 3, 5}`, take $7 \cdot 11 = 77$. In Lean, `primePairProduct` multiplies consecutive primes: every term is composite, yet it avoids every finite set `S`. So for arbitrary sequences, finite-set avoidance alone never yields primes (whether extra structure in the Smarandache–Wellin sequence bridges that gap is a separate question).

~~~lean
noncomputable def primePairProduct (n : ℕ) : ℕ :=
  Nat.nth Nat.Prime n * Nat.nth Nat.Prime (n + 1)

theorem primePairProduct_not_prime (n : ℕ) : ¬ (primePairProduct n).Prime

theorem primePairProduct_avoid_finset
    (S : Finset ℕ) (hS : ∀ q ∈ S, q.Prime) (N : ℕ) :
    ∃ n : ℕ, N < n ∧ ∀ q ∈ S, ¬ q ∣ primePairProduct n
~~~

Literature checks caught bugs outside Lean too: a worked example plugged `ε = 1` into Maynard's theorem, shrinking its range to $q \le 1$ and ruling out $q = 3$, alongside an unsourced exponent form. Because the kernel only guards what's inside Lean, our [lemma ledger](https://github.com/Maokami/smarandache-wellin-lean/blob/8d4c3a5/docs/lemma-ledger.md) tags each claim as conjecture, computational support, paper proof, Lean-checked, counterexample, or on hold.

### Blueprints and Continuous AI: separating authors from verifiers

![Smarandache–Wellin dependency graph showing conditional avoidance results and the open problems leading to the infinitude conjecture.](images/sw-blueprint-dep-graph.en.webp#wide "Blueprint dependencies (8d4c3a5, seven basic definitions omitted)")

A **Lean Blueprint** maps prose theorems directly to Lean declarations (the graph above omits seven basic definitions out of 56). Teal marks Lean-proved results—including conditional Q1, which takes `IntervalOneRunsAll` as input. Orange marks open goals: unconditional Q1, residue distribution (Q2), ruling out products of large primes (Q4), and planned links to the infinitude conjecture. Dashed blue borders are named assumptions, dotted gray borders are literature results, and dashed vs. solid arrows track statement vs. proof dependencies.

Our automation kept authors and verifiers strictly separate. Continuous Integration (CI) runs the build and audits; Continuous AI agents only open draft PRs or leave review comments. On Smarandache–Wellin, I reviewed and merged five agent PRs, and when the first trial run stalled without a sandbox binary and left only a progress comment, our ops log failed it for lacking a completion marker. On Copeland–Erdős, public CI runs the build, axiom audit, inventory and combinatorics checks, and a normality example, while AI review stays manual-only.

---

## Bringing It Back to Production Code

### When agents write faster, review moves up a layer

This maps straight onto our earlier post on [how we use AI at HyperAccel]({{< ref "/posts/how-we-use-ai" >}}): when agents open PRs faster than people can read diffs, human review shifts to `plan.md` and test changes while the test suite checks the implementation. Lean's kernel (deductive type-checking under definitions and axioms) and production tests/goldens (empirical evidence on exercised inputs) aren't the same guarantee, yet the human job matches. On a compiler optimization PR, you approve supported inputs and overflow semantics upfront, CI diffs optimized output against an independent reference on normal and edge inputs, and any change to expected outputs, test skips, or mocks requires separate approval.

| In the Lean projects | In production code |
|---|---|
| Theorem statement (type of `copelandErdos_normal`) | Spec, interface contract, or property under review |
| Kernel type-checking of proof terms | Static types enforce type rules; tests & goldens give evidence on exercised cases |
| Axiom audit (including private declarations) | Auditing skipped tests, mocks, and bypass paths |
| Vacuous premise (`WindowBlocks3`) & partial avoidance (`primePairProduct`) | Tests built on broken assumptions or checking half the requirement |
| Open blueprint nodes & draft-only agent PRs | Design docs tracking open gaps; agent permission boundaries & test-change review |

Our DV team made a parallel point in [ground truth in chip verification]({{< ref "/posts/chip-verification-ground-truth" >}}): top-level golden output comes from running the original model in PyTorch. If RTL and a reference model share a flawed spec, they'll match on the wrong answer; diffing against a PyTorch golden catches spec bugs on exercised inputs. In Lean, the equivalent outside check was diffing Copeland–Erdős definitions against the 1946 paper and testing Smarandache–Wellin hypotheses against the literature and counterexamples.

---

## Wrapping Up

From the same sequence of primes, one project closed a complete normality proof and the other mapped out conditional theorems, refutations, and open gaps. Whether you're looking at a 17-million-line Lean library or an overnight agent PR, trusting the result takes the same pairing: let deterministic checkers handle the mechanics, and keep human eyes on the spec, the assumptions, and the checker's own blind spots.

## References & Reproduction

Check out the pinned commits below and run `lake build` from each repo root to reproduce everything locally:

- **Copeland–Erdős (`f6652f9`)**: [repository](https://github.com/Maokami/copeland-erdos-lean/tree/f6652f95faac01eee9f0693ecb0065cb1dd1a9a9) · [proof map](https://github.com/Maokami/copeland-erdos-lean/blob/f6652f9/docs/proof-map.md) · [RealBridge](https://github.com/Maokami/copeland-erdos-lean/blob/f6652f9/CopelandErdos/Normality/RealBridge.lean#L34-L66) · [axiom audit](https://github.com/Maokami/copeland-erdos-lean/blob/f6652f9/CopelandErdosAudit.lean#L45-L69) (`lake env lean CopelandErdosAudit.lean`) · [full-size diagram](images/copeland-erdos-proof-map.en.webp)
- **Smarandache–Wellin (`8d4c3a5`)**: [repository](https://github.com/Maokami/smarandache-wellin-lean/tree/8d4c3a560645618e3f1f7183913c19337b878053) · [conditional theorem (`Interval.lean`)](https://github.com/Maokami/smarandache-wellin-lean/blob/8d4c3a5/SmarandacheWellin/Interval.lean#L111-L123) · [WB3 refutation (`Avoid.lean`)](https://github.com/Maokami/smarandache-wellin-lean/blob/8d4c3a5/SmarandacheWellin/Avoid.lean#L392-L422) · [literature review](https://github.com/Maokami/smarandache-wellin-lean/blob/8d4c3a5/docs/literature/2026-11-05-shiu-bft-maynard.md) · [full-size diagram](images/sw-blueprint-dep-graph.en.webp)

## Careers at HyperAccel

Interested in AI infrastructure, compilers, or formal verification? See open roles on the [HyperAccel careers page](https://hyperaccel.career.greetinghr.com/en/guide).

[^models]: The design role specified the theorem contracts, and the implementation role turned those contracts into Lean code. The [operations record at the pinned commit](https://github.com/Maokami/copeland-erdos-lean/blob/f6652f9/docs/continuous-ai-adoption.md) documents the models and settings for each role.
[^rh]: [Lean verification of the Riemann Hypothesis — Joint statement by the Lean FRO and the Mathlib Initiative](https://leanprover-community.github.io/blog/posts/riemann-hypothesis/) (2026-11-21).
[^news]: [The Next Web reported on the use of AI in the proof](https://thenextweb.com/news/lean-mathlib-certify-riemann-hypothesis-proof-alpoge-claude).
