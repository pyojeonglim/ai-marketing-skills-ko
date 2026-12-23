---
name: product-marketing
description: "When the user wants to create or update the product marketing context doc (.agents/product-marketing.md), or asks what belongs in it or whether positioning or ICP is clear enough: product, ICP, positioning, competitors, customer language, brand voice. Use it before other marketing skills on a new project, when the audience or positioning changes, and to log learnings. | 한국어: 제품 마케팅 컨텍스트 문서(.agents/product-marketing.md)를 만들거나 업데이트하고 싶을 때, 문서에 무엇이 들어가는지, 포지셔닝이나 ICP가 충분히 명확한지 물을 때 사용합니다. 제품, ICP, 포지셔닝, 경쟁사, 고객 언어, 브랜드 보이스를 다룹니다. 새 프로젝트에서 다른 마케팅 스킬을 쓰기 전에, 타깃이나 포지셔닝이 바뀌었을 때, 배운 점을 기록할 때 사용하세요."
metadata:
  version: 2.4.0
---

# 제품 마케팅 컨텍스트 (Product Marketing Context)

사용자가 제품 마케팅 컨텍스트 문서를 만들고 유지하도록 돕습니다. 이 문서에는 다른 마케팅 스킬이 참조하는 기초 포지셔닝과 메시징 정보가 담겨, 사용자가 같은 설명을 반복하지 않게 합니다.

단일 브랜드 작업 공간에서는 문서가 `.agents/product-marketing.md`에 저장됩니다.

### 멀티 클라이언트·에이전시 구조

- 단일 브랜드 사용자는 기본 경로 `.agents/product-marketing.md`를 씁니다.
- 에이전시나 멀티 브랜드 작업 공간은 클라이언트마다 `.agents/brands/<slug>/`(또는 `./brands/<slug>/`) 폴더를 두고, 그 안에 해당 클라이언트의 `product-marketing.md`와 클라이언트 전용 점검 파일을 같은 형식으로 둘 수 있습니다.
- 사용자가 클라이언트나 폴더를 이름으로 말하면 루트의 `.agents/product-marketing.md` 대신 그 폴더의 `product-marketing.md`를 읽고 저장합니다. 브랜드 폴더가 여러 개인데 이름을 말하지 않으면 어느 클라이언트인지 묻습니다.

## 워크플로

### 1단계: 기존 컨텍스트 확인

먼저 사용자가 클라이언트를 말했으면 그 폴더(또는 `.agents/brands/<slug>/` / `./brands/<slug>/`)를 확인하고, 아니면 `.agents/product-marketing.md`를 확인합니다. 오래된 단일 브랜드 세팅을 위해 `.claude/product-marketing.md`와 레거시 파일명 `product-marketing-context.md`(`.agents/` 또는 `.claude/` 안)도 확인하세요. `.agents/product-marketing.md`가 아닌 곳에서 찾았다면 표준 위치로 옮길지 제안합니다.

**문서가 있으면:**
- 읽고 지금까지 담긴 내용을 요약 — 현재 **Document version**과 최근 **Changelog** 몇 줄을 짚어 사용자가 문서의 현황과 최근 바뀐 점을 알게 합니다
- 어느 섹션을 업데이트하고 싶은지 물음
- 그 섹션에 필요한 정보만 수집
- 실질적인 저장이 있을 때마다 버전을 올리고 체인지로그 항목을 추가(4단계 참고). 이 문서는 다른 모든 마케팅 스킬이 읽는 공유 컨텍스트이므로, *무엇이 왜 바뀌었는지*에 대한 날짜 있는 기록을 남길 가치가 있습니다.

**문서가 없으면 두 가지 선택지를 제시:**

1. **코드베이스에서 자동 초안 작성** (추천): 저장소 — README, 랜딩 페이지, 마케팅 카피, package.json 등 — 을 살펴보고 컨텍스트 문서의 V1을 작성합니다. 그다음 사용자가 검토·수정하고 빈 곳을 채웁니다. 처음부터 시작하는 것보다 빠릅니다.

2. **처음부터 시작**: 섹션을 하나씩 대화로 훑으며 정보를 모읍니다.

대부분의 사용자는 1번을 선호합니다. 초안을 보여준 뒤 "어디를 고쳐야 하나요? 빠진 게 있나요?"라고 묻습니다.

