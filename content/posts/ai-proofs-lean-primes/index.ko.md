---
date: '2026-12-10T10:00:00+09:00'
title: '컴파일이 곧 증명인 세계: AI 에이전트와 Lean 4로 소수 문제 둘을 다뤄 본 기록'
cover:
  image: "images/cover.webp"
  alt: "Lean 4가 십진 정규성 증명과 조건부 정리·반증을 검사합니다. 소수 항 무한성 추측은 미해결입니다."
  caption: ""
  relative: true
authors: [Jaeho Choi]
tags: ["Lean4", "Math", "Formal Verification", "AI Agents", "Theorem Proving", "Mathlib", "Prime Numbers", "Continuous AI"]
categories: ["Engineering Culture"]
summary: "AI 에이전트와 Lean 4로 1946년 고전 정리(Copeland–Erdős 상수)에 컴파일 초록불을 띄우고, 미해결 난제(Smarandache–Wellin 소수)에 밤새 Pull Request를 쌓아 보며 얻은 실무 힌트를 정리했습니다."
description: "리만 가설의 1,700만 줄 Lean 증명에서 출발해, AI 에이전트와 Lean 4로 소수를 다루는 두 문제를 직접 풀어 본 기록입니다. 완전 증명, 왕복 버그, 공리 감사, 거짓 전제 반증, 그리고 프로덕션 코드 리뷰에 대한 솔직한 선 긋기까지 담았습니다."
keywords: ["Lean 4", "형식 검증", "AI 에이전트", "Copeland–Erdős", "Smarandache–Wellin", "정규수", "Lean Blueprint", "axiom audit"]
comments: true
---

안녕하세요, HyperAccel Compiler팀 최재호입니다.

1859년 제기된 뒤 160년 넘게 수학자들이 못 풀었던 가장 유명한 난제, 리만 가설(Riemann Hypothesis, RH)이 2026년 11월 AI의 도움을 받아 풀렸다는 소식이 나왔습니다.[^news] 11월 20일 Levent Alpöge가 공개한 증명은 1,700만 줄 규모였고, 다음 날 Lean Focused Research Organization(Lean FRO)과 Mathlib Initiative도 공동 성명으로 진술과 증명이 모두 맞다고 확인했죠.[^rh]

그런데 AI가 증명을 써 낼 수 있다고 해도, 1,700만 줄짜리 증명이 진짜 맞는지 사람이 한 줄씩 읽고 확인할 수는 없잖아요? 여기서 등장하는 도구가 바로 **Lean 4** 입니다. Lean 4에서는 수학 명제를 타입(type)으로, 증명을 그 타입을 만족하는 프로그램(코드)으로 적습니다. 코드를 실행해 테스트하는 대신, Lean 컴파일러의 타입 검사기(커널)가 컴파일 단계에서 주어진 정의와 공리 아래 논리 비약이 단 한 줄도 없는지 기계적으로 검증해 주거든요.

쉽게 말해 **컴파일이 통과하면 증명이 성립하는 구조** 입니다. 실제로 리만 가설 검증에서도 1,700만 줄을 눈으로 읽지 않고, 이미 검토된 Mathlib(Lean 커뮤니티의 수학 라이브러리)의 정리 진술과 두 도구로 대조한 뒤 Lean과 독립 검사기로 증명을 다시 돌려 확인했습니다.

저도 딱 이 방식이 궁금했습니다. 리만 가설처럼 거대한 문제는 아니지만, 똑같이 소수(2, 3, 5, 7, 11…)를 다루는 두 문제에 AI 에이전트와 Lean 4를 붙여 봤거든요. 하나는 1946년 고전 정리를 끝까지 밀어붙여 컴파일 초록불을 띄워 봤고, 다른 하나는 아직 아무도 못 푼 열린 난제에 AI를 밤새 돌려 Pull Request(PR)가 쌓이는 과정을 지켜봤습니다. 아래 코드는 두 저장소에서 핵심만 발췌한 것으로, 일부 증명 본문과 문맥은 생략했습니다.

---

## 1946년 고전 정리에 초록불 띄우기: 0.2357111317…

### 문자열 검색으로 보는 정규수와 Lean 타입 계약

