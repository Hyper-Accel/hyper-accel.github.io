---
date: '2026-12-10T10:00:00+09:00'
title: 'AI가 쓴 증명을 믿는 법: 소수 두 줄과 Lean 커널'
cover:
  image: "images/cover.webp"
  alt: "Lean 4가 십진 정규성 증명과 조건부 정리·반증을 검사합니다. 소수 항 무한성 추측은 미해결입니다."
  caption: ""
  relative: true
authors: [Jaeho Choi]
tags: ["Lean4", "Math", "Formal Verification", "AI Agents", "Theorem Proving", "Mathlib", "Prime Numbers", "Continuous AI"]
categories: ["Engineering Culture"]
summary: "AI 에이전트와 Lean 4로 Copeland–Erdős 상수의 십진 정규성을 증명하고, Smarandache–Wellin 소수의 무한성 문제에서 조건부 결과를 형식화했습니다."
description: "AI 에이전트와 Lean 4로 소수를 이어 붙인 두 문제를 형식화한 기록입니다. 완전 증명, 조건부 정리, 실패 기록, 공리 감사를 거쳐 AI가 쓴 코드의 리뷰 문제로 이어 갑니다."
keywords: ["Lean 4", "형식 검증", "AI 에이전트", "Copeland–Erdős", "Smarandache–Wellin", "정규수", "Lean Blueprint", "axiom audit"]
comments: true
---

안녕하세요, HyperAccel Compiler팀 최재호입니다.

증명을 담은 Lean 라이브러리가 1,700만 줄이라면, 무엇을 확인해야 할까요?

2026년 11월 20일, Levent Alpöge가 Riemann Hypothesis(RH), 즉 리만 가설의 증명을 Lean 라이브러리로 공개했습니다. 보도에 따르면 AI의 도움을 받아 만들었습니다.[^news] 다음 날 Lean Focused Research Organization(Lean FRO)과 Mathlib Initiative는 공동 성명에서 라이브러리 규모를 1,700만 줄로 밝히고 진술과 증명이 모두 옳다고 확인했습니다.[^rh]

검사는 두 갈래였습니다. 정리의 진술을 이미 검토된 Mathlib의 리만 가설 진술과 두 도구로 대조했고, 내보낸 증명은 Lean과 독립 검사기로 다시 검사했습니다. Mathlib은 Lean 커뮤니티가 함께 만드는 수학 라이브러리입니다.

Lean의 커널(kernel)은 주어진 정의와 공리 아래에서 증명 항의 타입이 선언된 명제와 맞는지 검사합니다. 그 명제가 우리가 증명하려던 내용을 담는지는 사람이 확인합니다. 이 글의 코드는 두 Lean 4·Mathlib 저장소에서 옮긴 발췌로, 일부 증명 본문과 실행 문맥은 생략했습니다.

AI 에이전트와 함께 소수를 차례로 이어 붙여 두 문제를 다뤘습니다. 하나는 이어 붙인 소수점 아래 숫자열의 정규성을 끝까지 증명했고, 다른 하나는 이어 붙인 정수의 소수성에 관한 열린 문제에서 조건부 결과와 반례를 얻었습니다. 두 과정에서 무엇을 기계로 검사하고 무엇을 사람이 검토했는지 살펴보겠습니다.

---

## 끝까지 닫아 본 증명: 0.2357111317…

### 소수를 이어 붙인 수와 문자열 검색

