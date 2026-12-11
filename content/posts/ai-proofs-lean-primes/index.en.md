---
date: '2026-12-10T10:00:00+09:00'
title: 'When Compiling Is Proving: Tackling Two Prime Problems with AI Agents and Lean 4'
cover:
  image: "images/cover.webp"
  alt: "Lean 4 checks the decimal normality proof, conditional theorems, and a refutation. The infinitude conjecture remains open."
  caption: ""
  relative: true
authors: [Jaeho Choi]
tags: ["Lean4", "Math", "Formal Verification", "AI Agents", "Theorem Proving", "Mathlib", "Prime Numbers", "Continuous AI"]
categories: ["Engineering Culture"]
summary: "I paired AI agents with Lean 4 on two prime-number problems: pushing a 1946 theorem all the way to a green build, and running overnight agent pull requests against an open conjecture—plus three practical takeaways for production code review."
description: "Starting from the 17-million-line Lean proof of the Riemann Hypothesis, I tried pairing AI agents with Lean 4 on two prime problems: a classical normality proof, an open infinitude conjecture, and an honest look at what carries over to production code."
keywords: ["Lean 4", "formal verification", "AI agents", "Copeland–Erdős", "Smarandache–Wellin", "normal number", "Lean Blueprint", "axiom audit"]
comments: true
---

Hi—I'm Jaeho Choi on the Compiler team at HyperAccel.

For over 160 years—ever since it was stated in 1859—the Riemann Hypothesis (RH) topped math's unsolved list. Then in November 2026 came the news that it had been proved with AI assistance.[^news] On November 20, Levent Alpöge published a 17-million-line Lean proof, and the next day the Lean Focused Research Organization (Lean FRO) and the Mathlib Initiative jointly certified both statement and proof.[^rh]

