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
summary: "AI 에이전트와 Lean 4로 Copeland–Erdős 상수의 십진 정규성을 끝까지 증명하고, Smarandache–Wellin 소수 무한성 문제에서 조건부 정리와 반례를 형식화한 기록입니다."
description: "AI 에이전트와 Lean 4로 소수를 이어 붙인 두 문제를 다룬 기록입니다. 완전 증명, 조건부 정리, 반증, 공리 감사를 거치며 AI가 쓴 증명과 코드를 무엇으로 믿을지 짚어 봅니다."
keywords: ["Lean 4", "형식 검증", "AI 에이전트", "Copeland–Erdős", "Smarandache–Wellin", "정규수", "Lean Blueprint", "axiom audit"]
comments: true
---

안녕하세요, HyperAccel Compiler팀 최재호입니다.

누군가 1,700만 줄짜리 Lean 라이브러리를 내밀며 큰 정리를 증명했다고 하면, 도대체 어디부터 확인해야 할까요? 2026년 11월 20일, Levent Alpöge가 AI의 도움을 받아 만들었다고 보도된 Riemann Hypothesis(RH), 즉 리만 가설의 Lean 증명을 공개하면서 이 질문이 현실이 됐습니다.[^news] 다음 날 Lean Focused Research Organization(Lean FRO)과 Mathlib Initiative는 공동 성명에서 1,700만 줄 규모의 진술과 증명이 모두 옳다고 밝혔는데요.[^rh] 1,700만 줄을 눈으로 읽은 게 아니라, 정리 진술을 이미 검토된 Mathlib(Lean 커뮤니티의 수학 라이브러리)의 리만 가설 진술과 두 도구로 대조하고, 내보낸 증명은 Lean과 독립 검사기로 다시 돌렸습니다.

여기서 Lean 커널(kernel)의 경계가 분명해집니다. 커널은 주어진 정의와 공리 아래 증명 항의 타입이 선언된 명제와 맞는지만 빈틈없이 검사합니다. 그 명제가 정말 우리가 증명하려던 뜻인지는 커널이 알지 못하거든요.

이 경계를 직접 체감해 보려고 AI 에이전트와 Lean 4로 소수(2, 3, 5, 7, 11…)를 이어 붙이는 두 문제를 다뤄 봤습니다. 소수점 아래 실수로 읽으면 80년 전 풀린 고전 정리(Copeland–Erdős 상수의 십진 정규성)가 되고, 정수로 읽으면 아직 아무도 못 푼 미해결 문제(Smarandache–Wellin 소수의 무한성)가 됩니다. 아래 코드는 두 Lean 4·Mathlib 저장소에서 핵심만 옮겨 온 발췌로, 일부 증명 본문과 문맥은 생략했습니다.

---

## 끝까지 증명해 본 문제: 0.2357111317…

### 문자열 검색으로 보는 정규수와 Lean 타입 계약