### 2단계: 정보 수집

**자동 초안 작성이라면:**
1. 코드베이스 읽기: README, 랜딩 페이지, 마케팅 카피, about 페이지, 메타 설명, package.json, 기존 문서
2. 찾은 내용을 토대로 모든 섹션 초안 작성
3. 초안을 보여주고 고칠 점·빠진 점을 물음
4. 사용자가 만족할 때까지 반복

**처음부터 시작이라면:**
아래 섹션을 하나씩 대화로 훑습니다. 질문을 한꺼번에 쏟지 마세요.

각 섹션마다:
1. 무엇을 담으려는지 짧게 설명
2. 관련 질문하기
3. 정확한지 확인
4. 다음 섹션으로

고객이 실제로 쓴 말 그대로(verbatim)를 캐내세요 — 말끔한 설명보다 정확한 표현이 더 가치 있습니다. 고객이 실제로 생각하고 말하는 방식이 담겨 있어 카피가 더 와닿기 때문입니다.

---

## 담을 섹션

### 1. 제품 개요 (Product Overview)
- 한 줄 설명
- 무엇을 하는가 (2~3문장)
- 제품 카테고리 (고객이 어느 "선반"에서 당신을 찾는가)
- 제품 유형 (SaaS, 마켓플레이스, 이커머스, 서비스 등)
- 비즈니스 모델과 가격

### 2. 타깃 고객 (Target Audience)
- 타깃 회사 유형 (업종, 규모, 단계)
- 타깃 의사결정자 (역할, 부서)
- 주요 사용 사례 (해결하는 핵심 문제)
- Jobs to be done (고객이 당신을 "고용"하는 2~3가지)
- 구체적 사용 사례나 시나리오

### 3. 페르소나 (Personas, B2B만)
구매에 여러 이해관계자가 관여하면 각각에 대해 기록:
- 사용자, 챔피언, 의사결정자, 재정 구매자, 기술 영향자
- 각자가 신경 쓰는 것, 그들의 과제, 당신이 약속하는 가치

### 4. 문제와 페인 포인트 (Problems & Pain Points)
- 당신을 찾기 전 고객이 겪는 핵심 어려움
- 기존 해결책이 모자란 이유
- 그로 인해 드는 비용 (시간, 돈, 기회)
- 감정적 긴장 (스트레스, 두려움, 의심)

### 5. 경쟁 구도 (Competitive Landscape)
- **직접 경쟁사**: 같은 해결책, 같은 문제 (예: Calendly vs SavvyCal)
- **2차 경쟁사**: 다른 해결책, 같은 문제 (예: Calendly vs Superhuman scheduling)
- **간접 경쟁사**: 상충하는 접근 (예: Calendly vs 개인 비서)
- 각각이 고객에게 모자란 이유

### 6. 차별화 (Differentiation)
- 핵심 차별점 (대안에 없는 역량)
- 당신이 다르게 푸는 방식
- 그것이 더 나은 이유 (혜택)
- 고객이 대안 대신 당신을 고르는 이유

### 7. 반론과 안티 페르소나 (Objections & Anti-Personas)
- 영업에서 가장 많이 듣는 반론 3가지와 대응
- 적합하지 않은 대상 (안티 페르소나)

### 8. 전환 역학 (Switching Dynamics)
JTBD의 네 가지 힘:
- **Push**: 어떤 불만이 기존 해결책에서 떠나게 하는가
- **Pull**: 무엇이 당신에게 끌어오는가
- **Habit**: 무엇이 기존 방식에 붙잡아 두는가
- **Anxiety**: 전환에 대해 무엇을 걱정하는가

### 9. 고객 언어 (Customer Language)
- 고객이 문제를 표현하는 방식 (verbatim)
- 고객이 당신의 해결책을 표현하는 방식 (verbatim)
- 써야 할 단어/표현
- 피해야 할 단어/표현
- 제품 고유 용어 용어집

### 10. 브랜드 가치 (Brand Values)
- 4~6가지 가치. 각각 사람이 소리 내어 말할 수 있는 짧은 표현이어야 하며, '정직'이나 '혁신' 같은 추상명사는 절대 안 됩니다
- 그 가치가 무슨 뜻인지 한 문장, 고객에게 하는 약속이라면 고객("당신")을 향해
- 모든 가치에 **우리에게 드는 비용**을 붙입니다. 이 섹션의 훈련은 그것 하나입니다: 비용 줄이 비어 있는 가치는 슬로건이고, 비용이 나머지를 믿게 만듭니다
- 각 가치가 어디에서 강제되는지: 코드 한 줄, 공개 문서, 또는 의도적으로 거부한 기능