소수를 작은 것부터 이어 붙이면 `0.2357111317192329…`라는 실수가 나옵니다. 이 수를 Copeland–Erdős 상수라고 부릅니다. 1946년 Copeland와 Erdős는 이 수가 십진법에서 정규수(normal number)임을 증명했습니다. [1946년 논문](https://doi.org/10.1090/S0002-9904-1946-08657-7)

정규성은 문자열 검색으로 설명할 수 있습니다. 길이 $k$가 양수인 모든 숫자 패턴에 대해, 앞 $M$자리 안에서 출현 횟수를 세고 $M$으로 나눕니다. 겹치는 출현도 셉니다. 예를 들어 `111`에는 `11`이 두 번 나옵니다. $M \to \infty$에서 이 비율이 모든 패턴에 대해 $10^{-k}$로 수렴하면 십진 정규수입니다.

이 고전 정리로 증명 과정의 어디까지 AI 에이전트에 맡길 수 있는지 살펴봤습니다. 무엇을 먼저 고정하고 무엇을 따로 검사해야 하는지가 질문이었습니다.

### 명세가 곧 계약입니다

Lean은 $b$진법의 한 자리를 `Fin b`(0부터 $b-1$까지)로, 명제를 `Prop`으로 표현합니다. 아래 정의에서 `d`는 숫자열이고 `w`는 길이 `k`인 패턴입니다. `Tendsto … atTop (𝓝 …)`는 $M$이 커질 때 지정된 값으로 수렴한다는 뜻입니다.

~~~lean
def NormalDigits {b : ℕ} (d : ℕ → Fin b) : Prop :=
  ∀ k : ℕ, 0 < k → ∀ w : Fin k → Fin b,
    Tendsto (fun M ↦ (Words.occurrenceCount (List.ofFn w)
      (List.ofFn (fun i : Fin M ↦ d i)) : ℝ) / (M : ℝ))
      atTop (𝓝 (1 / (b : ℝ) ^ k))
~~~

다음 코드는 최종 정리입니다. `NormalInBase`는 $[0,1)$의 실수 `x`에 대해 표준 $b$진 전개가 정규라는 뜻입니다. `theorem` 선언에서 콜론 뒤의 `NormalInBase 10 copelandErdos`가 증명할 진술입니다. 그 아래는 증명에 쓰인 보조정리를 호출합니다.

~~~lean
def NormalInBase (b : ℕ) [NeZero b] (x : ℝ) : Prop :=
  0 ≤ x ∧ x < 1 ∧ NormalDigits (Real.digits x b)

noncomputable def copelandErdos : ℝ := Real.ofDigits (Digits.primeDigits 10 (by decide))

theorem copelandErdos_normal : NormalInBase 10 copelandErdos :=
  normalInBase_of_normalDigits (by decide) _ (normalDigits_primeDigits 10 (by decide))
~~~

개발자 눈으로 보면 이 타입 시그니처가 API 계약입니다. 최종 진술에서 확인할 점은 네 가지입니다. [증명 지도](https://github.com/Maokami/copeland-erdos-lean/blob/f6652f9/docs/proof-map.md)

- 겹치는 출현까지 세는가
- 분모가 전체 접두사 길이 $M$인가
- 소수 중간에서 자르는 경우를 포함해 모든 접두사 길이를 따라 $M \to \infty$에서 수렴하는가
- 실제 실수의 표준 십진 전개와 일치하는가

`2357`은 소수 7의 끝에서 자른 접두사입니다. `23571`은 다음 소수 11의 첫 자리에서 끊습니다. 증명은 두 번째처럼 소수 중간에서 자른 접두사도 다룹니다.

### 계약을 먼저 고정하고 맡겼습니다

![Copeland–Erdős 증명 지도. 예외 자릿수에서 전체 접두사와 표준 전개의 정규성으로 이어집니다.](images/copeland-erdos-proof-map.webp#wide "예외 자릿수 비율 → 전체 접두사 → 표준 전개 (f6652f9)")

먼저 4차 모멘트로 패턴 빈도가 크게 어긋나는 숫자열이 드물다는 것을 보입니다. Chebyshev 하한은 전체 자릿수의 하한을 줍니다. 이를 이용해 예외에 속하는 자릿수의 비율이 0으로 간다는 것을 보입니다. Bertrand 공준은 다음 소수 블록 하나의 길이가 전체 접두사에 비해 작아짐을 보이는 데 쓰입니다. 그림에 표시한 Mathlib 재사용 결과는 이 두 소수 분포 정리입니다. [그림 원본](images/copeland-erdos-proof-map.webp) · [증명 지도 소스](https://github.com/Maokami/copeland-erdos-lean/blob/f6652f9/docs/proof-map.md)

설계 에이전트는 종이 증명과 선언의 가정·양화사를 정리했습니다. 구현 에이전트는 모듈 하나씩 맡아 Lean으로 옮겼습니다.[^models] 사람은 증명할 목표와 완료 기준을 정했습니다.

구현 에이전트에는 담당 파일과 변경할 수 없는 정리 계약을 줬습니다. 가정을 추가하거나 결론을 약화하거나 정의를 바꾸려면 계약부터 다시 검토해야 합니다. 완료 기준에는 Lean 빌드, 공리 감사, 정의와 종이 증명의 의미 대조를 넣었습니다. 예외 단어 세기는 모듈 구현에 맡겼고, 소수 경계에서 모든 접두사로 옮길 때 필요한 조건은 따로 대조했습니다. [구현 계획](https://github.com/Maokami/copeland-erdos-lean/blob/f6652f9/docs/implementation-plan.md) · [최종 검증 기록](https://github.com/Maokami/copeland-erdos-lean/blob/f6652f9/docs/verification-complete.md)

### 함정 하나: 거꾸로 된 API

마지막 단계에서 문제가 하나 있었습니다. 지금까지 증명한 것은 숫자 스트림의 정규성입니다. 최종 진술은 실수 `copelandErdos`의 표준 십진 전개에 대한 것입니다. 둘을 이으려면 "숫자열로 만든 실수의 전개를 다시 읽으면 원래 숫자열이 나온다"가 필요합니다.

Mathlib의 `Real.ofDigits_digits`는 `ofDigits (digits x b) = x`를 보장합니다. 반대 방향인 `Real.digits (Real.ofDigits d) b = d`에는 조건이 필요합니다. $[0,1)$ 안에서도 `0.24999… = 0.25000…`처럼 같은 값을 두 방식으로 쓸 수 있기 때문입니다. 표준 전개는 9가 끝없이 이어지는 쪽을 택하지 않습니다.

직렬화에서도 `decode (encode x) = x`와 `encode (decode s) = s`에는 각각 조건이 필요합니다. 정규 숫자열에서는 아무리 뒤에서도 0이 다시 나와 원래 숫자열을 복원할 수 있습니다. `digits_copelandErdos`는 `Real.digits copelandErdos 10 = Digits.primeDigits 10 (by decide)`를 보장합니다. [RealBridge 구현](https://github.com/Maokami/copeland-erdos-lean/blob/f6652f9/CopelandErdos/Normality/RealBridge.lean#L34-L66)

### 함정 둘: 검사기도 검사해야 합니다

Lean에서 `axiom`으로 선언한 명제는 증명 없이 전제로 쓸 수 있습니다. 그 공리를 사용하는 증명 항도 커널의 타입 검사를 거칩니다. 그래서 커널 검사에 더해 증명이 실제로 어떤 공리에 의존하는지 감사했습니다.

아래는 감사 명령에서 환경을 읽는 부분부터 실패 처리까지 옮긴 발췌입니다. `collectAxioms`는 다른 선언을 거쳐 사용하는 공리까지 전이적으로 모읍니다. 허용 목록 밖의 공리가 발견되면 `throwError`로 실패합니다. 별도의 소스 목록 검사는 라이브러리 파일이 루트와 감사 파일의 import에 모두 들어 있는지 확인합니다. [감사 소스](https://github.com/Maokami/copeland-erdos-lean/blob/f6652f9/CopelandErdosAudit.lean#L45-L69) · [소스 목록 검사](https://github.com/Maokami/copeland-erdos-lean/blob/f6652f9/scripts/check_lean_inventory.py)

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

임시 비공개 공리 `auditCoverageProbe`와 그 공리를 쓰는 정리를 넣어 보니 감사가 두 선언을 모두 지목하고 종료 코드 1로 실패했습니다. Lean 4.35의 일반 `import`로는 비공개 선언이 드러나지 않아, 감사 파일은 각 소스를 `import all`로 읽습니다. [음성 검사 기록](https://github.com/Maokami/copeland-erdos-lean/blob/f6652f9/docs/verification-m0-m1a.md#L40-L53)

최종 검증 출력은 다음과 같습니다.

~~~text
Lean inventory passed: 23 library source(s), root and audit connected
Axiom audit passed: 24 modules, 472 declarations; axioms: [Quot.sound, Classical.choice, propext]
Build completed successfully (2895 jobs).
~~~

감사 범위는 라이브러리 소스 23개와 루트 모듈입니다. 472는 비공개 보조정리와 Lean이 자동 생성한 선언을 포함한 선언 수이고, 2,895는 Mathlib 의존성을 포함한 빌드 작업 수입니다. [최종 검증 로그](https://github.com/Maokami/copeland-erdos-lean/blob/f6652f9/docs/verification-complete.md#L24-L52)

### 자리 빈도에서 접두사의 소수성으로

첫 프로젝트는 Copeland–Erdős 상수의 십진 정규성을 증명했습니다. 이제 같은 소수열을 정수 접두사로 읽고, 그 접두사 자체가 언제 소수인지 살펴봅니다. 열린 문제에서도 어디까지 검증했는지 기록할 수 있습니다.

---

## 같은 소수, 아직 아무도 못 푼 문제: 2, 23, 235, 2357

### 이어 붙인 정수 중 소수는 몇 개인가

소수를 이어 붙이되, 이번에는 정수로 읽습니다. 2, 23, 235, 2357, 235711, …이 나옵니다. 이 수열을 Smarandache–Wellin 수열이라고 부릅니다. 이 중 소수인 항이 무한히 많은지는 아직 아무도 모릅니다.

`W n`은 처음 `n`개 소수를 이어 붙인 수입니다. `W (n+1)`은 지금까지의 수를 다음 소수의 자릿수만큼 십진 자리 이동한 뒤 그 소수를 더합니다. 23에 5를 붙이면 $23 \times 10 + 5 = 235$입니다. `SWInfinitude`의 `∀ N, ∃ n`과 `N < n`은 어느 인덱스를 넘어도 소수 항을 하나 더 찾을 수 있다는 뜻입니다.

~~~lean
noncomputable def W : ℕ → ℕ
  | 0 => 0
  | n + 1 => 10 ^ digitsLen (Nat.nth Nat.Prime n) * W n + Nat.nth Nat.Prime n

def SWInfinitude : Prop := ∀ N : ℕ, ∃ n : ℕ, N < n ∧ (W n).Prime
~~~

On-Line Encyclopedia of Integer Sequences(OEIS)의 A046035는 소수 항의 인덱스로 1, 2, 4, 128, 174, 342, 435, 1429를 열거합니다. MathWorld의 소수 추정(probable prime) 탐색 표는 2025년 11월 29일 기준으로 인덱스 400만까지 새 후보가 보고되지 않았다고 기록합니다. 연구 계획의 별도 확률 모형에서는 인덱스가 대략 $10^{10}$–$10^{12}$ 규모에 이를 때까지 추가 소수 항의 누적 기대 개수가 1 정도입니다. 이 프로젝트에서는 계산을 분포 가정 점검에 썼습니다. [OEIS A046035](https://oeis.org/A046035) · [MathWorld 탐색 표](https://mathworld.wolfram.com/IntegerSequencePrimes.html) · [연구 계획 §2](https://github.com/Maokami/smarandache-wellin-lean/blob/8d4c3a5/docs/research-plan.md#L19-L33)

### 증명할 수 없을 때 무엇을 만드는가

메르센 수에도 소수인 항이 무한히 많은지는 열린 문제입니다. 이 프로젝트는 Smarandache–Wellin의 무한성 추측을 목표로 두고, 검증할 수 있는 부분 결과와 실패 기록을 네 가지 산출물로 정했습니다. [메르센 소수 목록](https://www.mersenne.org/primes/)

1. 정의, 점화식, 합동식 구조의 Lean 형식화
2. 여러 증명 전략과 각 전략의 핵심 미해결 보조명제의 정확한 서술
3. 명시된 가정 아래의 조건부 정리
4. 실패한 전략, 반례, 논리적 간극의 기록

진척을 재는 기준도 바꿨습니다.

> 진척은 정리 개수보다 외부 가정 축소, 미해결 함의의 해결, 잘못된 전략의 배제로 평가한다.

연구 계획은 증명에 필요한 분포 추정을 먼저 특정하고, 리만 가설이나 그 일반화로부터 얻을 수 있는지 확인하는 경로도 검토했습니다. 계획에 기록된 시점까지 리만 가설에서 무한성 추측으로 이어지는 함의는 확보하지 못했습니다. [연구 계획 §4](https://github.com/Maokami/smarandache-wellin-lean/blob/8d4c3a5/docs/research-plan.md#L45-L57)

### 가정에 이름을 붙입니다

열린 명제는 Lean에서 `def … : Prop`으로 서술할 수 있습니다. `SWInfinitude`가 그 예입니다. 조건부 정리는 필요한 가정을 명시적 인자로 받습니다. 미해결 보조정리의 상태와 근거는 장부에 기록합니다. 라이브러리의 증명된 정리를 선언할 때는 증명 항 대신 쓰는 `sorry`나 새 공리를 금지합니다. [보조정리 장부](https://github.com/Maokami/smarandache-wellin-lean/blob/8d4c3a5/docs/lemma-ledger.md) · [저장소 규칙](https://github.com/Maokami/smarandache-wellin-lean/blob/8d4c3a5/AGENTS.md)

10과 서로소인 $m \ge 2$를 고정합니다. 충분히 큰 모든 자연수 $x$에 대해 $[x,3x]$ 안에 연속한 소수 $m$개가 있고, 각각을 $m$으로 나눈 나머지가 1이라는 것이 `IntervalOneRuns m`입니다. `IntervalOneRunsAll`은 그런 모든 $m$에 대해 이 명제를 요구합니다. 저장소의 문헌 검토는 Maynard 정리 3.3의 증명 중 구간 안에서 소수를 세는 단계에서 이 가정을 유도합니다. Lean 정리는 이를 첫 인자 `h`로 받습니다. 아래에서 정리의 증명 본문은 생략했습니다. [구간 가정 정의](https://github.com/Maokami/smarandache-wellin-lean/blob/8d4c3a5/SmarandacheWellin/Interval.lean#L111-L123) · [문헌 유도 보고서](https://github.com/Maokami/smarandache-wellin-lean/blob/8d4c3a5/docs/literature/2026-11-11-maynard-general-q1.md)

~~~lean
/-- 가정: `10` 과 서로소인 모든 `m ≥ 2` 에 대해 `IntervalOneRuns m`. 증명하지 않는다. -/
def IntervalOneRunsAll : Prop :=
  ∀ m : ℕ, 2 ≤ m → m.Coprime 10 → IntervalOneRuns m

theorem avoid_finset_of_intervalOneRunsAll
    (h : IntervalOneRunsAll) (S : Finset ℕ)
    (hS : ∀ q ∈ S, q.Prime) (N : ℕ) :
    ∃ n : ℕ, N < n ∧ ∀ q ∈ S, ¬ q ∣ W n
~~~

이 정리는 이 가정 아래에서, 어떤 유한 소수 집합 `S`를 골라도 그 원소로 나눠지지 않는 항이 무한히 많다고 말합니다. 가정이 시그니처에 보이므로, 독자는 무엇이 증명되고 무엇이 빌려 온 것인지 바로 구분할 수 있습니다.

### 거짓 가정 위의 참 정리

소수 세 개짜리 집합을 다루려고 창 조건 `WindowBlocks3 q r s`(WB3)를 세웠습니다. 연속 소수 7, 11, 13을 예로 들면 두 이웃 쌍을 이어 붙인 `B n`과 `B (n+1)`은 711과 1113이고, 세 소수를 붙인 `B3 n`은 71113입니다. WB3는 `q`, `r`, `s` 중 어느 것도 이 세 블록을 나누지 않는 시작 인덱스 `n`을 임의로 크게 고를 수 있다는 가정입니다. 이 가정을 입력으로 받는 `avoid_three_of_windowBlocks3`도 증명했고, 빌드와 공리 감사를 통과했습니다.

그런데 같은 Pull Request(PR)에서 `q`, `r`, `s` 중 3을 포함하면 WB3가 성립하지 않는다는 것도 증명했습니다. 십진 이어 붙이기는 3으로 나눈 나머지에서는 덧셈과 같습니다. 각 소수가 3이 아니면 나머지는 1 또는 2입니다. 이웃의 나머지가 다르면 그 쌍의 합이 3의 배수이고, 셋이 같으면 셋의 합이 3의 배수입니다. 앞의 예에서 711은 3으로 나뉩니다. [PR #11](https://github.com/Maokami/smarandache-wellin-lean/pull/11)

Lean의 보조정리는 $n \ge 3$에서 세 블록 중 하나가 3의 배수임을 보장합니다. $n=0$에서는 23, 35, 235 중 어느 것도 3으로 나뉘지 않습니다. WB3가 요구하는 임의로 큰 $n$은 $n \ge 3$에서 막힙니다. 아래는 반증 정리의 타입입니다. [보조정리와 반증 본문](https://github.com/Maokami/smarandache-wellin-lean/blob/8d4c3a5/SmarandacheWellin/Avoid.lean#L392-L422)

~~~lean
theorem not_windowBlocks3_of_three {q r s : ℕ}
    (h3 : 3 = q ∨ 3 = r ∨ 3 = s) : ¬ WindowBlocks3 q r s
~~~

전제가 거짓이어도 그 전제에서 결론을 이끄는 증명 항의 타입은 맞을 수 있습니다. WB3는 3을 포함한 집합에서 막히므로, 임의의 소수 세 개를 처리하는 전략으로는 폐기했습니다.

### 피하는 것과 소수인 것은 다릅니다

`S = {2, 3, 5}`를 피하는 합성수는 쉽게 만들 수 있습니다. 연속 소수 7과 11을 곱한 $7 \cdot 11 = 77$은 셋 중 어느 것으로도 나뉘지 않습니다. 임의의 유한 소수 집합에서도 두 소수를 그 집합의 모든 원소보다 크게 고르면 됩니다. Lean에서 이 수열은 `primePairProduct`입니다. 아래에는 정의와 두 정리의 진술만 옮겼습니다.

~~~lean
noncomputable def primePairProduct (n : ℕ) : ℕ :=
  Nat.nth Nat.Prime n * Nat.nth Nat.Prime (n + 1)

theorem primePairProduct_not_prime (n : ℕ) : ¬ (primePairProduct n).Prime

theorem primePairProduct_avoid_finset
    (S : Finset ℕ) (hS : ∀ q ∈ S, q.Prime) (N : ℕ) :
    ∃ n : ℕ, N < n ∧ ∀ q ∈ S, ¬ q ∣ primePairProduct n
~~~

이 수열은 어떤 유한 소수 집합도 결국 피하지만 모든 항이 합성수입니다. 따라서 일반 수열에서 유한 소수 집합 회피만으로는 소수성을 얻을 수 없습니다. Smarandache–Wellin 수열 자체에서 회피 성질과 소수성을 이을 수 있는지는 별개의 질문입니다. [블루프린트의 반례 범위](https://github.com/Maokami/smarandache-wellin-lean/blob/8d4c3a5/blueprint/src/content.tex#L520-L531)

### Lean 밖의 오류를 장부에 남깁니다

문헌을 대조하면서 Maynard 정리 적용 예의 `ε = 1`을 고쳤습니다. 그 값을 대입하면 정리의 범위 조건이 $q \le 1$로 좁아져 예의 $q=3$을 쓸 수 없습니다. 작업 지시에 적힌 지수 형태도 검토한 문헌에서는 출처를 찾지 못했습니다. [문헌 검토 보고서](https://github.com/Maokami/smarandache-wellin-lean/blob/8d4c3a5/docs/literature/2026-11-05-shiu-bft-maynard.md)

장부에는 각 명제의 상태를 추측, 계산상 지지, 자연어 증명, Lean 검증, 반례 발견, 보류로 기록합니다. 계산 결과가 맞아떨어진 경우에는 어떤 근거를 얻었는지 계산상 지지 항목에 남깁니다.

### 블루프린트와 Continuous AI: 저자와 검증자를 나눕니다

![Smarandache–Wellin 의존 그래프. 조건부 회피 정리와 무한성 추측까지 남은 문제를 보여 줍니다.](images/sw-blueprint-dep-graph.webp#wide "블루프린트 의존 관계 (8d4c3a5, 일반 정의 7개 생략)")

Lean Blueprint는 자연어 정리와 Lean 선언을 연결하는 문서입니다. 위 그림은 56개 항목 중 일반 정의 7개를 생략했습니다. 청록색은 Lean에서 증명한 결과입니다. 그중 일반 유한 집합 회피(Q1)는 `IntervalOneRunsAll`을 인자로 받는 조건부 정리입니다. 주황 Q1은 그 가정 없이 풀어야 할 문제입니다. 주황 Q2는 나머지 분포, Q4는 큰 소수들의 곱 배제입니다. 주황 노드 사이의 선은 무한성 추측에 이르는 계획상의 의존 관계입니다. 파란 점선 테두리는 이름 붙인 가정, 회청색 점선 테두리는 문헌 결과를 나타냅니다. 점선 연결선은 진술 의존, 실선 연결선은 증명 의존을 나타냅니다. [그림 원본](images/sw-blueprint-dep-graph.webp) · [조건부 Q1](https://github.com/Maokami/smarandache-wellin-lean/blob/8d4c3a5/blueprint/src/content.tex#L701-L708) · [열린 Q1·Q2·Q4](https://github.com/Maokami/smarandache-wellin-lean/blob/8d4c3a5/blueprint/src/content.tex#L742-L785)

이 저장소는 변경마다 Continuous Integration(CI)으로 빌드와 검사를 자동화합니다. Continuous AI 워크플로에서는 에이전트가 코드를 쓰거나 의견을 남기고, Lean 커널과 CI가 정해진 규칙대로 결과를 판정합니다.

보조정리 탐색 워크플로는 초안 PR을 열도록 구성했습니다. `main`에 병합하려면 상태 검사 통과와 승인 1건을 요구하며, 관리자 예외가 있습니다. 에이전트가 연 PR 다섯 건은 저장소 소유자가 병합했습니다. 첫 시험 실행은 샌드박스 도구가 없어 진행 상태 댓글만 남겼습니다. 운영 기록은 완료 표식이 없는 그 실행을 실패로 판정했습니다. [운영 기록과 관리자 예외](https://github.com/Maokami/smarandache-wellin-lean/blob/8d4c3a5/docs/tooling/2026-11-06-continuous-ai-adoption.md#L13-L34) · [#4](https://github.com/Maokami/smarandache-wellin-lean/pull/4) · [#11](https://github.com/Maokami/smarandache-wellin-lean/pull/11) · [#16](https://github.com/Maokami/smarandache-wellin-lean/pull/16) · [#23](https://github.com/Maokami/smarandache-wellin-lean/pull/23) · [#24](https://github.com/Maokami/smarandache-wellin-lean/pull/24)

Copeland–Erdős의 AI 검토 워크플로는 수동 실행용입니다. 2026년 12월 10일 조회 시점에 공개 실행 기록은 0건이었습니다. 공개 CI는 Lean 빌드, 공리 감사, 소스 목록과 조합 계산 검사, 공개 정규성 예제를 실행합니다. [수동 워크플로 실행 이력](https://github.com/Maokami/copeland-erdos-lean/actions/workflows/continuous-ai-proof-review.yml) · [공개 CI](https://github.com/Maokami/copeland-erdos-lean/blob/f6652f9/.github/workflows/ci.yml#L40-L59)

---

## 수학에서 프로덕션 코드로

### 병목은 리뷰로 옮겨 갔습니다

회사 블로그에서 에이전트가 PR을 빨리 열수록 리뷰 대기열이 길어지는 문제를 다뤘습니다. 글에서 제안한 방식은 사람이 계획 문서(`plan.md`)와 새 테스트 또는 테스트 변경을 리뷰하고, 테스트 스위트가 구현을 실행해 확인하는 것입니다. [AI를 어떻게 쓰고 있는지에 관한 글]({{< ref "/posts/how-we-use-ai" >}})

Lean 커널은 주어진 정의와 공리 아래에서 증명 항의 타입을 검사했습니다. 프로덕션 테스트와 골든 비교는 실제로 실행한 사례에서 동작이 기대와 맞는지 보여 줍니다. 두 프로젝트에서 사람의 검토는 최종 진술의 의미, 이름 붙인 가정, 공리 감사 결과에 집중했습니다. 프로덕션에서도 사람이 지원 범위와 기대 동작을 검토해야 검사가 의도한 요구사항을 다룹니다.

예를 들어 컴파일러 최적화 PR에서는 사람이 지원할 입력과 오버플로의 의미를 먼저 승인합니다. CI는 정상 입력과 경계 입력에서 최적화 결과를 독립 기준 구현과 비교합니다. 기대값, 테스트 건너뛰기, 모의 객체(mock)를 바꾸는 변경은 별도로 승인합니다. 회귀 판정의 기준은 이 검토를 거친 기대값입니다.

| Lean 프로젝트에서 | 프로덕션 코드에서 |
|---|---|
| 정리 진술 (`copelandErdos_normal`의 타입) | 리뷰할 명세, 인터페이스 계약, 검사할 속성 |
| 커널의 증명 항 타입 검사 | 타입 검사는 선언된 타입 규칙을 확인. 테스트와 골든 비교는 실행 사례의 근거를 제공 |
| 공리 감사 (비공개 선언 포함) | 건너뛴 테스트, mock, 우회 경로 감사 |
| 이름 붙인 가정 `def … : Prop` | 환경 가정과 전제를 코드에 드러내기 |
| `WindowBlocks3`를 입력으로 받는 조건부 정리 | 프로덕션에서 성립하지 않는 전제를 둔 테스트 |
| `primePairProduct`가 보여 주는 유한 집합 회피의 한계 | 요구사항의 일부만 검사하는 테스트 |
| 블루프린트의 미해결 노드와 장부 | 미해결 항목을 드러내는 설계 문서 |
| 저자와 검증자 분리, 초안 PR | 에이전트 권한 경계, 테스트 변경의 사람 리뷰 |

### 정답의 출처를 먼저 정합니다

칩 검증 글에서 최상위 골든(golden)은 원본 모델을 PyTorch로 실행해 얻은 기준 출력입니다. 설계와 레퍼런스 모델이 같은 잘못된 명세를 구현하면 둘의 출력이 일치할 수 있습니다. 해당 명세를 거치지 않은 골든과 비교하면 실행한 입력에서 그런 명세 오류를 발견할 수 있습니다. [칩 검증에서 정답의 출처를 다룬 글]({{< ref "/posts/chip-verification-ground-truth" >}})

Lean에서 정리 진술은 기계 검사의 계약입니다. 그 타입에 맞는 증명 항을 얻은 뒤에도, 진술이 의도한 수학적 문제를 담고 있는지와 외부 가정을 뒷받침할 근거가 있는지는 별도로 확인합니다. Copeland–Erdős에서는 정의를 종이 증명과 대조했고, Smarandache–Wellin에서는 가정을 문헌 및 반례와 대조했습니다.

---

## 마치며

첫 프로젝트에서는 십진 정규성 정리를 증명하고 공리 의존성을 확인했습니다. 두 번째 프로젝트에서는 무한성 추측을 서술하고 조건부 정리와 반례를 남겼습니다.

AI가 쓴 증명을 받아들이려면 두 조건이 함께 필요합니다. 기계는 정의와 공리 아래에서 증명 항이 선언한 타입을 갖는지 검사합니다. 사람은 진술이 의도한 문제를 담는지, 남은 가정에는 어떤 근거가 있는지 확인합니다.

재현하려면 각 저장소에서 아래 고정 커밋을 체크아웃하고 루트에서 `lake build`를 실행합니다. Copeland–Erdős의 공리 감사는 `lake env lean CopelandErdosAudit.lean`으로 다시 실행할 수 있습니다. Smarandache–Wellin의 조건부 정리는 `SmarandacheWellin/Interval.lean`, 반증은 `SmarandacheWellin/Avoid.lean`에 있습니다. [Copeland–Erdős `f6652f9`](https://github.com/Maokami/copeland-erdos-lean/tree/f6652f95faac01eee9f0693ecb0065cb1dd1a9a9) · [Smarandache–Wellin `8d4c3a5`](https://github.com/Maokami/smarandache-wellin-lean/tree/8d4c3a560645618e3f1f7183913c19337b878053)

## HyperAccel 채용

HyperAccel의 공개 채용 공고를 확인해 보세요. [HyperAccel 채용 사이트](https://hyperaccel.career.greetinghr.com/ko/guide)

[^models]: 설계 역할은 정리의 계약을 정리했고 구현 역할은 그 계약을 Lean으로 옮겼습니다. 각 역할의 모델과 실행 설정은 [고정 커밋의 운영 기록](https://github.com/Maokami/copeland-erdos-lean/blob/f6652f9/docs/continuous-ai-adoption.md)에 있습니다.
[^rh]: [Lean verification of the Riemann Hypothesis — Joint statement by the Lean FRO and the Mathlib Initiative](https://leanprover-community.github.io/blog/posts/riemann-hypothesis/) (2026-11-21).
[^news]: AI 사용에 관한 출처는 [The Next Web 보도](https://thenextweb.com/news/lean-mathlib-certify-riemann-hypothesis-proof-alpoge-claude)입니다.
