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
summary: "With AI agents and Lean 4, we proved the decimal normality of the Copeland–Erdős constant and formalized conditional results on the infinitude of Smarandache–Wellin primes."
description: "A record of formalizing two concatenated-prime problems with AI agents and Lean 4. A complete proof, conditional theorems, recorded failures, and an axiom audit lead to the question of how to review code that AI writes."
keywords: ["Lean 4", "formal verification", "AI agents", "Copeland–Erdős", "Smarandache–Wellin", "normal number", "Lean Blueprint", "axiom audit"]
comments: true
---

Hello, I am Jaeho Choi from the Compiler team at HyperAccel.

What do you check when the Lean library containing a proof runs to 17 million lines?

On November 20, 2026, Levent Alpöge released a proof of the Riemann Hypothesis (RH) as a Lean library. According to press reports, he built it with help from AI.[^news] The next day, the Lean Focused Research Organization (Lean FRO) and the Mathlib Initiative reported that the library comprised 17 million lines. Their joint statement certified the theorem's statement and proof.[^rh]

They compared the theorem's statement against the reviewed version in Mathlib using two tools, then rechecked the exported proof with Lean and independent checkers. Mathlib is the mathematics library maintained by the Lean community.

Lean's kernel checks that a proof term has the type of the declared proposition under the given definitions and axioms. A person still needs to check that the proposition captures the intended claim. The code below comes from two Lean 4 and Mathlib repositories. Some excerpts omit proof bodies or the context needed to run them.

I worked with AI agents on two problems that both start by writing out the primes in order. We proved decimal normality for the resulting real number. For the open question about prime terms in the resulting integer sequence, we obtained conditional results and counterexamples. The two projects show what the machine can check and where human review comes in.

---

## A Proof Carried to the End: 0.2357111317…

### Concatenated Primes and String Search