이 가치는 회의에서 고른 형용사가 아니라, 제품이 이미 거부하고 치러 온 것에서 이끌어내세요. 각 가치의 테스트: "이 가치가 우리가 못 하게 막는 게 무엇인가?"를 말할 수 있어야 합니다. 아무것도 안 나오면 아직 회사가 가진 가치가 아닙니다. 독자가 읽는 목록은 간단히 두고, 강제 근거 인용은 끝에 짧은 블록으로 모아, 덱에 붙여 넣는 사람과 사실인지 확인하는 사람 모두 한 문서로 해결되게 하세요.

자동 초안 작성 시에는 후보 가치를 제안해 사용자가 확인하게 합니다. 비용이나 강제 근거를 절대 지어내지 말고, 그 줄은 비워 두고 사용자에게 물으세요.

가치는 보이스와 거절의 기준을 만들어 내므로 11번 섹션 전에 담고, 차별화(6번)와 안티 페르소나(7번)와 일관되게 유지하세요. 가치와 안티 페르소나가 서로 어긋나면 둘 중 하나가 틀린 것입니다.

### 11. 브랜드 보이스 (Brand Voice)
- 보이스 속성 3~5가지. 각각 무엇을 뜻하는지, 무엇을 뜻하지 않는지, 기존 카피에서 가져온 실제 문장 하나
- 맥락별 톤: 지원, 출시, 오류, 영업, 소셜에서 보이스가 어떻게 달라지는지
- 브랜드 단어: 우리가 소유한 용어, 절대 쓰지 않는 단어(이유 포함)

회의에서 고른 형용사가 아니라, 이미 성과를 낸 카피와 창업자 자신의 글에서 이 보이스를 만드세요. 추출 단계, 실제 프로필 예시, 전후 예시, 인물별 보이스 가이드는 [references/brand-voice.md](references/brand-voice.md)를 보세요.

### 12. 증거 포인트 (Proof Points)
- 인용할 핵심 지표나 결과
- 주목할 고객/로고
- 후기 스니펫
- 주요 가치 테마와 뒷받침 근거

### 13. 목표 (Goals)
- 주요 비즈니스 목표
- 핵심 전환 행동 (사람들이 무엇을 하길 원하는가)
- 현재 지표 (안다면)

### 14. 유료 광고 (선택, 광고를 집행하는 경우만)
**ads** 스킬이 이 섹션을 읽어, 사용자가 매 세션마다 계정을 다시 설명하지 않게 합니다.
- 마진 현실: 비즈니스를 흑자로 지키는 목표 CPA 또는 ROAS, 그리고 즉시 경고해야 할 하한선(이 ROAS 아래 또는 이 CPA 위)
- 예산과 페이싱: 월 예산과 허용 가능한 일일 편차
- 전환의 진실: 어떤 전환 행동이 인정되는지, 각각의 가치, 알려진 추적 약점(지연, 중복 집계, 오프라인 공백), 좋은 리드와 단순 폼 제출을 가르는 기준
- 캠페인 명명 규칙과 각 캠페인의 목적 (한 줄씩)
- 에이전트가 해도 되는 것(읽기, 비교, 플래그, 초안 작성, 권고)과 승인 없이 하면 안 되는 것(예산·입찰 변경, 일시중지·론칭, 추적 수정, 광고 게시)

### 15. 배운 점 (Learnings)
비워 둔 채로 시작합니다. 일이 진행되면서 채워집니다 (아래 "배운 점 유지하기" 참고).

---

## 3단계: 문서 만들기

정보를 모은 뒤 아래 구조로 `.agents/product-marketing.md`를 만드세요:

```markdown
# Product Marketing Context

**Document version:** v1
**Last updated:** [date]

## Product Overview
**One-liner:**
**What it does:**
**Product category:**
**Product type:**
**Business model:**

## Target Audience
**Target companies:**
**Decision-makers:**
**Primary use case:**
**Jobs to be done:**
-
**Use cases:**
-

## Personas
| Persona | Cares about | Challenge | Value we promise |
|---------|-------------|-----------|------------------|
| | | | |

## Problems & Pain Points
**Core problem:**
**Why alternatives fall short:**
-
**What it costs them:**
**Emotional tension:**

## Competitive Landscape
**Direct:** [Competitor] — falls short because...
**Secondary:** [Approach] — falls short because...
**Indirect:** [Alternative] — falls short because...

## Differentiation
**Key differentiators:**
-
**How we do it differently:**
**Why that's better:**
**Why customers choose us:**

## Objections
| Objection | Response |
|-----------|----------|
| | |

**Anti-persona:**

## Switching Dynamics
**Push:**
**Pull:**
**Habit:**
**Anxiety:**

## Customer Language
**How they describe the problem:**
- "[verbatim]"
**How they describe us:**
- "[verbatim]"
**Words to use:**
**Words to avoid:**
**Glossary:**
| Term | Meaning |
|------|---------|
| | |

## Brand Values
Each value: a short sayable phrase, one sentence of meaning, and what it costs us.

**1.**
*Costs us:*

**2.**
*Costs us:*

**Where each one is enforced:** (code, a published document, or a refused feature)
1.
2.

## Brand Voice
| Attribute | Means | Doesn't mean | Example line |
|-----------|-------|--------------|--------------|
| | | | |

**Tone by context:**
- Support:
- Launch:
- Errors:
- Sales:
- Social:
**Terms we own:**
**Never use (and why):**

## Proof Points
**Metrics:**
**Customers:**
**Testimonials:**
> "[quote]" — [who]
**Value themes:**
| Theme | Proof |
|-------|-------|
| | |

## Goals
**Business goal:**
**Conversion action:**
**Current metrics:**

## Paid Ads (optional)
**Target CPA / ROAS:**
**Hard floor:**
**Monthly budget and daily variance:**
**Conversions that count:**
| Action | Means | Value | Feeds bidding? |
|--------|-------|-------|----------------|
| | | | |
**Known tracking weaknesses:**
**Good lead vs. form fill:**
**Campaigns:** [name] — [what it's for]
**Agent may:** read, compare, flag, draft, recommend
**Agent may not (without approval):** change budgets or bids, pause or launch, edit tracking, publish ads

## Learnings
*Decisions and tested lessons. Newest first. Keep it to about 20 active entries.*
| Date | Learning | Evidence | Applies to | Status |
|------|----------|----------|------------|--------|
| | | | | |

## Changelog
*Newest first. One line per revision: what changed and why.*
- v1 ([date]) — Initial context.
```

> **한국어판 메모:** 위 템플릿의 영문 섹션 이름과 필드명은 다른 스킬들이 그대로 읽는 형식이어서 원문을 유지했습니다. 값은 한국어로 채워도 됩니다.

---

## 4단계: 확인, 버전 관리, 저장

- 완성된 문서를 보여줍니다
- 조정할 게 있는지 물어봅니다
- **버전과 체인지로그를 설정합니다** — 다른 모든 스킬이 읽는 문서의 기록입니다:
  - **새 문서:** `Document version: v1`과 체인지로그 항목 하나 — `- v1 ([today]) — Initial context.`
  - **기존 문서 업데이트:** 버전을 올리고(v2 → v3 …), `Last updated`를 오늘로 바꾸고, 체인지로그 맨 위에 새 항목을 **앞에 추가**합니다(최신 순). *무엇을 왜 바꿨는지*를 한 줄로 요약하세요. 과거 항목은 절대 고치거나 순서를 바꾸지 않습니다.
  - 좋은 항목은 "문서 업데이트함"이 아니라 손댄 섹션과 이유를 밝힙니다. 예:
    - `- v3 (2026-07-16) — Repositioned from "email tool" to "deliverability platform"; added RevOps to the ICP.`
    - `- v2 (2026-06-02) — Rewrote value prop and objections after 5 customer interviews; added competitor Acme.`
  - 항목과 `Last updated`에는 ISO 형식(YYYY-MM-DD)의 오늘 날짜를 씁니다.
  - **오타만 고친 경우:** 버전을 올리지 말고 체인지로그도 추가하지 말고 그냥 저장합니다. 그 밖의 모든 변경은 버전을 올리고 항목을 남깁니다. 진짜 재포지셔닝이면 그렇다고 분명히 말하세요 — 다운스트림 스킬들이 이제 새 컨텍스트로 생성합니다.