소수를 소수점 아래로 이어 붙인 `0.2357111317192329…`은 Copeland–Erdős 상수입니다. 1946년 Copeland와 Erdős는 [논문](https://doi.org/10.1090/S0002-9904-1946-08657-7)에서 이 수가 십진법의 **정규수(normal number)** 임을 증명했죠. 문자열 검색으로 풀면 간단합니다. 길이 $k > 0$인 모든 숫자 패턴에 대해 앞 $M$자리 안의 출현 횟수(`111`에 `11`이 두 번 잡히는 겹침 포함)를 $M$으로 나눈 비율이 모든 $M \to \infty$에서 $10^{-k}$로 수렴하면 됩니다.

이미 풀린 고전 정리로 출발한 건, 증명 과정의 어디까지를 AI 에이전트에 맡기고 어디를 먼저 고정해야 하는지 끝까지 시험해 보고 싶었기 때문입니다. Lean에서는 $b$진법 한 자리를 `Fin b`(0부터 $b-1$), 명제를 `Prop`으로 씁니다. 아래 `NormalDigits`에서 `d`는 숫자열, `w`는 길이 `k`인 패턴이고, `Tendsto … atTop (𝓝 …)`는 $M$이 커질 때 $1 / b^k$로 수렴한다는 뜻입니다.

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

개발자 눈으로 보면 콜론 뒤의 타입이 곧 API 계약입니다. 최종 진술이 종이 정리를 약화하지 않았는지 보려면 네 가지를 확인해야 하는데요. 겹치는 출현을 세는지, 분모가 전체 접두사 길이 $M$인지, 소수 경계(`2357`)뿐 아니라 소수 11 중간에서 자른 `23571`까지 모든 $M \to \infty$에서 수렴하는지, 그리고 실제 실수의 표준 십진 전개와 일치하는지입니다.

### 계약을 고정하고 맡기기

![Copeland–Erdős 증명 지도. 예외 자릿수에서 전체 접두사와 표준 전개의 정규성으로 이어집니다.](images/copeland-erdos-proof-map.webp#wide "예외 자릿수 비율 → 전체 접두사 → 표준 전개 (f6652f9)")

증명은 위 지도대로 흐릅니다. 4차 모멘트로 빈도가 크게 어긋나는 예외 단어 수를 묶고, Chebyshev 하한(전체 자릿수 하한)으로 예외 자릿수 비율이 0으로 감을 보인 뒤, Bertrand 공준으로 다음 소수 블록 길이가 접두사에 비해 작아짐을 이용해 모든 $M$으로 확장합니다. 그림의 Mathlib 재사용 정리가 바로 Chebyshev와 Bertrand입니다.

설계 에이전트가 종이 증명과 가정·양화사를 정리하고, 구현 에이전트가 모듈 단위로 Lean 코드를 채웠습니다.[^models] 구현 쪽에는 **바꿀 수 없는 정리 계약** 을 넘겨 가정을 슬쩍 넣거나 결론을 약화하지 못하게 막았고, 저는 목표와 완료 기준(빌드, 공리 감사, 종이 증명 대조)을 잡았습니다. 예외 단어 세기 같은 국소 모듈은 에이전트가 잘 뚫었고, 소수 경계에서 모든 접두사로 옮기는 조건은 따로 대조했습니다.

### 역방향 API(`Real.ofDigits` ↔ `Real.digits`)와 공리 감사기 시험

막판에 딱 개발자스러운 함정이 두 번 걸렸습니다. 첫째는 방향이 거꾸로 된 API였는데요. 숫자 스트림의 정규성은 증명했는데, 최종 정리는 실수 `copelandErdos`의 표준 십진 전개(`Real.digits`)를 묻거든요. Mathlib의 `Real.ofDigits_digits`는 `ofDigits (digits x b) = x`만 주고, 정반대 `Real.digits (Real.ofDigits d) b = d`는 $[0, 1)$ 안에서도 `0.24999… = 0.25000…` 같은 중복 표현 때문에 공짜로 나오지 않습니다. 직렬화에서 `decode (encode x) = x`와 `encode (decode s) = s`가 별개 계약인 것과 똑같죠. 정규 숫자열은 아무리 뒤로 가도 0이 다시 나와 무한한 9 꼬리가 생길 수 없으므로, `digits_copelandErdos` (`Real.digits copelandErdos 10 = Digits.primeDigits 10 (by decide)`)로 둘을 이었습니다.

둘째는 공리 감사입니다. Lean에서 `axiom`은 증명 없이 전제로 쓸 수 있고 커널도 그 위 증명의 타입 검사를 통과시키므로, `CopelandErdosAudit.lean`으로 전이적 공리 의존성(`collectAxioms`)을 추적했습니다. 표준 공리 3종(`propext`, `Classical.choice`, `Quot.sound`) 밖의 항목이 나오면 `throwError`로 실패합니다.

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

검사기도 믿기 전에 시험해 봤습니다. 임시 비공개 공리 `auditCoverageProbe`와 이를 쓰는 정리를 심어 보니, Lean 4.35의 일반 `import`는 비공개 선언을 가려 버리더라고요. 감사 파일이 모든 소스를 `import all`로 읽게 고치고 별도 목록 검사로 23개 라이브러리 파일 연결까지 확인한 뒤에야 두 선언을 이름으로 짚어 내며 종료 코드 1로 실패했습니다. 최종 빌드에서는 23개 소스와 루트 모듈 모두 표준 공리 3종만 통과했습니다.

소수점 아래 실수는 이렇게 닫았습니다. 그럼 소수점을 떼고 똑같은 소수를 **정수** 로 읽으면 어떨까요? 이야기가 완전히 달라집니다.

---

## 같은 소수인데 아직 아무도 못 푼 문제: 2, 23, 235, 2357

### 소수 항이 무한히 많을까?

소수를 정수로 이어 붙이면 `2, 23, 235, 2357, 235711, …`, 즉 **Smarandache–Wellin 수열** 이 나옵니다. 이 안에 소수인 항이 무한히 많은지는 [메르센 소수](https://www.mersenne.org/primes/) 무한성처럼 아직 열려 있는 문제입니다. Lean 정의에서 `W (n + 1)`은 앞 항을 다음 소수의 자릿수만큼 자리 이동한 뒤 그 소수를 더하고(`23`에 `5`를 붙이면 $23 \times 10 + 5 = 235$), `SWInfinitude`는 어떤 인덱스 `N` 뒤에도 소수 항이 또 나온다고 진술합니다.

~~~lean
noncomputable def W : ℕ → ℕ
  | 0 => 0
  | n + 1 => 10 ^ digitsLen (Nat.nth Nat.Prime n) * W n + Nat.nth Nat.Prime n

def SWInfinitude : Prop := ∀ N : ℕ, ∃ n : ℕ, N < n ∧ (W n).Prime
~~~

On-Line Encyclopedia of Integer Sequences(OEIS) [A046035](https://oeis.org/A046035)에 알려진 소수 항은 인덱스 1, 2, 4, 128, 174, 342, 435, 1429 여덟 개뿐입니다. [MathWorld의 소수 추정(probable prime) 탐색 표](https://mathworld.wolfram.com/IntegerSequencePrimes.html)(2025년 11월 29일 기준)에도 인덱스 400만까지 새 후보가 없고, 연구 계획의 별도 확률 모형상 추가 소수 항 기대값이 1에 이르려면 인덱스가 $10^{10}$–$10^{12}$ 규모까지 가야 합니다. 계산 탐색은 접고, 계산은 분포 가정 점검에만 쓰기로 했습니다.

끝까지 못 풀 문제에서는 목표부터 다시 잡아야 합니다. 저희는 (1) 정의·점화식·합동식 형식화, (2) 전략별 핵심 미해결 보조명제 서술, (3) 명시된 가정 아래 조건부 정리, (4) 실패·반례·간극 기록을 산출물로 삼았습니다.

> 진척은 정리 개수보다 외부 가정 축소, 미해결 함의의 해결, 잘못된 전략의 배제로 평가한다.

연구 계획에서는 필요한 분포 추정을 먼저 특정하고 리만 가설이나 일반화에서 얻을 수 있는지도 따져 봤지만, 기록 시점까지 리만 가설에서 `SWInfinitude`로 이어지는 함의는 확보하지 못했습니다.

### 가정을 이름으로 드러내고, 틀린 전략은 Lean으로 폐기하기

증명된 라이브러리 정리에서는 `sorry`와 새 공리를 아예 금지했습니다. 대신 외부 가정은 `def … : Prop`으로 이름을 붙이고 조건부 정리가 **명시적 인자** 로 받게 했습니다. 대표 예인 `IntervalOneRunsAll`은 10과 서로소인 모든 $m \ge 2$에 대해, 충분히 큰 모든 자연수 $x$의 구간 $[x, 3x]$ 안에 $m$으로 나눈 나머지가 1인 연속 소수 $m$개가 존재한다는 가정입니다. 저장소의 [문헌 검토](https://github.com/Maokami/smarandache-wellin-lean/blob/8d4c3a5/docs/literature/2026-11-11-maynard-general-q1.md)에서 Maynard 정리 3.3 증명 중 구간 소수 계수 단계로부터 유도한 것인데요. 이 가정 `h`를 넣으면 어떤 유한 소수 집합 `S`도 피하는 항이 무한히 많음을 Lean이 증명합니다.

~~~lean
/-- 가정: `10` 과 서로소인 모든 `m ≥ 2` 에 대해 `IntervalOneRuns m`. 증명하지 않는다. -/
def IntervalOneRunsAll : Prop :=
  ∀ m : ℕ, 2 ≤ m → m.Coprime 10 → IntervalOneRuns m

theorem avoid_finset_of_intervalOneRunsAll
    (h : IntervalOneRunsAll) (S : Finset ℕ)
    (hS : ∀ q ∈ S, q.Prime) (N : ℕ) :
    ∃ n : ℕ, N < n ∧ ∀ q ∈ S, ¬ q ∣ W n
~~~

다만 **전제가 거짓이어도 조건부 정리는 멀쩡히 타입 검사를 통과한다** 는 함정이 있습니다. 소수 셋을 다루려고 만든 창 조건 `WindowBlocks3 q r s`(WB3)가 그랬습니다. 연속 소수 7, 11, 13이면 `B n = 711`, `B (n + 1) = 1113`, `B3 n = 71113` 중 어느 것도 `q`, `r`, `s`로 나뉘지 않는 시작 인덱스 `n`을 임의로 크게 잡을 수 있다는 가정인데요. 이를 받는 `avoid_three_of_windowBlocks3`는 빌드와 공리 감사를 통과했습니다.

그런데 같은 [Pull Request(PR) #11](https://github.com/Maokami/smarandache-wellin-lean/pull/11)에서 `q`, `r`, `s` 중 3이 끼면 WB3가 거짓이라는 반증이 바로 나왔습니다. 십진 이어 붙이기는 3으로 나눈 나머지에서 덧셈과 같고, 3이 아닌 소수의 나머지는 1 또는 2뿐이라 이웃 둘이 다르면 쌍(`711`)이, 셋이 같으면 셋의 합이 3의 배수가 되거든요. $n = 0$에서는 23, 35, 235 모두 3으로 안 나뉘지만 Lean 보조정리는 $n \ge 3$부터 세 블록 중 하나가 반드시 3의 배수임을 보장해 '임의로 큰 $n$'을 막아 버립니다. 결국 WB3는 임의의 세 소수 전략에서 폐기했습니다.

~~~lean
theorem not_windowBlocks3_of_three {q r s : ℕ}
    (h3 : 3 = q ∨ 3 = r ∨ 3 = s) : ¬ WindowBlocks3 q r s
~~~

### 작은 소수를 피한다고 소수가 되진 않는다

유한 소수 집합을 모두 피한다고 해서 소수 항이 나온다는 보장도 없습니다. `S = {2, 3, 5}`를 피하는 합성수는 $7 \cdot 11 = 77$처럼 쉽게 만들 수 있죠. 연속 소수 둘을 곱한 `primePairProduct`는 모든 항이 합성수인데도 어떤 유한 소수 집합이든 결국 피합니다. **일반 수열에서는** 유한 집합 회피만으로 소수성을 얻을 수 없고, Smarandache–Wellin 수열 자체의 성질로 그 간극을 메울 수 있는지는 별개 문제입니다.

~~~lean
noncomputable def primePairProduct (n : ℕ) : ℕ :=
  Nat.nth Nat.Prime n * Nat.nth Nat.Prime (n + 1)

theorem primePairProduct_not_prime (n : ℕ) : ¬ (primePairProduct n).Prime

theorem primePairProduct_avoid_finset
    (S : Finset ℕ) (hS : ∀ q ∈ S, q.Prime) (N : ℕ) :
    ∃ n : ℕ, N < n ∧ ∀ q ∈ S, ¬ q ∣ primePairProduct n
~~~

Lean 바깥의 오류도 잡았습니다. 문헌 대조에서 Maynard 정리 적용 예의 `ε = 1`이 범위 조건을 $q \le 1$로 좁혀 $q = 3$을 쓸 수 없게 만드는 오류와 출처 없는 지수 형태를 걸러 냈고, [보조정리 장부](https://github.com/Maokami/smarandache-wellin-lean/blob/8d4c3a5/docs/lemma-ledger.md)에 각 명제를 추측·계산상 지지·자연어 증명·Lean 검증·반례 발견·보류로 나눠 기록했습니다.

### 블루프린트와 Continuous AI로 저자와 검증자 나누기

![Smarandache–Wellin 의존 그래프. 조건부 회피 정리와 무한성 추측까지 남은 문제를 보여 줍니다.](images/sw-blueprint-dep-graph.webp#wide "블루프린트 의존 관계 (8d4c3a5, 일반 정의 7개 생략)")

자연어 정리와 Lean 선언을 연결하는 **Lean Blueprint** 의존 그래프(56개 중 일반 정의 7개 생략)를 보면 전체 지형이 한눈에 들어옵니다. 청록색은 Lean 증명 결과(조건부 Q1은 `IntervalOneRunsAll`을 인자로 받음), 주황색은 미해결 문제(가정 없는 Q1, 나머지 분포 Q2, 큰 소수 곱 배제 Q4 및 무한성 추측까지의 계획 의존선)입니다. 파란 점선 테두리는 이름 붙인 가정, 회청색 점선 테두리는 문헌 결과, 점선·실선 화살표는 각각 진술·증명 의존을 나타냅니다.

자동화에서도 저자와 검증자를 갈랐습니다. Continuous Integration(CI)이 빌드와 공리 감사를 판정하고, Continuous AI 에이전트는 초안 PR 작성이나 리뷰 의견만 냅니다. Smarandache–Wellin에서는 에이전트가 연 PR 5건을 검토 후 병합했고, 샌드박스 도구 누락으로 진행 댓글만 남긴 첫 시험 실행은 완료 표식이 없어 실패 처리했습니다. Copeland–Erdős의 공개 CI는 빌드·공리 감사·소스 목록과 조합 검사·정규성 예제를 돌리고, AI 검토 워크플로는 수동 실행용으로만 뒀습니다.

---

## 수학에서 프로덕션 코드로 돌아오며

### 코드가 빨라질수록, 리뷰할 대상이 바뀐다

이 경험은 회사 블로그의 [AI를 어떻게 쓰고 있는지에 관한 글]({{< ref "/posts/how-we-use-ai" >}})과 그대로 닿아 있습니다. 에이전트가 PR을 빨리 올릴수록 리뷰가 병목이 되니, 사람이 계획(`plan.md`)과 테스트 변경에 집중하고 구현 검증은 테스트 스위트에 맡기는 흐름이었죠. 물론 Lean 커널(정의·공리 아래 증명 항 타입 검사)과 프로덕션 테스트·골든(실행 사례의 경험적 근거)은 보장 수준이 다릅니다. 그래도 사람이 붙잡아야 할 대상은 같습니다. 컴파일러 최적화 PR이라면 사람이 지원 입력과 오버플로 의미를 먼저 승인하고, CI가 정상·경계 입력을 독립 기준 구현과 비교하며, 기대값·스킵·모의 객체(mock) 변경은 별도 승인을 거치는 식이죠.

| Lean 프로젝트에서 | 프로덕션 코드에서 |
|---|---|
| 정리 진술 (`copelandErdos_normal` 타입) | 리뷰할 명세, 인터페이스 계약, 검사할 속성 |
| 커널의 증명 항 타입 검사 | 정적 타입 검사(규칙 확인) + 테스트·골든(실행 사례 근거) |
| 비공개 선언까지 포함한 공리 감사 | 건너뛴 테스트, mock, 우회 경로 감사 |
| 거짓 전제(`WindowBlocks3`)·부분 회피(`primePairProduct`) | 현실에서 깨지는 전제를 둔 테스트, 요구사항 일부만 검사하는 테스트 |
| 블루프린트 미해결 노드·초안 PR 분리 | 미해결 항목을 드러내는 설계 문서, 에이전트 권한 경계와 테스트 리뷰 |

DV팀의 [칩 검증에서 정답의 출처를 다룬 글]({{< ref "/posts/chip-verification-ground-truth" >}})도 같은 이야기를 합니다. 설계와 레퍼런스 모델이 같은 잘못된 명세를 구현하면 둘이 똑같은 답을 낼 수 있으니, 그 명세를 거치지 않은 PyTorch 원본 모델 실행(최상위 골든)과 비교해야 실행한 입력에서 명세 오류를 잡아낼 수 있죠. Lean에서도 커널 통과 뒤에 남는 일은 같습니다. Copeland–Erdős에서는 정의를 종이 증명과 대조했고, Smarandache–Wellin에서는 가정을 문헌과 반례로 두드려 봤습니다.

---

## 마치며

같은 소수열로 하나는 십진 정규성 증명을 끝까지 닫았고, 다른 하나는 미해결 추측 앞에서 조건부 정리와 반례를 남겼습니다. 1,700만 줄짜리 증명이든 에이전트가 밤새 올린 PR이든, 결과를 믿는 법은 같습니다. 결정적인 검증은 커널과 CI·감사에 맡기고, 사람은 명세가 의도와 맞는지, 남은 가정의 근거가 있는지, 검사기에 빈틈은 없는지를 짚는 것입니다.

## 참고 및 재현

각 저장소의 고정 커밋에서 `lake build`를 실행하면 그대로 재현할 수 있습니다.

- **Copeland–Erdős (`f6652f9`)**: [저장소](https://github.com/Maokami/copeland-erdos-lean/tree/f6652f95faac01eee9f0693ecb0065cb1dd1a9a9) · [증명 지도](https://github.com/Maokami/copeland-erdos-lean/blob/f6652f9/docs/proof-map.md) · [RealBridge](https://github.com/Maokami/copeland-erdos-lean/blob/f6652f9/CopelandErdos/Normality/RealBridge.lean#L34-L66) · [공리 감사](https://github.com/Maokami/copeland-erdos-lean/blob/f6652f9/CopelandErdosAudit.lean#L45-L69) (`lake env lean CopelandErdosAudit.lean`) · [원본 도식](images/copeland-erdos-proof-map.webp)
- **Smarandache–Wellin (`8d4c3a5`)**: [저장소](https://github.com/Maokami/smarandache-wellin-lean/tree/8d4c3a560645618e3f1f7183913c19337b878053) · [조건부 정리 (`Interval.lean`)](https://github.com/Maokami/smarandache-wellin-lean/blob/8d4c3a5/SmarandacheWellin/Interval.lean#L111-L123) · [WB3 반증 (`Avoid.lean`)](https://github.com/Maokami/smarandache-wellin-lean/blob/8d4c3a5/SmarandacheWellin/Avoid.lean#L392-L422) · [문헌 검토](https://github.com/Maokami/smarandache-wellin-lean/blob/8d4c3a5/docs/literature/2026-11-05-shiu-bft-maynard.md) · [원본 도식](images/sw-blueprint-dep-graph.webp)

## HyperAccel 채용

AI 인프라, 컴파일러, 형식 검증에 관심이 있다면 [HyperAccel 채용 사이트](https://hyperaccel.career.greetinghr.com/ko/guide)에서 공개 공고를 확인해 보세요.

[^models]: 설계 역할은 정리 계약을 정리했고 구현 역할은 그 계약을 Lean으로 옮겼습니다. 모델과 실행 설정은 [고정 커밋의 운영 기록](https://github.com/Maokami/copeland-erdos-lean/blob/f6652f9/docs/continuous-ai-adoption.md)에 있습니다.
[^rh]: [Lean verification of the Riemann Hypothesis — Joint statement by the Lean FRO and the Mathlib Initiative](https://leanprover-community.github.io/blog/posts/riemann-hypothesis/) (2026-11-21).
[^news]: AI 사용에 관한 출처는 [The Next Web 보도](https://thenextweb.com/news/lean-mathlib-certify-riemann-hypothesis-proof-alpoge-claude)입니다.