Write the primes in order after a decimal point and you get `0.2357111317192329…`, the Copeland–Erdős constant. In 1946, Copeland and Erdős proved that it is normal in base ten. [1946 paper](https://doi.org/10.1090/S0002-9904-1946-08657-7)

Think of normality as a string search. For every digit pattern of positive length $k$, count its occurrences within the first $M$ digits and divide by $M$. Count overlaps too. The pattern `11` occurs twice in `111`. The number is normal in base ten if, for every such pattern, the ratio tends to $10^{-k}$ as $M \to \infty$.

We used a classical theorem to test how much of the proof process we could delegate to AI agents. We wanted to know what to specify upfront and what to check before accepting their work.

### The Specification Is the Contract

Lean represents a base-$b$ digit as `Fin b`, the integers from 0 through $b-1$, and a proposition as `Prop`. In the definition below, `d` is the digit stream and `w` is a pattern of length `k`. The expression `Tendsto … atTop (𝓝 …)` says that the ratio converges to the specified value as $M$ grows.

~~~lean
def NormalDigits {b : ℕ} (d : ℕ → Fin b) : Prop :=
  ∀ k : ℕ, 0 < k → ∀ w : Fin k → Fin b,
    Tendsto (fun M ↦ (Words.occurrenceCount (List.ofFn w)
      (List.ofFn (fun i : Fin M ↦ d i)) : ℝ) / (M : ℝ))
      atTop (𝓝 (1 / (b : ℝ) ^ k))
~~~

`NormalInBase` states that a real number `x` lies in $[0,1)$ and that its standard base-$b$ expansion is normal. The contract is the type after the colon in the `theorem` declaration, `NormalInBase 10 copelandErdos`. The line below it calls the lemmas that prove the theorem.

~~~lean
def NormalInBase (b : ℕ) [NeZero b] (x : ℝ) : Prop :=
  0 ≤ x ∧ x < 1 ∧ NormalDigits (Real.digits x b)

noncomputable def copelandErdos : ℝ := Real.ofDigits (Digits.primeDigits 10 (by decide))

theorem copelandErdos_normal : NormalInBase 10 copelandErdos :=
  normalInBase_of_normalDigits (by decide) _ (normalDigits_primeDigits 10 (by decide))
~~~

For a developer, the type signature is an API contract. The proof map lists four things to check in the final statement. [Proof map](https://github.com/Maokami/copeland-erdos-lean/blob/f6652f9/docs/proof-map.md)

- Does it count overlapping occurrences?
- Is the denominator the full prefix length $M$?
- Does the limit hold as $M$ runs through all prefix lengths, including cuts inside a prime?
- Does it use the standard decimal expansion of the actual real number?

The prefix `2357` ends at a prime boundary. The prefix `23571` includes just the first digit of the next prime, 11. The proof must cover cuts like the second one as $M \to \infty$.

### Fix the Contract Before Delegating

![Copeland–Erdős proof map, from exceptional digits through arbitrary prefixes to the standard decimal expansion.](images/copeland-erdos-proof-map.en.webp#wide "Exceptional digit share → arbitrary prefixes → standard expansion (f6652f9)")

A fourth-moment bound shows that digit strings with substantially off-target pattern frequencies are rare. Chebyshev's lower bound gives a lower bound on the total number of digits, which lets us show that the share of digits in exceptional blocks tends to zero. Bertrand's postulate helps show that the next prime block is short compared with the prefix so far. Those are the two Mathlib results marked in the figure. [Full-size image](images/copeland-erdos-proof-map.en.webp) · [Proof map source](https://github.com/Maokami/copeland-erdos-lean/blob/f6652f9/docs/proof-map.md)

The design agent worked out the paper proof and the hypotheses and quantifiers for each declaration. The implementation agent translated one module at a time into Lean.[^models] A person decided what to prove and what would count as complete.

The implementation agent received a file and a fixed theorem contract. Adding hypotheses, weakening conclusions, or changing definitions would require revisiting that contract. Completion required a Lean build, an axiom audit, and a comparison of the definitions with the paper proof. We delegated the counting of exceptional words and checked the conditions for extending convergence from prime boundaries to arbitrary prefixes separately. [Implementation plan](https://github.com/Maokami/copeland-erdos-lean/blob/f6652f9/docs/implementation-plan.md) · [Final verification record](https://github.com/Maokami/copeland-erdos-lean/blob/f6652f9/docs/verification-complete.md)

### Pitfall One: An API Pointing the Wrong Way

The last step had a snag. What had been proved so far was the normality of a digit stream. The final statement is about the standard decimal expansion of the real number `copelandErdos`. Connecting the two requires "if you build a real number from a digit stream and read its expansion back, you get the original stream."

Mathlib's `Real.ofDigits_digits` gives `ofDigits (digits x b) = x`. The reverse, `Real.digits (Real.ofDigits d) b = d`, needs an extra condition. Even inside $[0,1)$, `0.24999…` and `0.25000…` denote the same number. The standard expansion uses the representation without an infinite tail of 9s.

The same issue comes up in serialization. `decode (encode x) = x` and `encode (decode s) = s` have separate contracts. In a normal digit stream, zeros recur arbitrarily far out, so reading back the standard expansion recovers the original digit stream. The theorem `digits_copelandErdos` establishes `Real.digits copelandErdos 10 = Digits.primeDigits 10 (by decide)`. [RealBridge implementation](https://github.com/Maokami/copeland-erdos-lean/blob/f6652f9/CopelandErdos/Normality/RealBridge.lean#L34-L66)

### Pitfall Two: The Checker Needs Checking Too

An `axiom` declaration makes a proposition available as a premise without a proof. The kernel still checks the types of proof terms that rely on it. We audited the axioms each declaration actually depends on.

The excerpt starts by reading Lean's environment and ends at the failure check. `collectAxioms` follows dependencies transitively. If the audit finds an axiom outside its allowlist, `throwError` fails the command. A separate inventory check verifies that the root module and the audit import the complete library source list. [Audit source](https://github.com/Maokami/copeland-erdos-lean/blob/f6652f9/CopelandErdosAudit.lean#L45-L69) · [Inventory check](https://github.com/Maokami/copeland-erdos-lean/blob/f6652f9/scripts/check_lean_inventory.py)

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

We added a temporary private axiom, `auditCoverageProbe`, and a theorem that used it. The audit flagged both declarations by name and exited with status 1. In Lean 4.35, an ordinary `import` does not expose private declarations, so the audit loads each source with `import all`. [Negative test record](https://github.com/Maokami/copeland-erdos-lean/blob/f6652f9/docs/verification-m0-m1a.md#L40-L53)

The final verification output was:

~~~text
Lean inventory passed: 23 library source(s), root and audit connected
Axiom audit passed: 24 modules, 472 declarations; axioms: [Quot.sound, Classical.choice, propext]
Build completed successfully (2895 jobs).
~~~

The audit covered 23 library sources and the root module. It counted 472 declarations, including private lemmas and declarations generated by Lean. The 2,895 build jobs include Mathlib dependencies. [Final verification log](https://github.com/Maokami/copeland-erdos-lean/blob/f6652f9/docs/verification-complete.md#L24-L52)

### From Digit Frequencies to Prime Prefixes

The first project proves decimal normality for the Copeland–Erdős constant. Now read the same prime prefixes as integers and ask when the prefixes themselves are prime. Even on an open problem, we can record exactly what we managed to verify.

---

## The Same Primes, a Problem Nobody Has Solved: 2, 23, 235, 2357

### How Many of the Concatenations Are Prime?

Concatenate the primes again, but this time read each step as an integer: 2, 23, 235, 2357, 235711, and so on. This is the Smarandache–Wellin sequence. Whether infinitely many of its terms are prime is still unknown.

`W n` concatenates the first `n` primes. To compute `W (n+1)`, shift the existing digits by the length of the next prime and add that prime. Appending 5 to 23 gives $23 \times 10 + 5 = 235$. The quantifiers and inequality in `SWInfinitude` say that beyond any index `N`, there is another prime term.

~~~lean
noncomputable def W : ℕ → ℕ
  | 0 => 0
  | n + 1 => 10 ^ digitsLen (Nat.nth Nat.Prime n) * W n + Nat.nth Nat.Prime n

def SWInfinitude : Prop := ∀ N : ℕ, ∃ n : ℕ, N < n ∧ (W n).Prime
~~~

Entry A046035 of the On-Line Encyclopedia of Integer Sequences (OEIS) lists prime terms at indices 1, 2, 4, 128, 174, 342, 435, and 1429. MathWorld’s probable-prime search table, dated November 29, 2025 for this sequence, reports no new candidate through index 4 million. Separately, the research plan's probabilistic model puts the cumulative expected number of additional prime terms at about one by the time the index reaches the scale of $10^{10}$–$10^{12}$. We used computation to check distributional assumptions. [OEIS A046035](https://oeis.org/A046035) · [MathWorld search table](https://mathworld.wolfram.com/IntegerSequencePrimes.html) · [Research plan §2](https://github.com/Maokami/smarandache-wellin-lean/blob/8d4c3a5/docs/research-plan.md#L19-L33)

### What to Build When You Can't Prove It

Whether infinitely many Mersenne numbers are prime is also open. For the Smarandache–Wellin conjecture, we set four goals that would let us record partial results and failed approaches. [List of Mersenne primes](https://www.mersenne.org/primes/)

1. A Lean formalization of the definition, the recurrence, and the congruence structure
2. Several proof strategies, each with a precise statement of its key open lemma
3. Conditional theorems under explicitly stated hypotheses
4. A record of failed strategies, counterexamples, and logical gaps

The measure of progress changed too:

> Progress is judged by shrinking external hypotheses, resolving open implications, and ruling out wrong strategies, more than by the number of theorems.

The research plan asks which distribution estimates a proof would need and then checks whether they could follow from the Riemann Hypothesis or its generalizations. At that stage, the project had established no implication from the Riemann Hypothesis to the infinitude conjecture. [Research plan §4](https://github.com/Maokami/smarandache-wellin-lean/blob/8d4c3a5/docs/research-plan.md#L45-L57)

### Give Your Assumptions Names

Lean can state an open proposition with `def … : Prop`, as we did with `SWInfinitude`. A conditional theorem takes its assumptions as explicit arguments. We record the status of open lemmas in the ledger. For proved library theorems, the project bans both new axioms and `sorry`, which stands in for a proof term. [Lemma ledger](https://github.com/Maokami/smarandache-wellin-lean/blob/8d4c3a5/docs/lemma-ledger.md) · [Repository rules](https://github.com/Maokami/smarandache-wellin-lean/blob/8d4c3a5/AGENTS.md)

Fix an integer $m \ge 2$ coprime to 10. `IntervalOneRuns m` says that for every sufficiently large natural number $x$, the interval $[x,3x]$ contains $m$ consecutive primes that each leave remainder 1 modulo $m$. `IntervalOneRunsAll` requires this for every such $m$. The project's literature review derives the interval claim from the counting step in the proof of Maynard's Theorem 3.3. The Lean theorem takes the hypothesis as its first argument, `h`. The excerpt leaves out the theorem's proof body. [Lean interval hypothesis](https://github.com/Maokami/smarandache-wellin-lean/blob/8d4c3a5/SmarandacheWellin/Interval.lean#L111-L123) · [Literature review and derivation](https://github.com/Maokami/smarandache-wellin-lean/blob/8d4c3a5/docs/literature/2026-11-11-maynard-general-q1.md)

~~~lean
/-- Assumption: `IntervalOneRuns m` for every `m ≥ 2` coprime to `10`. -/
def IntervalOneRunsAll : Prop :=
  ∀ m : ℕ, 2 ≤ m → m.Coprime 10 → IntervalOneRuns m

theorem avoid_finset_of_intervalOneRunsAll
    (h : IntervalOneRunsAll) (S : Finset ℕ)
    (hS : ∀ q ∈ S, q.Prime) (N : ℕ) :
    ∃ n : ℕ, N < n ∧ ∀ q ∈ S, ¬ q ∣ W n
~~~

Under this hypothesis, the theorem says that for any finite set of primes `S`, infinitely many terms are divisible by no element of `S`. Because the hypothesis appears in the signature, a reader can tell at a glance what is proved and what is borrowed.

### A True Theorem on a False Hypothesis

To handle sets of three primes, I introduced a window condition, `WindowBlocks3 q r s` (WB3). Take the consecutive primes 7, 11, and 13. The adjacent pairs give `B n = 711` and `B (n+1) = 1113`, and all three give `B3 n = 71113`. The condition says that we can find arbitrarily large starting indices `n` where none of `q`, `r`, or `s` divides any of these three blocks. The conditional theorem `avoid_three_of_windowBlocks3` takes WB3 as an input. Its proof passed the build and axiom audit.

In the same pull request (PR), we proved that WB3 fails whenever one of `q`, `r`, or `s` is 3. Since powers of ten leave remainder 1 modulo 3, a concatenated block has the same remainder as the sum of its primes. Each prime other than 3 has remainder 1 or 2. If adjacent remainders differ, their sum is a multiple of 3. If all three agree, the sum of the three is a multiple of 3. In the example, 711 is divisible by 3. [PR #11](https://github.com/Maokami/smarandache-wellin-lean/pull/11)

The Lean lemma guarantees a multiple of 3 among the three blocks for $n \ge 3$. At $n=0$, the blocks 23, 35, and 235 are each leave a nonzero remainder modulo 3. The obstruction for $n \ge 3$ rules out the arbitrarily large indices WB3 requires. Here is the refutation's type. [Obstruction and refutation proofs](https://github.com/Maokami/smarandache-wellin-lean/blob/8d4c3a5/SmarandacheWellin/Avoid.lean#L392-L422)

~~~lean
theorem not_windowBlocks3_of_three {q r s : ℕ}
    (h3 : 3 = q ∨ 3 = r ∨ 3 = s) : ¬ WindowBlocks3 q r s
~~~

A proof term for a conditional theorem can type-check even when its premise is false. Since WB3 fails for sets containing 3, we discarded it as a strategy for arbitrary sets of three primes.

### Avoiding Primes Is Not Being Prime

Take `S = {2, 3, 5}`. The product of the consecutive primes 7 and 11 is $7 \cdot 11 = 77$, a composite number that none of the primes in `S` divides. For any finite set of primes, pick two consecutive primes larger than every element of the set. The Lean definition `primePairProduct` describes this sequence. The excerpt gives the definition and two theorem statements.

~~~lean
noncomputable def primePairProduct (n : ℕ) : ℕ :=
  Nat.nth Nat.Prime n * Nat.nth Nat.Prime (n + 1)

theorem primePairProduct_not_prime (n : ℕ) : ¬ (primePairProduct n).Prime

theorem primePairProduct_avoid_finset
    (S : Finset ℕ) (hS : ∀ q ∈ S, q.Prime) (N : ℕ) :
    ∃ n : ℕ, N < n ∧ ∀ q ∈ S, ¬ q ∣ primePairProduct n
~~~

Every term of this sequence is composite, and the sequence eventually avoids every finite set of primes. Finite-set avoidance alone therefore cannot imply primality for arbitrary sequences. Whether an additional property of the Smarandache–Wellin sequence can bridge that gap is a separate question. [Scope of the counterexample](https://github.com/Maokami/smarandache-wellin-lean/blob/8d4c3a5/blueprint/src/content.tex#L520-L531)

### Recording Errors Outside Lean

A literature check caught an example that applied Maynard's theorem with `ε = 1`. At that value, the theorem's range restricts the modulus to $q \le 1$, excluding the example's $q=3$. We also found no source for a proposed exponent form in the works we reviewed. [Literature review](https://github.com/Maokami/smarandache-wellin-lean/blob/8d4c3a5/docs/literature/2026-11-05-shiu-bft-maynard.md)

The ledger records the evidence for each statement as a conjecture, computational support, a paper proof, a Lean-checked result, a counterexample, or an item on hold. Claims supported by calculations retain that status in the ledger.

### Blueprint and Continuous AI: Separate the Author from the Verifier

![Smarandache–Wellin dependency graph showing conditional avoidance results and the open problems leading to the infinitude conjecture.](images/sw-blueprint-dep-graph.en.webp#wide "Blueprint dependencies (8d4c3a5, seven basic definitions omitted)")

A Lean Blueprint connects theorems stated in prose to their Lean declarations. The figure omits seven basic definitions from the original 56 items. Teal marks results proved in Lean. The teal finite-set avoidance result (Q1) takes `IntervalOneRunsAll` as an explicit assumption. The orange Q1 asks for the result without that assumption. Q2 concerns the distribution of residues, and Q4 concerns ruling out products of large primes. The links among orange nodes show planned dependencies toward the infinitude conjecture. Dashed blue outlines mark named assumptions and dotted gray outlines mark literature results. Dashed arrows show dependencies of statements and solid arrows show dependencies of proofs. [Full-size image](images/sw-blueprint-dep-graph.en.webp) · [Conditional Q1](https://github.com/Maokami/smarandache-wellin-lean/blob/8d4c3a5/blueprint/src/content.tex#L701-L708) · [Open Q1, Q2, and Q4](https://github.com/Maokami/smarandache-wellin-lean/blob/8d4c3a5/blueprint/src/content.tex#L742-L785)

Continuous Integration (CI) runs builds and checks when the code changes. In the Continuous AI workflows, agents write code and leave comments. The Lean kernel and CI judge the results using fixed rules.

The lemma-search workflow is configured to open draft PRs. Merging into `main` requires passing status checks and one approval, with an administrator exception. The repository owner merged the five PRs opened by the agent. Its first trial run left only a progress comment because a sandbox tool was unavailable. The operations record treats the missing completion marker as a failed run. [Operations record and administrator exception](https://github.com/Maokami/smarandache-wellin-lean/blob/8d4c3a5/docs/tooling/2026-11-06-continuous-ai-adoption.md#L13-L34) · [#4](https://github.com/Maokami/smarandache-wellin-lean/pull/4) · [#11](https://github.com/Maokami/smarandache-wellin-lean/pull/11) · [#16](https://github.com/Maokami/smarandache-wellin-lean/pull/16) · [#23](https://github.com/Maokami/smarandache-wellin-lean/pull/23) · [#24](https://github.com/Maokami/smarandache-wellin-lean/pull/24)

The Copeland–Erdős AI review workflow is triggered manually and showed zero public runs when checked on December 10, 2026. Its public CI builds the Lean library, audits axioms, checks the source inventory and combinatorics, and runs a public normality example. [Manual workflow history](https://github.com/Maokami/copeland-erdos-lean/actions/workflows/continuous-ai-proof-review.yml) · [Public CI](https://github.com/Maokami/copeland-erdos-lean/blob/f6652f9/.github/workflows/ci.yml#L40-L59)

---

## From Mathematics to Production Code

### The Bottleneck Moved to Review

An earlier company post described what happened when agents opened PRs faster than people could review them. It proposed having reviewers focus on the plan (`plan.md`) and on new or changed tests, with the test suite exercising the implementation. [How we use AI]({{< ref "/posts/how-we-use-ai" >}})

Lean checked that the proof terms had their declared types under the given definitions and axioms. Production tests and golden comparisons provide evidence about the cases they run. Our review focused on the meaning of the final statements, the named assumptions, and the audit results. In production, reviewers likewise need to check that the stated requirements and expected behavior match what the change is supposed to do.

For a compiler optimization PR, a reviewer would first approve the supported inputs and the intended overflow behavior. CI would compare the optimized output with an independent reference implementation on ordinary and boundary inputs. Changes to expected results, test skips, or mocks would require separate approval. Regression checks would use the approved expectations.

| In the Lean projects | In production code |
|---|---|
| Theorem statement (the type of `copelandErdos_normal`) | Specification, interface contract, or property to review |
| Kernel type-checking of proof terms | Static type checks enforce type rules. Tests and golden comparisons give evidence for exercised cases |
| Axiom audit (including private declarations) | Review skipped tests, mocks, and bypass paths |
| Named hypothesis `def … : Prop` | State environmental assumptions and preconditions explicitly |
| Conditional theorem that takes `WindowBlocks3` as an input | Test built on an assumption that fails in production |
| Finite-set avoidance in `primePairProduct` | Test that checks only part of the requirement |
| Open blueprint nodes and the ledger | Design document that tracks open issues |
| Separate author and verifier, draft PRs | Permission boundaries for agents and human review of test changes |

### Decide What Counts as a Reference

In our chip verification post, the top-level golden is the reference output obtained by running the original model in PyTorch. A design and its reference model can agree when both implement the same flawed specification. A comparison against the PyTorch golden, which is independent of that specification, can reveal the discrepancy on the inputs exercised. [Ground truth in chip verification]({{< ref "/posts/chip-verification-ground-truth" >}})

In Lean, the theorem statement is the machine-checkable contract. Whether it expresses the intended mathematical problem and whether its external hypotheses hold take separate review. For Copeland–Erdős, we checked the definitions against the paper proof. For Smarandache–Wellin, we checked assumptions against the literature and counterexamples.

---

## Closing

In the first project, we proved decimal normality and audited the proof's axiom dependencies. In the second, we stated the infinitude conjecture and proved conditional results and counterexamples.

Trusting an AI-written proof takes two checks. The machine checks the proof term against its declared type under the given definitions and axioms. A person checks that the statement captures the intended claim and examines the evidence for any remaining assumptions.

To reproduce the results, check out the pinned commit in each repository and run `lake build` from its root. Run `lake env lean CopelandErdosAudit.lean` to rerun the Copeland–Erdős axiom audit. The Smarandache–Wellin conditional results are in `SmarandacheWellin/Interval.lean`, and the refutation is in `SmarandacheWellin/Avoid.lean`. [Copeland–Erdős `f6652f9`](https://github.com/Maokami/copeland-erdos-lean/tree/f6652f95faac01eee9f0693ecb0065cb1dd1a9a9) · [Smarandache–Wellin `8d4c3a5`](https://github.com/Maokami/smarandache-wellin-lean/tree/8d4c3a560645618e3f1f7183913c19337b878053)

## Careers at HyperAccel

See the HyperAccel careers page for open roles. [HyperAccel careers](https://hyperaccel.career.greetinghr.com/en/guide)

[^models]: The design role specified the theorem contracts, and the implementation role turned those contracts into Lean code. The [operations record at the pinned commit](https://github.com/Maokami/copeland-erdos-lean/blob/f6652f9/docs/continuous-ai-adoption.md) documents the models and settings for each role.
[^rh]: [Lean verification of the Riemann Hypothesis — Joint statement by the Lean FRO and the Mathlib Initiative](https://leanprover-community.github.io/blog/posts/riemann-hypothesis/) (2026-11-21).
[^news]: [The Next Web reported on the use of AI in the proof](https://thenextweb.com/news/lean-mathlib-certify-riemann-hypothesis-proof-alpoge-claude).