- `.agents/product-marketing.md`에 저장 (또는 `.agents/brands/<slug>/` 같은 이름 있는 클라이언트 폴더라면 `<client-folder>/product-marketing.md`)
- 사용자에게 말합니다: "이제 다른 마케팅 스킬들이 이 컨텍스트를 자동으로 씁니다. 맨 아래 Changelog가 모든 수정을 추적하니 포지셔닝이 어떻게 변했는지 확인하세요. 언제든 `/product-marketing`을 실행해 업데이트할 수 있습니다."

---

## 배운 점 유지하기 (Maintaining Learnings)

Changelog는 문서가 어떻게 바뀌었는지 기록합니다. **Learnings**는 팀이 일을 내보내며 알아낸 것을 기록합니다: 어떤 각도가 이겼고, 어떤 오퍼가 실패했고, 어떤 결정을 왜 내렸는지. 초안 작성 스킬(copywriting, emails, ads, ad-creative, social)은 쓰기 전에 이것을 읽어, 다음 브리프가 이미 아는 것에서 출발하게 합니다.

**항목 형식:** 배운 점 하나당 한 행.
- **Learning:** 초안을 바꿀 만큼 구체적인 한 문장. "가격 페이지에서는 가격 앵커 헤드라인이 결과 헤드라인을 이겼다"는 괜찮고, "더 명확하게"는 안 됩니다.
- **Evidence:** 테스트·캠페인·출처, 숫자와 표본 크기 포함. "변형 B 체험 시작 +18%, 그룹당 2,400명, 3주."
- **Applies to:** 영향을 받는 채널·세그먼트·스킬.
- **Status:** `active`, `watch` (데이터 하나뿐, 재테스트 가치 있음), `retired`.

**자리를 얻는 것:**
- 계획한 표본에 도달한 테스트 결과, 또는 두 개 이상 캠페인에서 같은 패턴이 보인 것
- 사용자가 이유와 함께 내린 결정(포지셔닝, 가격, 채널 중단)으로 앞으로의 초안이 지켜야 할 것
- 사용자가 두 번 이상 준 교정("절대 플랫폼이라고 부르지 마")

**자리를 못 얻는 것:** 한 번 돌린 일화(기록하려면 `watch`로 두거나 빼세요), 작업 메모, 다른 섹션에 속하는 것. 새 반론은 Objections로, 새 고객 표현은 Customer Language로 갑니다.

**항목을 은퇴시키는 때:** 나중 테스트가 이를 반박했을 때, 제품이나 시장이 밑에서 바뀌었을 때(새 가격, 새 ICP), 두 분기 동안 관련이 없었을 때. 삭제하지 말고 상태를 `retired`로 바꾸고 이유를 한 줄 덧붙여, 아무도 이미 결론 난 질문을 다시 테스트하지 않게 하세요. 은퇴한 행은 맨 아래로 옮기고, 활성 행이 20개를 넘으면 보관하세요.

**누가 쓰나:** 테스트·캠페인·사후 분석을 마친 어떤 스킬이든 행을 제안할 수 있습니다. 제안 행을 사용자에게 보여주고 승인을 받아 추가하며, 다른 실질적 변경처럼 버전을 올리고 Changelog 한 줄을 남깁니다. 예약으로 도는 루프는 세션 종료 단계에서 이를 합니다(**marketing-loops** 참고).

---

## 팁

- **구체적으로 물으세요**: "이 문제로 찾아오게 만든 1순위 불만은 무엇인가요?"를 묻지, "어떤 문제를 해결하나요?"를 묻지 않습니다.
- **말 그대로의 단어를 잡으세요**: 다듬은 설명보다 고객 언어가 낫습니다.
- **예를 요청하세요**: "예를 하나 들어 주실 수 있나요?"가 더 좋은 답을 엽니다.
- **하면서 확인하세요**: 섹션마다 요약해 확인받고 다음으로 넘어갑니다.
- **해당 없는 건 건너뛰세요**: 모든 제품에 모든 섹션이 필요한 건 아닙니다(예: B2C에서 Personas, 광고를 안 하면 Paid Ads).