소수를 소수점 아래로 이어 붙인 `0.2357111317192329…`을 Copeland–Erdős 상수라고 합니다. 1946년 Copeland와 Erdős는 [논문](https://doi.org/10.1090/S0002-9904-1946-08657-7)에서 이 수가 십진법의 **정규수(normal number)** 임을 증명했는데요. 개발자 감각으로 풀면 문자열 검색 빈도 문제입니다. 길이 $k > 0$인 어떤 숫자 패턴이든 앞 $M$자리 안의 출현 횟수(`111` 안의 `11`은 겹쳐서 두 번)를 $M$으로 나눈 비율이 $M \to \infty$에서 정확히 $10^{-k}$로 수렴한다는 뜻이죠.

Lean 문법을 몰라도 구조는 읽힙니다. 아래에서 `Fin b`는 $0$부터 $b-1$까지의 한 자리 숫자, `Prop`은 명제 타입입니다. 숫자열 `d`와 길이 `k`인 패턴 `w`에 대해 앞 `M`자리 출현 비율이 `1 / b^k`로 수렴한다(`Tendsto … atTop (𝓝 …)`)고 적은 것입니다.

~~~lean
def NormalDigits {b : ℕ} (d : ℕ → Fin b) : Prop :=
  ∀ k : ℕ, 0 < k → ∀ w : Fin k → Fin b,
    Tendsto (fun M ↦ (Words.occurrenceCount (List.ofFn w)
      (List.ofFn (fun i : Fin M ↦ d i)) : ℝ) / (M : ℝ))
      atTop (𝓝 (1 / (b : ℝ) ^ k))
~~~

최종 정리 `copelandErdos_normal`은 실수 `copelandErdos`가 $[0, 1)$에 있고 그 표준 십진 전개가 `NormalDigits`를 만족한다고 선언합니다.

~~~lean
def NormalInBase (b : ℕ) [NeZero b] (x : ℝ) : Prop :=
  0 ≤ x ∧ x < 1 ∧ NormalDigits (Real.digits x b)

noncomputable def copelandErdos : ℝ := Real.ofDigits (Digits.primeDigits 10 (by decide))

theorem copelandErdos_normal : NormalInBase 10 copelandErdos :=
  normalInBase_of_normalDigits (by decide) _ (normalDigits_primeDigits 10 (by decide))
~~~

콜론(`:`) 뒤의 타입 시그니처가 곧 **API 계약** 입니다. 커널은 이 계약이 지켜졌는지만 보지, 계약 자체가 1946년 논문과 같은 뜻인지는 모릅니다. 그래서 겹치는 출현을 세는지, 분모가 전체 길이 $M$인지, 소수 경계(`2357`)뿐 아니라 `11` 중간에서 자른 `23571`까지 모든 $M$에서 수렴하는지, 실제 표준 십진 전개(`Real.digits`)와 맞는지 네 가지를 미리 못 박아 뒀습니다.

### 계약을 먼저 못 박고 맡겼더니 진짜 초록불이 떴다

![Copeland–Erdős 증명 지도. 예외 자릿수에서 전체 접두사와 표준 전개의 정규성으로 이어집니다.](images/copeland-erdos-proof-map.webp#wide "예외 자릿수 비율 → 전체 접두사 → 표준 전개 (f6652f9)")

증명 흐름은 직관적으로 보면 세 단계입니다. 빈도가 크게 치우친 예외 구간이 드물다는 걸 분산 추정(4차 모멘트)으로 묶고, 소수가 충분히 촘촘하다는 정리(Chebyshev 하한)로 예외 자릿수 비율이 0으로 줄어듦을 보인 뒤, 다음 소수가 너무 멀지 않다는 정리(Bertrand 공준)로 모든 접두사 $M$까지 넓힙니다. 뒤의 두 정리는 Mathlib에 이미 검증돼 있어 그대로 가져다 썼습니다.

설계 에이전트가 종이 증명에서 모듈과 정리 계약을 잡고, 구현 에이전트가 모듈 하나씩 Lean 코드를 채웠습니다.[^models] 구현 쪽에는 **바꿀 수 없는 타입 계약** 을 넘겨 가정을 슬쩍 넣거나 결론을 약화하지 못하게 잠가 뒀고, 저는 목표와 완료 기준(빌드, 공리 감사, 종이 증명 대조)을 잡았습니다. 예외 패턴 세기 같은 국소 모듈은 에이전트가 알아서 잘 뚫어 냈고, 소수 경계에서 모든 접두사로 옮기는 조건만 종이 증명과 직접 대조해 맞추자 마침내 터미널에 `Build completed successfully` 초록불이 떴거든요. 1946년 고전 정리가 컴파일을 통과한 순간이었습니다.

### 마지막 문턱의 왕복 버그, 그리고 검사기 자체를 의심해 보기

초록불 직전에 백엔드 개발자라면 무릎을 칠 만한 함정이 두 번 걸렸습니다.

첫째는 직렬화의 **왕복(round-trip) 버그** 와 똑같은 구조였습니다. 숫자 스트림의 정규성은 증명했는데, 최종 계약은 실수 `copelandErdos`의 표준 십진 전개(`Real.digits`)를 묻거든요. Mathlib은 `ofDigits (digits x b) = x` (`Real.ofDigits_digits`)만 주고, 정반대인 `Real.digits (Real.ofDigits d) b = d`는 공짜로 주지 않습니다. `[0, 1)` 안에서도 `0.24999… = 0.25000…`처럼 같은 실수를 적는 방법이 둘이고, 표준 전개는 무한한 9 꼬리를 금지하기 때문이죠. 직렬화에서 `decode(encode(x)) == x`라고 해서 `encode(decode(s)) == s`가 자동으로 맞지 않는 것과 똑같습니다. 정규 숫자열은 아무리 뒤로 가도 `0`이 다시 나와 무한한 9 꼬리가 생길 수 없으므로, `digits_copelandErdos` (`Real.digits copelandErdos 10 = Digits.primeDigits 10 (by decide)`)를 따로 증명해 둘을 이었습니다.

둘째는 "이 초록불을 그대로 믿어도 될까?"라는 의심이었습니다. Lean에서 `axiom`(공리)은 증명 없이 전제를 선언할 수 있고, 커널은 그 위 증명의 타입 검사를 통과시켜 버립니다. 테스트에 조용히 `return True`를 박는 격이죠. 그래서 모든 모듈의 전이적 공리 의존성(`collectAxioms`)을 추적해 표준 공리 3종(`propext`, `Classical.choice`, `Quot.sound`) 밖의 항목이 나오면 `throwError`로 실패하는 감사 스크립트(`CopelandErdosAudit.lean`)를 붙였습니다.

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

검사기도 믿기 전에 일부러 깨뜨려 봤습니다. 가짜 비공개 공리 `auditCoverageProbe`와 이를 쓰는 정리를 심어 돌려 보니, 첫 시도는 그냥 통과해 버리더라고요! Lean 4.35의 일반 `import`가 `private` 비공개 선언을 가려 버린 탓이었습니다. 감사 파일이 모든 소스를 `import all`로 읽게 고치고 별도 목록 검사로 23개 라이브러리 파일 연결까지 확인한 뒤에야 두 선언을 이름으로 짚어 내며 종료 코드 1로 실패했습니다. 초록불이어도 검사기 자체에 구멍이 있을 수 있다는 걸 제대로 체감했고, 최종 빌드에서는 23개 소스와 루트 모듈 모두 표준 공리 3종만 통과했습니다.

소수점 아래 실수는 이렇게 닫았습니다. 그럼 소수점을 떼고 똑같은 소수를 **정수** 로 이어 붙이면 어떨까요? 이번엔 아무도 답을 모르는 문제입니다.

---

## 아직 아무도 못 푼 난제에 AI를 밤새 돌려 보니: 2, 23, 235, 2357…

### 소수 항이 무한히 많을까? 못 푸는 문제에서 남길 수 있는 것

소수를 정수로 이어 붙이면 `2, 23, 235, 2357, 235711, …`, 즉 **Smarandache–Wellin 수열** 이 됩니다. 이 안에 소수 항이 무한히 많은지는 [메르센 소수](https://www.mersenne.org/primes/) 무한성처럼 아직 열려 있는 난제죠. Lean에서 `W (n + 1)`은 앞 항을 다음 소수의 자릿수만큼 왼쪽으로 밀고 그 소수를 더하며(`23`에 `5`를 붙이면 $23 \times 10 + 5 = 235$), `SWInfinitude`는 어떤 `N` 뒤에도 소수 항이 또 나온다고 선언합니다.

~~~lean
noncomputable def W : ℕ → ℕ
  | 0 => 0
  | n + 1 => 10 ^ digitsLen (Nat.nth Nat.Prime n) * W n + Nat.nth Nat.Prime n

def SWInfinitude : Prop := ∀ N : ℕ, ∃ n : ℕ, N < n ∧ (W n).Prime
~~~

On-Line Encyclopedia of Integer Sequences(OEIS) [A046035](https://oeis.org/A046035)에 알려진 소수 항은 인덱스 1, 2, 4, 128, 174, 342, 435, 1429 여덟 개뿐입니다. [MathWorld의 소수 추정(probable prime) 탐색 표](https://mathworld.wolfram.com/IntegerSequencePrimes.html)(2025년 11월 29일 기준)에도 인덱스 400만까지 새 후보가 없고, 연구 계획의 별도 확률 모형상 추가 소수 항 기대값이 1에 닿으려면 인덱스가 $10^{10}$–$10^{12}$ 규모까지 가야 합니다. 무작정 계산 탐색은 접고, 계산은 분포 가정 점검에만 쓰기로 했습니다.

끝까지 못 풀 난제에 AI를 밤새 돌려 놓으면 뭐가 남을까요? Continuous AI 워크플로로 에이전트가 밤새 새 전략을 시도해 초안 PR을 열고, Continuous Integration(CI)과 Lean 커널이 빌드와 공리 감사를 자동 판정하게 했습니다. 최종 정리가 닫히지 않아도 네 가지 산출물이 쌓이게 목표를 다시 잡았죠. (1) 정의·점화식·합동식 형식화, (2) 전략별 핵심 미해결 보조명제, (3) 명시된 가정 아래 조건부 정리, (4) 실패한 전략과 반례를 모은 장부입니다.

> 진척은 정리 개수보다 외부 가정 축소, 미해결 함의의 해결, 잘못된 전략의 배제로 평가한다.

연구 계획에서는 필요한 분포 추정을 리만 가설이나 그 일반화에서 얻을 수 있는지도 따져 봤지만, 기록 시점까지 리만 가설에서 `SWInfinitude`로 이어지는 함의는 확보하지 못했습니다.

### 컴파일은 통과했는데, 전제가 거짓이었다

증명된 라이브러리에서는 미완성 구멍(`sorry`)과 새 공리를 금지했습니다. 대신 아직 못 푼 외부 가정은 `def … : Prop`으로 이름을 붙여, 조건부 정리가 함수 인자처럼 **명시적으로 받아 쓰게** 했죠. 대표 예인 `IntervalOneRunsAll`은 직관적으로 "충분히 큰 구간 $[x, 3x]$ 안에 10과 서로소인 모든 $m \ge 2$에 대해 $m$으로 나눈 나머지가 1인 연속 소수 $m$개가 존재한다"는 가정입니다([문헌 검토](https://github.com/Maokami/smarandache-wellin-lean/blob/8d4c3a5/docs/literature/2026-11-11-maynard-general-q1.md)에서 소수 분포에 관한 Maynard 정리 3.3 증명 단계로부터 유도). 이 가정 `h`를 넣으면 어떤 유한 소수 집합 `S`도 피하는 항이 무한히 많음을 Lean이 증명합니다.

~~~lean
/-- 가정: `10` 과 서로소인 모든 `m ≥ 2` 에 대해 `IntervalOneRuns m`. 증명하지 않는다. -/
def IntervalOneRunsAll : Prop :=
  ∀ m : ℕ, 2 ≤ m → m.Coprime 10 → IntervalOneRuns m

theorem avoid_finset_of_intervalOneRunsAll
    (h : IntervalOneRunsAll) (S : Finset ℕ)
    (hS : ∀ q ∈ S, q.Prime) (N : ℕ) :
    ∃ n : ℕ, N < n ∧ ∀ q ∈ S, ¬ q ∣ W n
~~~

여기서 뼈아픈 사실을 하나 배웠습니다. **전제가 거짓이어도 조건부 정리는 멀쩡히 컴파일 초록불을 통과한다** 는 점이었죠. 소수 셋을 한꺼번에 피하려고 세운 창 조건 `WindowBlocks3 q r s`(WB3)가 딱 그랬습니다. 연속 소수 7, 11, 13이면 `B n = 711`, `B (n + 1) = 1113`, `B3 n = 71113` 중 어느 것도 `q`, `r`, `s`로 나뉘지 않는 시작 위치 `n`이 끝없이 나온다는 가정인데요. 이를 받는 `avoid_three_of_windowBlocks3`는 빌드와 공리 감사를 깔끔하게 통과했습니다.

그런데 바로 같은 [PR #11](https://github.com/Maokami/smarandache-wellin-lean/pull/11) 안에서 세 소수 중 `3`이 끼면 WB3 자체가 거짓이라는 반증까지 같이 나왔습니다. 십진 이어 붙이기는 3으로 나눈 나머지에서 자릿수 덧셈과 같고, 3이 아닌 소수의 나머지는 1 아니면 2뿐이라 이웃 둘이 다르면 쌍(`711`)이, 셋이 같으면 세 조각 합이 무조건 3의 배수가 되거든요. 맨 앞 $n = 0$에서는 `23, 35, 235`가 모두 3으로 안 나뉘지만, Lean 보조정리는 $n \ge 3$부터 세 블록 중 하나가 반드시 3의 배수임을 보여 '임의로 큰 $n$'을 원천 봉쇄합니다. 컴파일 통과가 전제의 참을 보장하지 않는다는 걸 확인하고, WB3 전략은 바로 폐기했습니다.

~~~lean
theorem not_windowBlocks3_of_three {q r s : ℕ}
    (h3 : 3 = q ∨ 3 = r ∨ 3 = s) : ¬ WindowBlocks3 q r s
~~~

### 작은 소수를 다 피한다고 소수가 되진 않는다

부분 조건과 최종 목표 사이의 간극도 짚어야 했습니다. 어떤 유한 소수 집합 `S`든 다 피한다고 해서 소수가 나오진 않거든요. `S = {2, 3, 5}`를 피하는 합성수는 $7 \cdot 11 = 77$처럼 쉽게 만들 수 있습니다. 연속 소수 둘을 곱한 `primePairProduct`를 Lean에 적어 보니, 모든 항이 합성수인데도 어떤 유한 소수 집합이든 결국 다 피해 갑니다. 즉 **일반 수열에서는** 유한 집합 회피만으로 소수성을 얻을 수 없고, Smarandache–Wellin 수열 자체의 성질로 그 간극을 메울 수 있는지는 별개 문제입니다.

~~~lean
noncomputable def primePairProduct (n : ℕ) : ℕ :=
  Nat.nth Nat.Prime n * Nat.nth Nat.Prime (n + 1)

theorem primePairProduct_not_prime (n : ℕ) : ¬ (primePairProduct n).Prime

theorem primePairProduct_avoid_finset
    (S : Finset ℕ) (hS : ∀ q ∈ S, q.Prime) (N : ℕ) :
    ∃ n : ℕ, N < n ∧ ∀ q ∈ S, ¬ q ∣ primePairProduct n
~~~

Lean 바깥의 오류도 따로 잡았습니다. 문헌 대조에서 Maynard 정리 적용 예의 `ε = 1`이 범위를 $q \le 1$로 좁혀 $q = 3$을 못 쓰게 만드는 오류와 출처 없는 지수 형태를 걸러 냈고, [보조정리 장부](https://github.com/Maokami/smarandache-wellin-lean/blob/8d4c3a5/docs/lemma-ledger.md)에 각 명제를 추측·계산상 지지·자연어 증명·Lean 검증·반례 발견·보류로 나눠 기록했습니다.

### 블루프린트 의존 지도와 밤새 쌓이는 PR

![Smarandache–Wellin 의존 그래프. 조건부 회피 정리와 무한성 추측까지 남은 문제를 보여 줍니다.](images/sw-blueprint-dep-graph.webp#wide "블루프린트 의존 관계 (8d4c3a5, 일반 정의 7개 생략)")

못 푸는 문제일수록 어디까지 증명됐고 어디가 비어 있는지 지도가 필요합니다. 자연어 정리와 Lean 선언을 묶는 **Lean Blueprint** 의존 그래프(56개 중 일반 정의 7개 생략)를 보면 전체 지형이 한눈에 들어오죠. 청록색은 Lean 증명 결과(조건부 Q1은 `IntervalOneRunsAll`을 인자로 받음), 주황색은 미해결 문제(가정 없는 Q1, 나머지 분포 Q2, 큰 소수 곱 배제 Q4 및 무한성 추측까지의 계획선)입니다. 파란 점선 테두리는 이름 붙인 가정, 회청색 점선 테두리는 문헌 결과, 점선·실선 화살표는 각각 진술·증명 의존을 나타냅니다.

자동화에서도 저자와 검증자를 갈랐습니다. Continuous AI 에이전트는 초안 PR이나 리뷰 의견만 내고, CI가 빌드와 공리 감사를 판정했죠. Smarandache–Wellin에서는 에이전트가 연 PR 5건을 검토 후 병합했고, 샌드박스 도구 누락으로 진행 댓글만 남긴 첫 시험 실행은 완료 표식이 없어 실패 처리했습니다. Copeland–Erdős의 공개 CI도 빌드·공리 감사·소스 목록과 조합 검사·정규성 예제를 돌리고, AI 검토 워크플로는 수동 실행용으로만 뒀습니다.

---

## 수학에서 프로덕션 코드로 돌아오며

먼저 솔직하게 선을 긋고 싶습니다. **프로덕션 코드 전체를 Lean으로 증명하자는 얘기가 아닙니다.** 저도 AI 코드 리뷰 병목의 완성된 해답을 알고 있는 건 아니거든요. 수학은 명세가 완벽히 닫혀 있는 특수한 세계고, 실제 서비스 코드는 요구사항 자체가 모호해서 훨씬 어렵습니다. 보장 수준도 다릅니다. Lean 커널은 정의·공리 아래 증명 항의 타입을 연역적으로 검사하지만, 프로덕션 테스트와 골든 비교는 실행해 본 사례에서 얻는 경험적 근거니까요.

그럼에도 회사 블로그의 [AI를 어떻게 쓰고 있는지에 관한 글]({{< ref "/posts/how-we-use-ai" >}})—에이전트가 PR을 빨리 올릴수록 사람이 계획(`plan.md`)과 테스트 변경에 집중하는 흐름—과 맞물리는 실무 힌트 세 가지가 뚜렷하게 남았습니다.

1. **구현 전에 계약(스펙)을 먼저 고정하기:** 컴파일러 최적화 PR이라면 사람이 지원 입력 범위와 오버플로 의미를 먼저 합의한 뒤 에이전트에게 구현을 맡깁니다.
2. **초록불만 믿지 말고 검사기·테스트의 구멍 점검하기:** CI가 통과해도 기대값 완화, 테스트 스킵, 과도한 모의 객체(mock)가 숨어 있을 수 있으니 이런 변경은 별도 승인을 거칩니다.
3. **컴파일·테스트가 통과해도 전제가 현실과 맞는지 사람이 확인하기:** 깨지는 가정을 깔거나 요구사항 일부만 검사하는 테스트는 초록불이 떠도 소용없습니다.

| Lean 프로젝트에서 | 프로덕션 코드에서 |
|---|---|
| 정리 진술 (`copelandErdos_normal` 타입) | 리뷰할 명세, 인터페이스 계약, 검사할 속성 |
| 커널의 증명 항 타입 검사 | 정적 타입 검사(규칙 확인) + 테스트·골든(실행 사례 근거) |
| 비공개 선언까지 포함한 공리 감사 | 건너뛴 테스트, mock, 우회 경로 감사 |
| 거짓 전제(`WindowBlocks3`)·부분 회피(`primePairProduct`) | 현실에서 깨지는 전제를 둔 테스트, 요구사항 일부만 검사하는 테스트 |
| 블루프린트 미해결 노드·초안 PR 분리 | 미해결 항목을 드러내는 설계 문서, 에이전트 권한 경계와 테스트 리뷰 |

설계 검증(Design Verification, DV)팀의 [칩 검증에서 정답의 출처를 다룬 글]({{< ref "/posts/chip-verification-ground-truth" >}})도 같은 이야기입니다. 설계와 레퍼런스 모델이 같은 잘못된 명세를 구현하면 둘이 똑같은 오답을 낼 수 있으니, 그 명세를 거치지 않은 PyTorch 원본 모델 실행(최상위 골든)과 비교해야 실행한 입력에서 명세 오류를 잡아낼 수 있죠. Lean에서도 초록불 뒤에 남은 일은 같았습니다. Copeland–Erdős에서는 정의를 1946년 논문과 대조했고, Smarandache–Wellin에서는 가정을 문헌과 반례로 두드려 봤습니다.

---

## 마치며

같은 소수열에 AI 에이전트와 Lean 4를 붙여 보니, 하나는 1946년 고전 정리에 초록불을 띄웠고 다른 하나는 미해결 난제 앞에서 조건부 정리와 반증, 빈자리 지도를 남겼습니다. 1,700만 줄짜리 증명이든 에이전트가 밤새 올린 PR이든, 결과를 믿는 태도는 비슷합니다. 결정적인 검증은 컴파일러와 CI에 단단히 맡기고, 사람은 계약이 의도와 맞는지, 검사기에 구멍은 없는지, 세워 둔 전제가 현실에서도 참인지 끝까지 의심해 보는 것입니다.

## 참고 및 재현

각 저장소의 고정 커밋에서 `lake build`를 실행하면 그대로 재현할 수 있습니다.

- **Copeland–Erdős (`f6652f9`)**: [저장소](https://github.com/Maokami/copeland-erdos-lean/tree/f6652f95faac01eee9f0693ecb0065cb1dd1a9a9) · [증명 지도](https://github.com/Maokami/copeland-erdos-lean/blob/f6652f9/docs/proof-map.md) · [RealBridge](https://github.com/Maokami/copeland-erdos-lean/blob/f6652f9/CopelandErdos/Normality/RealBridge.lean#L34-L66) · [공리 감사](https://github.com/Maokami/copeland-erdos-lean/blob/f6652f9/CopelandErdosAudit.lean#L45-L69) (`lake env lean CopelandErdosAudit.lean`) · [원본 도식](images/copeland-erdos-proof-map.webp)
- **Smarandache–Wellin (`8d4c3a5`)**: [저장소](https://github.com/Maokami/smarandache-wellin-lean/tree/8d4c3a560645618e3f1f7183913c19337b878053) · [조건부 정리 (`Interval.lean`)](https://github.com/Maokami/smarandache-wellin-lean/blob/8d4c3a5/SmarandacheWellin/Interval.lean#L111-L123) · [WB3 반증 (`Avoid.lean`)](https://github.com/Maokami/smarandache-wellin-lean/blob/8d4c3a5/SmarandacheWellin/Avoid.lean#L392-L422) · [문헌 검토](https://github.com/Maokami/smarandache-wellin-lean/blob/8d4c3a5/docs/literature/2026-11-05-shiu-bft-maynard.md) · [원본 도식](images/sw-blueprint-dep-graph.webp)

## HyperAccel 채용

AI 인프라, 컴파일러, 형식 검증에 관심이 있다면 [HyperAccel 채용 사이트](https://hyperaccel.career.greetinghr.com/ko/guide)에서 공개 공고를 확인해 보세요.

[^models]: 설계 역할은 정리 계약을 정리했고 구현 역할은 그 계약을 Lean으로 옮겼습니다. 모델과 실행 설정은 [고정 커밋의 운영 기록](https://github.com/Maokami/copeland-erdos-lean/blob/f6652f9/docs/continuous-ai-adoption.md)에 있습니다.
[^rh]: [Lean verification of the Riemann Hypothesis — Joint statement by the Lean FRO and the Mathlib Initiative](https://leanprover-community.github.io/blog/posts/riemann-hypothesis/) (2026-11-21).
[^news]: AI 사용에 관한 출처는 [The Next Web 보도](https://thenextweb.com/news/lean-mathlib-certify-riemann-hypothesis-proof-alpoge-claude)입니다.