Even if AI can write a proof that huge, nobody is reading 17 million lines by hand. That's where **Lean 4** comes in. In Lean, a mathematical claim is a **type**, and a proof is a **program** whose value inhabits that type. Rather than running tests on sample inputs, Lean's type checker (its kernel) mechanically verifies at compile time that no logical step is missing under your definitions and axioms. If it compiles, the proof holds. So the RH teams didn't read tactics line by line—they diffed the statement against Mathlib's already-reviewed RH definition (Mathlib is Lean's community math library) with two tools, and re-checked the exported proof with Lean and independent checkers.

That workflow got me curious. I wasn't going to tackle the Riemann Hypothesis, so I picked two smaller problems built from the exact same prime sequence (`2, 3, 5, 7, 11, …`) and paired AI agents with Lean 4 on both: pushing a 1946 classical theorem all the way to a green build, and letting an overnight AI workflow pile up pull requests (PRs) on an open conjecture nobody has solved. All Lean snippets below are trimmed excerpts from those two repos, omitting some proof bodies and surrounding context.

---

## Turning a 1946 Theorem Green: 0.2357111317…

### Normality as substring search, types as API contracts

Put the primes after a decimal point and you get `0.2357111317192329…`, which Copeland and Erdős proved **normal in base ten** in their [1946 paper](https://doi.org/10.1090/S0002-9904-1946-08657-7). Think of it as substring search: for every digit pattern of length $k > 0$, count its occurrences in the first $M$ digits (counting overlaps, so `11` appears twice in `111`) and divide by $M$. As $M \to \infty$, that ratio converges to $10^{-k}$.

You don't need Lean experience to follow the signature. Below, `Fin b` is a base-$b$ digit (`0` to `b - 1`), `Prop` is the type of propositions, `d` is a digit stream, `w` is a length-`k` pattern, and `Tendsto … atTop (𝓝 …)` states convergence to `1 / b^k` as `M` grows:

~~~lean
def NormalDigits {b : ℕ} (d : ℕ → Fin b) : Prop :=
  ∀ k : ℕ, 0 < k → ∀ w : Fin k → Fin b,
    Tendsto (fun M ↦ (Words.occurrenceCount (List.ofFn w)
      (List.ofFn (fun i : Fin M ↦ d i)) : ℝ) / (M : ℝ))
      atTop (𝓝 (1 / (b : ℝ) ^ k))
~~~

The top-level theorem, `copelandErdos_normal`, states that `copelandErdos` lies in $[0, 1)$ and its standard base-10 expansion satisfies `NormalDigits`:

~~~lean
def NormalInBase (b : ℕ) [NeZero b] (x : ℝ) : Prop :=
  0 ≤ x ∧ x < 1 ∧ NormalDigits (Real.digits x b)

noncomputable def copelandErdos : ℝ := Real.ofDigits (Digits.primeDigits 10 (by decide))

theorem copelandErdos_normal : NormalInBase 10 copelandErdos :=
  normalInBase_of_normalDigits (by decide) _ (normalDigits_primeDigits 10 (by decide))
~~~

Treat everything after the colon as an **API contract**. The compiler checks that the proof meets the contract, not that the contract matches the 1946 paper. Four details had to hold: overlapping hits count, the denominator is the full prefix length $M$, convergence holds across *all* prefixes (including mid-prime cuts like `23571`, not just clean boundaries like `2357`), and the digits are the real number's actual standard decimal expansion.

### Freezing the contract before handing work to agents

![Copeland–Erdős proof map, from exceptional digits through arbitrary prefixes to the standard decimal expansion.](images/copeland-erdos-proof-map.en.webp#wide "Exceptional digit share → arbitrary prefixes → standard expansion (f6652f9)")

Intuitively, the proof crosses three bridges: a variance-style estimate (fourth-moment bound) shows badly skewed digit blocks are rare; a classic prime-density bound (Chebyshev's lower bound) shrinks their share to zero; and a gap bound saying the next prime isn't too far away (Bertrand's postulate) lifts convergence from prime boundaries to arbitrary cuts $M$. Chebyshev and Bertrand were reused straight from Mathlib.

A design agent mapped the 1946 paper into module contracts, and an implementation agent filled in Lean modules one at a time under **frozen type contracts** it couldn't quietly weaken.[^models] I owned the target and acceptance bar (build, axiom audit, paper-proof diff). The agent handled local counting modules smoothly; once I verified the prime-boundary-to-arbitrary-prefix lift against the paper, the terminal printed `Build completed successfully`—watching an 80-year-old theorem go green.

### A round-trip serialization bug and a hole in the checker

Right before that green build, two very programmer-shaped bugs showed up.

First was a **serialization round-trip bug**. We had proved normality for the prime digit stream, whereas `NormalInBase` asks about `Real.digits copelandErdos 10`. Mathlib gives `Real.ofDigits_digits` (`ofDigits (digits x b) = x`), not the reverse `Real.digits (Real.ofDigits d) b = d`—because even in $[0, 1)$, `0.24999… = 0.25000…` and the standard expansion forbids an infinite tail of 9s. Just like serialization, `decode(encode(x)) == x` doesn't guarantee `encode(decode(s)) == s`. Because zeros recur arbitrarily far out in any normal stream, proving `digits_copelandErdos` (`Real.digits copelandErdos 10 = Digits.primeDigits 10 (by decide)`) bridged the gap.

Second, I didn't want to take the green build on faith. Lean's `axiom` keyword declares an unproved premise, and the kernel still type-checks everything built on top—the formal-methods equivalent of slipping `return True` into a test helper. So `CopelandErdosAudit.lean` walks every module, runs `collectAxioms` transitively, and fails with `throwError` if anything outside Lean's three standard axioms (`propext`, `Classical.choice`, `Quot.sound`) appears:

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

Before trusting the auditor, I planted a fake `private` axiom (`auditCoverageProbe`) and a theorem using it. The first run passed! In Lean 4.35, a plain `import` hides private declarations. Switching the audit file to `import all` and adding a separate inventory check across all 23 library files finally made the probe fail with exit code 1, naming both declarations. Even a green check can have a hole in the checker itself. On the real build, all 23 library files and the root module came back clean with only the three standard axioms.

That closed the real-number problem. Drop the decimal point and read the same primes as integers, though, and you step into open territory.

---

## Running AI Overnight on an Open Problem: 2, 23, 235, 2357…

### Can an unsolved problem still produce useful work?

Concatenating primes as integers gives `2, 23, 235, 2357, 235711, …`—the **Smarandache–Wellin sequence**. Whether infinitely many terms are prime is open, much like [Mersenne primes](https://www.mersenne.org/primes/). `W (n + 1)` shifts `W n` left by the next prime's digit count and adds it ($23 \times 10 + 5 = 235$), and `SWInfinitude` states another prime appears past every `N`:

~~~lean
noncomputable def W : ℕ → ℕ
  | 0 => 0
  | n + 1 => 10 ^ digitsLen (Nat.nth Nat.Prime n) * W n + Nat.nth Nat.Prime n

def SWInfinitude : Prop := ∀ N : ℕ, ∃ n : ℕ, N < n ∧ (W n).Prime
~~~

Entry [A046035](https://oeis.org/A046035) in the On-Line Encyclopedia of Integer Sequences (OEIS) lists only eight prime indices: 1, 2, 4, 128, 174, 342, 435, and 1429. [MathWorld's probable-prime table](https://mathworld.wolfram.com/IntegerSequencePrimes.html) (November 29, 2025) reports no new candidates through index 4 million, and a separate probabilistic model in our research plan puts the expected wait for one more prime around index $10^{10}$–$10^{12}$. We dropped brute-force search and used computation only to check distributional assumptions.

To see what an overnight Continuous AI workflow can actually build on an unsolved problem, we had agents open draft PRs while Continuous Integration (CI) and Lean's kernel judged every build and axiom audit. Instead of chasing a final proof, we aimed for four concrete artifacts: (1) formalized definitions, recurrences, and congruences, (2) crisp open lemmas per strategy, (3) conditional theorems under named assumptions, and (4) a ledger of dead ends and counterexamples.

> Progress is judged by shrinking external hypotheses, resolving open implications, and ruling out wrong strategies, more than by the number of theorems.

Our research plan also checked whether the needed distribution estimates could follow from RH or its generalizations; as of the plan's record, we found no implication to `SWInfinitude`.

### It compiled cleanly—on a false premise

In proved library theorems, we banned `sorry` and custom axioms. Unproved hypotheses live as named `def … : Prop` parameters passed explicitly into conditional theorems. Skipping the number-theory machinery, `IntervalOneRunsAll` assumes that for every $m \ge 2$ coprime to 10 and every sufficiently large $x$, $[x, 3x]$ holds $m$ consecutive primes all $\equiv 1 \pmod m$ (derived in our [literature review](https://github.com/Maokami/smarandache-wellin-lean/blob/8d4c3a5/docs/literature/2026-11-11-maynard-general-q1.md) from Maynard's Theorem 3.3 proof). Pass it in as `h`, and Lean proves infinitely many `W n` avoid any finite prime set `S`:

~~~lean
/-- Assumption: `IntervalOneRuns m` for every `m ≥ 2` coprime to `10`. -/
def IntervalOneRunsAll : Prop :=
  ∀ m : ℕ, 2 ≤ m → m.Coprime 10 → IntervalOneRuns m

theorem avoid_finset_of_intervalOneRunsAll
    (h : IntervalOneRunsAll) (S : Finset ℕ)
    (hS : ∀ q ∈ S, q.Prime) (N : ℕ) :
    ∃ n : ℕ, N < n ∧ ∀ q ∈ S, ¬ q ∣ W n
~~~

The catch: **a conditional theorem compiles cleanly even when its premise is flat-out false.** To handle 3-prime sets, I introduced `WindowBlocks3 q r s` (WB3): for consecutive primes like 7, 11, 13, form `B n = 711`, `B (n + 1) = 1113`, and `B3 n = 71113`, and assume arbitrarily large `n` exist where none of `q`, `r`, `s` divides those three blocks. `avoid_three_of_windowBlocks3` sailed through both build and axiom audit.

Then in the very same [PR #11](https://github.com/Maokami/smarandache-wellin-lean/pull/11), we proved WB3 fails whenever 3 is in `{q, r, s}`. Base-10 concatenation mod 3 is just digit addition, and primes $\ne 3$ leave remainder 1 or 2 mod 3: differing neighbors give a pair (`711`) divisible by 3, matching remainders give a triple divisible by 3. At $n = 0$, `23`, `35`, and `235` escape 3, but our Lean lemma forces a multiple of 3 for every $n \ge 3$—killing the "arbitrarily large $n$" clause. Compiling doesn't make your premise true, so we logged the refutation and dropped WB3:

~~~lean
theorem not_windowBlocks3_of_three {q r s : ℕ}
    (h3 : 3 = q ∨ 3 = r ∨ 3 = s) : ¬ WindowBlocks3 q r s
~~~

### Dodging every small prime still doesn't make you prime

A partial condition can also fall well short of the real goal. Avoiding `{2, 3, 5}` doesn't force primality—$7 \cdot 11 = 77$ dodges them while staying composite. In Lean, `primePairProduct` multiplies consecutive primes: every term is composite, yet it avoids every finite prime set `S`. For arbitrary sequences, finite-set avoidance alone never yields primes (whether extra structure in the Smarandache–Wellin sequence bridges that gap is a separate question):

~~~lean
noncomputable def primePairProduct (n : ℕ) : ℕ :=
  Nat.nth Nat.Prime n * Nat.nth Nat.Prime (n + 1)

theorem primePairProduct_not_prime (n : ℕ) : ¬ (primePairProduct n).Prime

theorem primePairProduct_avoid_finset
    (S : Finset ℕ) (hS : ∀ q ∈ S, q.Prime) (N : ℕ) :
    ∃ n : ℕ, N < n ∧ ∀ q ∈ S, ¬ q ∣ primePairProduct n
~~~

Literature checks caught bugs outside Lean too: a worked example plugged `ε = 1` into Maynard's theorem, shrinking its range to $q \le 1$ and ruling out $q = 3$, alongside an unsourced exponent form. Our [lemma ledger](https://github.com/Maokami/smarandache-wellin-lean/blob/8d4c3a5/docs/lemma-ledger.md) tracks each claim as conjecture, computational support, paper proof, Lean-checked, counterexample, or on hold.

### Blueprint dependency maps and overnight agent PRs

![Smarandache–Wellin dependency graph showing conditional avoidance results and the open problems leading to the infinitude conjecture.](images/sw-blueprint-dep-graph.en.webp#wide "Blueprint dependencies (8d4c3a5, seven basic definitions omitted)")

When a problem stays open, a **Lean Blueprint** maps prose theorems directly to Lean declarations (omitting seven basic definitions out of 56 above). Teal marks Lean-proved results—including conditional Q1, taking `IntervalOneRunsAll` as input. Orange marks open goals: unconditional Q1, residue distribution (Q2), ruling out products of large primes (Q4), and planned links to the infinitude conjecture. Dashed blue borders are named assumptions, dotted gray borders are literature results, and dashed vs. solid arrows track statement vs. proof dependencies.

In automation, we kept authors and verifiers strictly separate: Continuous AI agents only open draft PRs or leave review comments, while CI runs builds and axiom audits. On Smarandache–Wellin, I reviewed and merged five agent PRs, and failed the first trial run when a missing sandbox binary left only a progress comment with no completion marker. On Copeland–Erdős, public CI runs the build, axiom audit, inventory and combinatorics checks, and a normality example, while AI review stays manual-only.

---

## Bringing This Back to Production Code

Let me draw an honest line upfront: **I'm not arguing we should formally prove production code in Lean.** Nor do I have a finished answer to the AI code-review bottleneck. Math lives in a neat, closed world where specs are exact; production software has ambiguous, shifting requirements that make it much harder. The guarantees differ too—Lean's kernel deductively type-checks proof terms under fixed definitions and axioms, while production tests and goldens give empirical evidence on exercised inputs.

Even so, three practical habits stood out—lining up with our earlier post on [how we use AI at HyperAccel]({{< ref "/posts/how-we-use-ai" >}}), where fast agent PRs push humans to focus on `plan.md` and test diffs:

1. **Lock the contract before delegating implementation:** On a compiler optimization PR, humans agree on supported inputs and overflow semantics before the agent writes the pass.
2. **Audit the checker, not just the green badge:** A green CI run can still hide skipped tests, relaxed expectations, or heavy mocks—changes to those deserve separate approval.
3. **Check whether the premises match reality:** A passing test suite built on broken assumptions, or checking half the requirement, gives false comfort.

| In the Lean projects | In production code |
|---|---|
| Theorem statement (type of `copelandErdos_normal`) | Spec, interface contract, or property under review |
| Kernel type-checking of proof terms | Static types enforce type rules; tests & goldens give evidence on exercised cases |
| Axiom audit (including private declarations) | Auditing skipped tests, mocks, and bypass paths |
| Vacuous premise (`WindowBlocks3`) & partial avoidance (`primePairProduct`) | Tests built on broken assumptions or checking half the requirement |
| Open blueprint nodes & draft-only agent PRs | Design docs tracking open gaps; agent permission boundaries & test-change review |

Our Design Verification (DV) team made a similar point in [ground truth in chip verification]({{< ref "/posts/chip-verification-ground-truth" >}}): if hardware design and a reference model share a flawed spec, they'll agree on the wrong answer, so comparing against the original PyTorch model (top-level golden) catches spec bugs on exercised inputs. In Lean, the work left after a green build was the same—diffing Copeland–Erdős definitions against the 1946 paper and testing Smarandache–Wellin assumptions against the literature and counterexamples.

---

## Wrapping Up

From the exact same list of primes, pairing AI agents with Lean 4 pushed one project to a green build on a 1946 theorem and turned an open conjecture into a map of conditional theorems, refutations, and open gaps. Whether you're looking at a 17-million-line proof or an overnight agent PR, the habit that holds up is the same: hand deterministic checks to compilers and CI, and keep human eyes on whether the contract matches intent, whether the checker has blind spots, and whether your premises hold in reality.

## References & Reproduction

Check out the pinned commits below and run `lake build` from each repo root to reproduce everything locally:

- **Copeland–Erdős (`f6652f9`)**: [repository](https://github.com/Maokami/copeland-erdos-lean/tree/f6652f95faac01eee9f0693ecb0065cb1dd1a9a9) · [proof map](https://github.com/Maokami/copeland-erdos-lean/blob/f6652f9/docs/proof-map.md) · [RealBridge](https://github.com/Maokami/copeland-erdos-lean/blob/f6652f9/CopelandErdos/Normality/RealBridge.lean#L34-L66) · [axiom audit](https://github.com/Maokami/copeland-erdos-lean/blob/f6652f9/CopelandErdosAudit.lean#L45-L69) (`lake env lean CopelandErdosAudit.lean`) · [full-size diagram](images/copeland-erdos-proof-map.en.webp)
- **Smarandache–Wellin (`8d4c3a5`)**: [repository](https://github.com/Maokami/smarandache-wellin-lean/tree/8d4c3a560645618e3f1f7183913c19337b878053) · [conditional theorem (`Interval.lean`)](https://github.com/Maokami/smarandache-wellin-lean/blob/8d4c3a5/SmarandacheWellin/Interval.lean#L111-L123) · [WB3 refutation (`Avoid.lean`)](https://github.com/Maokami/smarandache-wellin-lean/blob/8d4c3a5/SmarandacheWellin/Avoid.lean#L392-L422) · [literature review](https://github.com/Maokami/smarandache-wellin-lean/blob/8d4c3a5/docs/literature/2026-11-05-shiu-bft-maynard.md) · [full-size diagram](images/sw-blueprint-dep-graph.en.webp)

## Careers at HyperAccel

Interested in AI infrastructure, compilers, or formal verification? See open roles on the [HyperAccel careers page](https://hyperaccel.career.greetinghr.com/en/guide).

[^models]: The design role specified the theorem contracts, and the implementation role turned those contracts into Lean code. The [operations record at the pinned commit](https://github.com/Maokami/copeland-erdos-lean/blob/f6652f9/docs/continuous-ai-adoption.md) documents the models and settings for each role.
[^rh]: [Lean verification of the Riemann Hypothesis — Joint statement by the Lean FRO and the Mathlib Initiative](https://leanprover-community.github.io/blog/posts/riemann-hypothesis/) (2026-11-21).
[^news]: [The Next Web reported on the use of AI in the proof](https://thenextweb.com/news/lean-mathlib-certify-riemann-hypothesis-proof-alpoge-claude).
