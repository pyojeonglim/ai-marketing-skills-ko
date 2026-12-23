# 📈 AI 에이전트를 마케팅 팀으로 — 전환·카피·SEO·광고·성장 53개 마케팅 스킬 (Marketing Skills 한국어판)

한국어 · [English](README.en.md)

> **원본 출처 (Original Repository)**: [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) (License: MIT, Copyright (c) 2025 Corey Haines) — 본 저장소는 인기 AI 스킬을 한국어 환경에서 바로 쓰기 쉽게 번역·현지화한 버전입니다.

## 3초 훅 (빠른 요약)

- **무엇인가요?** 마케터·창업자를 위한 **AI 에이전트 마케팅 스킬 모음집**입니다. 53개 스킬로 전환율 최적화(CRO), 카피라이팅, 이메일, SEO, AI 검색 최적화(AEO/GEO), 유료 광고, 콘텐츠 전략, 소셜 미디어, 가격·오퍼, 추천·제휴(어필리에이트), 리뷰·PR까지 마케팅 전 과정을 스킬로 묶어 두었습니다. Claude Code·OpenAI Codex·Cursor·Windsurf 등 Agent Skills 스펙을 지원하는 어떤 에이전트에서도 동작합니다. 모든 스킬은 먼저 `product-marketing`(제품·고객·포지셔닝 컨텍스트 문서)을 읽고, "사실은 사실대로, 추측은 추측으로" 구분해 답하도록 설계돼 있습니다.
- **3초 사용법:** 설치 후 에이전트에게 말로 부탁하면 됩니다 — *"이 랜딩 페이지 전환율 좀 올려 줘"*(→ `cro`), *"SaaS 홈페이지 카피 써 줘"*(→ `copywriting`), *"이 페이지 SEO 진단해 줘"*(→ `seo-audit`), *"인스타그램·X에 뭐 올릴지 짜 줘"*(→ `social`). 직접 부를 때는 `/cro`, `/copywriting`, `/seo-audit`, `/emails` 처럼 슬래시 명령을 씁니다.
- **3초 설치**

  ```bash
  # 어떤 에이전트에서든 (skills CLI) — 이 저장소(한국어판)
  npx skills add pyojeonglim/ai-marketing-skills-ko --all

  # 특정 스킬만 고르기
  npx skills add pyojeonglim/ai-marketing-skills-ko --skill cro copywriting

  # 원본 저장소에서 설치
  npx skills add coreyhaines31/marketingskills --all
  ```

  ```text
  # Claude Code 플러그인으로 설치 (한국어판)
  /plugin marketplace add pyojeonglim/ai-marketing-skills-ko
  /plugin install marketing-skills

  # Claude Code CLI (비대화형)
  claude plugin marketplace add pyojeonglim/ai-marketing-skills-ko
  claude plugin install marketing-skills@marketingskills
  ```

- **한국어판 안내:** `README.md`와 핵심 스킬 5개(`product-marketing`, `copywriting`, `cro`, `seo-audit`, `social`)의 `SKILL.md`를 한국어로 번역했습니다. 원문은 `README.en.md`와 각 스킬 폴더의 `SKILL.en.md`에 그대로 보존했습니다. 나머지 48개 스킬의 `SKILL.md`·`references/`·`tools/`·`scripts/`·`evals/`·`tests/`·플러그인 매니페스트는 원본 그대로(영문)입니다. 스킬 이름·슬래시 명령·경로·코드 예제·컨텍스트 문서 템플릿은 원본과 동일하며, 번역으로 인한 CI 실패 메일을 막기 위해 `.github/workflows/`만 제외했습니다. 원본은 `coreyhaines31/marketingskills`입니다.

---

## 스킬(Skills)이란?

스킬은 AI 에이전트에게 특정 업무의 전문 지식과 워크플로를 쥐여 주는 마크다운 파일입니다. 프로젝트에 추가해 두면 에이전트가 지금 마케팅 작업을 하고 있다는 걸 알아보고, 알맞은 프레임워크와 모범 사례를 스스로 꺼내 씁니다.

## 스킬끼리 어떻게 연결되나

스킬은 서로를 참조하며 공유 컨텍스트를 토대로 쌓입니다. **`product-marketing`이 기초**입니다 — 다른 모든 스킬은 무언가를 하기 전에 먼저 이 스킬을 확인해 제품·고객·포지셔닝을 이해합니다.

```mermaid
flowchart TD
    PM["<b>product-marketing</b><br/><i>(read by all other skills first)</i>"]

    PM --> SEO & CRO & CC & PAID & GR & GTM & STRAT

    SEO["<b>SEO &amp; Content</b><br/><br/>seo-audit<br/>ai-seo<br/>site-arch<br/>programm<br/>schema<br/>content<br/>aso<br/>link-build"]
    CRO["<b>CRO</b><br/><br/>cro<br/>signup<br/>onboarding<br/>popups<br/>paywalls"]
    CC["<b>Content &amp; Copy</b><br/><br/>copywriting<br/>copy-edit<br/>cold-email<br/>emails<br/>social<br/>video<br/>image<br/>sms"]
    PAID["<b>Paid &amp; Measurement</b><br/><br/>ads<br/>ad-creative<br/>ab-testing<br/>analytics"]
    GR["<b>Growth &amp; Retention</b><br/><br/>referrals<br/>free-tools<br/>churn-prevent<br/>community<br/>lead-magnet<br/>co-mktg"]
    GTM["<b>Sales &amp; GTM</b><br/><br/>revops<br/>sales-enable<br/>launch<br/>pricing<br/>competitors<br/>comp-profile<br/>directory<br/>prospecting"]
    STRAT["<b>Strategy</b><br/><br/>mktg-ideas<br/>mktg-psych<br/>customer-research<br/>reverse-eng-mktg"]

    SEO & CRO & CC & PAID & GR & GTM & STRAT --> XREF

    XREF["<b>Skills cross-reference each other</b><br/>copywriting ↔ cro ↔ ab-testing<br/>revops ↔ sales-enablement ↔ cold-email<br/>seo-audit ↔ schema ↔ ai-seo<br/>customer-research → copywriting, cro, competitors"]
```

각 스킬의 **Related Skills** 절에서 연결 관계 전체를 볼 수 있습니다.

## 사용 가능한 스킬 (53개)

| 스킬 | 하는 일 |
|------|---------|
| [ab-testing](skills/ab-testing/) | A/B 테스트 기획·실행·해석 — 표본 크기, 기간, 유의성, 가설, 실험 백로그 |
| [ad-creative](skills/ad-creative/) | 광고 크리에이티브 작성·평가 — Google·Meta·LinkedIn·TikTok 헤드라인·본문·변형, 소재 피로 시 새 각도 |
| [ads](skills/ads/) | Google·Meta·LinkedIn 유료 광고 기획·운영·수정 — 채널·예산 배분, CPA 상승 원인, 캠페인 유지/중단 |
| [ai-seo](skills/ai-seo/) | ChatGPT·Perplexity·AI Overviews 답변에 인용·추천되도록 최적화 — AEO·GEO·AI 가시성, llms.txt |
| [analytics](skills/analytics/) | 분석 세팅·감사 — 추적 계획, GA4, GTM, Mixpanel, PostHog, UTM, 이벤트 이름 규칙 |
| [aso](skills/aso/) | App Store·Google Play 등록 페이지 감사·최적화 — 제목, 키워드, 스크린샷, 평점 |
| [attribution](skills/attribution/) | 어느 마케팅이 매출을 만드는지 — 어트리뷰션 모델, MMM, 증분성·홀드아웃 테스트 |
| [churn-prevention](skills/churn-prevention/) | 이탈 방지 — 해지 플로우, 이탈 설문, 세이브 오퍼, 결제 실패 복구(dunning) |
| [co-marketing](skills/co-marketing/) | 공동 마케팅 파트너·공동 캠페인 — 통합 파트너, 상호 홍보, 공동 웨비나 |
| [cold-email](skills/cold-email/) | B2B 콜드 아웃바운드 이메일·후속 시퀀스 — 오프너, 발신 도메인, 전달성, LinkedIn |
| [community-marketing](skills/community-marketing/) | 온라인 커뮤니티 구축·성장 — Discord, Slack, 포럼, 참여, 커뮤니티 주도 성장 |
| [competitor-profiling](skills/competitor-profiling/) | 경쟁사 날짜 박힌 프로필 조사 — 포지셔닝, 가격, 기능, 리뷰, 관찰 사실과 추론 구분 |
| [competitors](skills/competitors/) | 'X vs Y'·'X 대체' 비교·대안 페이지 제작·감사 — 공정한 주장, 오래된 페이지 점검 |
| [content-strategy](skills/content-strategy/) | 콘텐츠 전략 — 주제 클러스터, 편집 캘린더, 고객·검색에 연결된 로드맵 |
| [conversion-tracking](skills/conversion-tracking/) | 전환 추적 세팅·감사·수정 — GTM, 픽셀, CAPI, Enhanced Conversions, 오프라인 임포트 |
| [copy-editing](skills/copy-editing/) | 기존 카피 퇴고·압축·교정 — 문장 유지/삭제 판단, AI 티 제거 |
| [copywriting](skills/copywriting/) | 페이지 카피 작성·재작성(홈·랜딩·가격·기능) — 헤드라인, 약속, 메시지 |
| [cro](skills/cro/) | 전환율 최적화 — 페이지·폼에서 전환이 안 되는 이유, 무엇을 먼저 고칠지 |
| [customer-research](skills/customer-research/) | 고객 조사 실행·종합 — 인터뷰, 설문, VoC, 페르소나, JTBD, Reddit·리뷰 마이닝 |
| [directory-submissions](skills/directory-submissions/) | 스타트업·SaaS·AI·MCP·리뷰 디렉터리 등록 — Product Hunt, G2, Capterra, AlternativeTo |
| [emails](skills/emails/) | 자동 이메일 시퀀스 — 웰컴, 온보딩, 너처링, 윈백 플로우 |
| [events](skills/events/) | 이벤트 기획·운영·스폰서십·연사 — 웨비나, 컨퍼런스, 부스, 참석률, 후속 파이프라인 |
| [free-tools](skills/free-tools/) | 무료 도구를 마케팅 자산으로 — 계산기, 진단기, 생성기로 리드·SEO·링크 확보 |
| [image](skills/image/) | 마케팅 이미지 생성·편집·최적화 — 블로그 히어로, 소셜 그래픽, 목업, 배너, OG 이미지 |
| [influencer-marketing](skills/influencer-marketing/) | 크리에이터·인플루언서·앰버서더 파트너십 — 적합성, 페이, 권리, 브리프, UGC, FTC 공개 |
| [launch](skills/launch/) | 제품·기능 출시 — 출시 준비도, 발표 시점, Product Hunt, 베타·대기자 명단, 체크리스트 |
| [lead-magnets](skills/lead-magnets/) | 리드 마그넷 기획·개선 — 체크리스트, 템플릿, 전자책, 게이팅, 폼 필드 |
| [link-building](skills/link-building/) | 순위·AI 인용을 올리는 백링크·언급 확보 — 링크 갭, 언링크드 멘션, 브로큰 링크 |
| [marketing-council](skills/marketing-council/) | 마케팅 의사결정에 대한 전문가 패널 시뮬레이션 — 세스 고딘, 데이비드 오길비, 에이프릴 던포드, 바이런 샤프 등 |
| [marketing-ideas](skills/marketing-ideas/) | 소프트웨어 제품 마케팅 아이디어 139가지 — 적은 시간·예산으로 시도할 성장 전술 |
| [marketing-loops](skills/marketing-loops/) | 정기·트리거로 AI 에이전트가 반복 실행하는 마케팅 루프 — SEO·광고 점검, 이탈 감시, 아웃바운드 분류 |
| [marketing-plan](skills/marketing-plan/) | 전체 마케팅·GTM 플랜 — AARRR 단계별 채널·예산·팀·목표, 시장 규모 |
| [marketing-psychology](skills/marketing-psychology/) | 마케팅 심리학 — 편향, 멘탈 모델, 앵커링, 사회적 증거, 희소성, 손실 회피, 프레이밍 |
| [offers](skills/offers/) | 오퍼 설계·개선 — 가치 스태킹, 보너스, 보증, 희소성, 할부, 업셀 (서비스·강의·코칭·고단가 B2B) |
| [onboarding](skills/onboarding/) | 온보딩·활성화 — 첫 실행 경험, 아하 모먼트, 체크리스트, 빈 상태, 가치 도달 시간 |
| [paywalls](skills/paywalls/) | 인앱 페이월·업그레이드 순간 — 업그레이드 화면, 업셀 모달, 기능 게이트, 한도·체험 만료 |
| [popups](skills/popups/) | 팝업·모달·슬라이드인·스티키 바·배너 — 이탈 의도, 이메일 수집, 스크롤·시간 트리거 |
| [pricing](skills/pricing/) | 가격·패키징 — 티어, 가치 지표, 좌석제 vs 사용량, 프리미엄·체험, 지불 의사, 가격 페이지 |
| [product-marketing](skills/product-marketing/) | 제품 마케팅 컨텍스트 문서(`.agents/product-marketing.md`) 작성·업데이트 — 제품, ICP, 포지셔닝, 경쟁사, 고객 언어, 브랜드 보이스 |
| [programmatic-seo](skills/programmatic-seo/) | 템플릿·데이터로 대량 SEO 페이지 — 지역·통합·비교·디렉터리·'[X] for [Y]' 페이지 |
| [prospecting](skills/prospecting/) | 아웃바운드 잠재고객 발굴·검증 — 구매 신호, 보강(enrichment), 이메일 검증, 계정 리서치 |
| [public-relations](skills/public-relations/) | 언론·미디어 노출 — 피치, 보도자료, 미디어 리스트, HARO, 기고, 팟캐스트 게스트, 뉴스재킹 |
| [referrals](skills/referrals/) | 추천·제휴(어필리에이트) 프로그램·입소문 — 리워드, 수수료·지급, 파트너 프로그램, 리뷰 캠페인 |
| [reverse-engineer-marketing](skills/reverse-engineer-marketing/) | 다른 회사의 성장 방법 역공학 — 공개 데이터·아카이브·채용 공고·리뷰·퍼널 기반의 날짜별 기록 |
| [revops](skills/revops/) | 레버뉴 오퍼레이션 — 라이프사이클 단계, MQL·SQL, 스코어링, 라우팅, 핸드오프, CRM 자동화 |
| [sales-enablement](skills/sales-enablement/) | 세일즈 자료 — 덱, 원페이저, 반론 대응, 데모 스크립트, 배틀카드, 제안서, 윈-로스 |
| [schema](skills/schema/) | 스키마 마크업(JSON-LD) 추가·수정·검증 — 제품, 리뷰, 레시피, FAQ, 리치 결과 자격 |
| [seo-audit](skills/seo-audit/) | SEO 감사·진단 — 트래픽 급감, 페이지가 안 잡히는 이유, canonical·hreflang·리다이렉트, 기술 SEO, 색인, 온페이지·제목, Core Web Vitals, 로컬 SEO |
| [signup](skills/signup/) | 가입·등록·체험 시작 플로우 — 필드·단계 줄이기, SSO, 가입 전 이탈 |
| [site-architecture](skills/site-architecture/) | 웹사이트 구조 계획·재편 — 계층, 내비게이션, URL 구조, 내부 링크, 마이그레이션 |
| [sms](skills/sms/) | SMS·MMS·WhatsApp 마케팅 — 장바구니 이탈, 윈백, 프로모션 문자, 템플릿·윈도우, 규정 준수 |
| [social](skills/social/) | LinkedIn·X·인스타그램·틱톡·페이스북 유기적 소셜 콘텐츠 — 포스트, 스레드, 캐러셀, 숏폼 스크립트, 캘린더, 빌드인퍼블릭 |
| [video](skills/video/) | AI 도구·코드로 영상 제작 — 화면 녹화, AI 아바타, 생성형(Veo·Sora·HeyGen), Remotion 프로그래매틱 비디오, 제품 데모 |

## 설치

### 방법 1: CLI 설치 (추천)

[`npx skills`](https://github.com/vercel-labs/skills)로 스킬을 바로 설치합니다:

```bash
# 스킬 전부 설치 — 이 저장소(한국어판)
npx skills add pyojeonglim/ai-marketing-skills-ko --all

# 메뉴에서 고를 스킬만 설치
npx skills add pyojeonglim/ai-marketing-skills-ko

# CLI에서 고른 스킬만 설치
npx skills add pyojeonglim/ai-marketing-skills-ko --skill cro copywriting

# 설치 가능한 스킬 목록
npx skills add pyojeonglim/ai-marketing-skills-ko --list

# 원본 저장소에서 설치
npx skills add coreyhaines31/marketingskills --all
```

CLI가 설치된 에이전트를 감지해 어디에 설치할지 묻습니다. Claude Code는 `.claude/skills/`에, 범용 에이전트는 `.agents/skills/`에 공유 설치됩니다.

> [!TIP]
> **에이전트 세션 안에서** 명령을 실행하면(예: Claude Code에게 설치를 부탁) CLI가 비대화형으로 돌아 범용 `.agents/skills/`에만 설치될 수 있고, Claude Code는 그 폴더를 읽지 않습니다. 에이전트를 명시하세요:
>
> ```bash
> npx skills add pyojeonglim/ai-marketing-skills-ko -a claude-code
> ```

[GitHub CLI](https://cli.github.com/manual/gh_skill)로도 설치할 수 있습니다:

```bash
gh skill install pyojeonglim/ai-marketing-skills-ko --all
```

`--all` 없이 쓰면 어떤 스킬을 설치할지 묻습니다. 에이전트가 실행할 때는 `--all`을, `.claude/skills/`에 넣으려면 `--agent claude-code`를 붙이세요. 이 명령은 프리뷰입니다.

### 방법 2: Claude Code 플러그인

Claude Code 내장 플러그인 시스템으로 설치합니다:

```bash
# 마켓플레이스 추가 (한국어판)
/plugin marketplace add pyojeonglim/ai-marketing-skills-ko

# 마케팅 스킬 전체 설치
/plugin install marketing-skills
```

> **참고:** `/plugin`은 대화형 Claude Code CLI 세션에서만 쓸 수 있습니다. Claude Code on the web, GitHub Actions 등 비대화형·원격 환경에서는 `claude plugin` CLI 명령을 쓰세요:
>
> ```bash
> claude plugin marketplace add pyojeonglim/ai-marketing-skills-ko
> claude plugin install marketing-skills@marketingskills
> ```

### 방법 3: OpenAI Codex 플러그인

```bash
# 마켓플레이스 추가 (한국어판)
codex plugin marketplace add pyojeonglim/ai-marketing-skills-ko

# Codex 세션 안에서 /plugins 로 들어가 설치
/plugins
```

**marketing-skills**를 선택하면 전체 스킬이 설치됩니다. 새 릴리스를 받으려면 `codex plugin marketplace upgrade`를 실행하세요.

### 방법 4: 클론해서 복사

```bash
git clone https://github.com/pyojeonglim/ai-marketing-skills-ko.git
cp -r ai-marketing-skills-ko/skills/* .agents/skills/
```

### 방법 5: Git 서브모듈

```bash
git submodule add https://github.com/pyojeonglim/ai-marketing-skills-ko.git .agents/ai-marketing-skills
```

그다음 `.agents/ai-marketing-skills/skills/`에서 스킬을 참조합니다.

### 방법 6: 포크해서 커스터마이즈

1. 이 저장소를 포크
2. 필요에 맞게 스킬 수정
3. 포크를 프로젝트에 클론

### 방법 7: SkillKit (멀티 에이전트)

[SkillKit](https://github.com/rohitg00/skillkit)으로 여러 AI 에이전트(Claude Code, Cursor, Copilot 등)에 설치합니다:

```bash
npx skillkit install pyojeonglim/ai-marketing-skills-ko
npx skillkit install pyojeonglim/ai-marketing-skills-ko --skill cro copywriting
npx skillkit install pyojeonglim/ai-marketing-skills-ko --list
```

### 방법 8·9: Claude Web / Perplexity Computer 스킬 ZIP

스킬별 `<name>-claude-web.zip`·`<name>-perplexity.zip`은 **원본 저장소** [Releases](https://github.com/coreyhaines31/marketingskills/releases/latest)에서 받습니다. 이 한국어판 저장소에는 릴리스 ZIP을 만들지 않았습니다. 사용법은 원본 README와 동일합니다 — Claude는 **Customize → Skills → + Create skill → Upload a skill**, Perplexity Computer는 **Plugins → Add custom → Skill → Upload skill**에서 업로드합니다. GitHub이 릴리스마다 붙이는 **Source code (zip)** 파일은 저장소 전체라서 업로드하면 거부됩니다.

## v1.x → v2.0 업그레이드

v2.0에서 17개 스킬 이름이 바뀌고 `page-cro` + `form-cro`가 하나의 `cro` 스킬로 합쳐졌습니다. v1.x를 설치해 둔 폴더에는 옛 이름 폴더가 남을 수 있으니 정리하세요:

```bash
# 스킬을 설치한 폴더에서 (예: .agents/skills/ 또는 .claude/skills/)
rm -rf page-cro form-cro \
       ab-test-setup analytics-tracking aso-audit competitor-alternatives \
       email-sequence free-tool-strategy launch-strategy onboarding-cro \
       paid-ads paywall-upgrade-cro popup-cro pricing-strategy \
       product-marketing-context referral-program schema-markup \
       signup-flow-cro social-content
```

그다음 평소 방법으로 v2.0 스킬을 다시 설치합니다(`npx skills add pyojeonglim/ai-marketing-skills-ko --all`).

### 제품 마케팅 컨텍스트 파일 이전

v2.0에서 컨텍스트 파일이 `.claude/` → `.agents/`로 옮겨지고 이름이 `product-marketing-context.md` → `product-marketing.md`로 바뀌었습니다.

```bash
mkdir -p .agents
# v2.0 파일 (또는 새 이름으로 바꿔 둔 이전 파일)
mv .claude/product-marketing.md .agents/product-marketing.md 2>/dev/null
# 이전 이름을 쓰던 파일
mv .claude/product-marketing-context.md .agents/product-marketing.md 2>/dev/null
```

스킬들은 `.claude/`와 옛 파일명 `product-marketing-context.md`도 폴백으로 확인하므로, 옮기지 않아도 동작은 깨지지 않습니다.

### 에이전시용 클라이언트별 폴더

단일 브랜드는 기본 `.agents/product-marketing.md` 파일을 씁니다. 여러 고객을 운영하는 에이전시는 고객별 `product-marketing.md`(같은 형식, 고객별 점검 파일 포함)를 `.agents/brands/<slug>/` 또는 `./brands/<slug>/`에 두고, 스킬을 실행할 때 고객 폴더 이름을 말하면 됩니다.

### 전체 이름 변경표

| 옛 이름 | 새 이름 |
|-----|-----|
| `ab-test-setup` | `ab-testing` |
| `analytics-tracking` | `analytics` |
| `aso-audit` | `aso` |
| `competitor-alternatives` | `competitors` |
| `email-sequence` | `emails` |
| `form-cro` | `cro`에 통합 |
| `free-tool-strategy` | `free-tools` |
| `launch-strategy` | `launch` |
| `onboarding-cro` | `onboarding` |
| `page-cro` | `cro` |
| `paid-ads` | `ads` |
| `paywall-upgrade-cro` | `paywalls` |
| `popup-cro` | `popups` |
| `pricing-strategy` | `pricing` |
| `product-marketing-context` | `product-marketing` |
| `referral-program` | `referrals` |
| `schema-markup` | `schema` |
| `signup-flow-cro` | `signup` |
| `social-content` | `social` |

## 사용법

설치 후에는 에이전트에게 마케팅 작업을 그냥 부탁하면 됩니다:

```text
"이 랜딩 페이지 전환율 좀 올려 줘"
→ cro 스킬 사용

"SaaS 홈페이지 카피 써 줘"
→ copywriting 스킬 사용

"가입 전환 추적 세팅해 줘"
→ analytics 스킬 사용

"웰컴 이메일 5통 시퀀스 만들어 줘"
→ emails 스킬 사용
```

직접 호출할 수도 있습니다:

```text
/cro
/emails
/seo-audit
```

## 스킬 카테고리

### 전환 최적화 (Conversion Optimization)
- `cro` — 페이지와 폼
- `signup` — 가입 플로우
- `onboarding` — 가입 후 활성화
- `popups` — 모달·오버레이
- `paywalls` — 인앱 업그레이드 순간

### 콘텐츠·카피 (Content & Copy)
- `copywriting` — 마케팅 페이지 카피
- `copy-editing` — 기존 카피 편집·퇴고
- `cold-email` — B2B 콜드 아웃리치 이메일·시퀀스
- `emails` — 자동 이메일 플로우
- `social` — 소셜 미디어 콘텐츠
- `image` — AI 이미지 생성·디자인 도구·최적화
- `video` — AI 도구·코드로 만드는 영상
- `sms` — SMS·MMS·WhatsApp

### SEO·검색 발견 (SEO & Discovery)
- `seo-audit` — 기술·온페이지 SEO
- `ai-seo` — AI 검색 최적화(AEO, GEO, LLMO)
- `link-building` — AI 인용 페이지의 링크·언급 확보
- `programmatic-seo` — 대량 페이지 생성
- `site-architecture` — 페이지 계층, 내비게이션, URL 구조
- `competitors` — 비교·대안 페이지
- `schema` — 구조화 데이터
- `aso` — 앱스토어 최적화

### 유료·유통 (Paid & Distribution)
- `ads` — Google·Meta·LinkedIn 광고 캠페인
- `events` — 웨비나, 컨퍼런스, 스폰서십, 연사
- `ad-creative` — 광고 소재 대량 생성·반복 개선
- `social` — 소셜 미디어 일정·전략

### 측정·실험 (Measurement & Testing)
- `analytics` — 이벤트 추적 세팅
- `conversion-tracking` — 픽셀, 전환 태그, 서버사이드 전달, 추적 감사
- `attribution` — 어트리뷰션·증분성
- `ab-testing` — 실험 설계

### 유지·리텐션 (Retention)
- `churn-prevention` — 해지 플로우, 세이브 오퍼, 결제 복구
- `community-marketing` — 커뮤니티

### 성장 엔지니어링 (Growth Engineering)
- `co-marketing` — 파트너 발굴·공동 캠페인
- `free-tools` — 마케팅용 무료 도구·계산기
- `referrals` — 추천·제휴(어필리에이트) 프로그램
- `lead-magnets` — 리드 마그넷
- `directory-submissions` — 디렉터리 등록

### 전략·수익화 (Strategy & Monetization)
- `marketing-ideas` — SaaS 마케팅 아이디어 139가지
- `marketing-psychology` — 멘탈 모델·심리학
- `marketing-plan` — 전체 마케팅 플랜
- `launch` — 제품 출시·발표
- `pricing` — 가격·패키징·수익화
- `offers` — 오퍼 설계
- `reverse-engineer-marketing` — 어떤 회사의 성장도 뜯어보는 역공학
- `customer-research` — 고객 조사
- `competitor-profiling` — 경쟁사 프로필
- `marketing-council` — 전문가 패널 시뮬레이션
- `marketing-loops` — 반복 실행 마케팅 루프
- `influencer-marketing` — 인플루언서 파트너십
- `public-relations` — 언론·PR

### 세일즈·RevOps (Sales & RevOps)
- `revops` — 리드 라이프사이클, 스코어링, 라우팅, 파이프라인 관리
- `sales-enablement` — 세일즈 덱, 원페이저, 반론 문서, 데모 스크립트
- `cold-email` — 아웃바운드 이메일
- `prospecting` — 잠재고객 발굴

### 기초 컨텍스트
- `product-marketing` — 모든 스킬이 먼저 읽는 제품 마케팅 컨텍스트 문서

## 참고 라이브러리

- [design-skills](https://github.com/zstvns/design-skills) (Zach Stevens): 브랜드, 로고, 웹, 인쇄물, 모션 디자인 스킬. `.agents/product-marketing.md`에서 고객·보이스·경쟁사를 읽고 `.agents/brand.md`·`.agents/design.md`를 써 두면 `image`·`ad-creative`·`video`·`social`·`sales-enablement`가 색·서체·로고 파일을 가져다 씁니다.
- [marketingskills-tr](https://github.com/berkantshn/marketingskills-tr) (FALCREB): 이 스킬들의 터키어 번역판(55개 스킬, MIT).

## 기여하기

스킬을 개선할 방법이 있거나 새 스킬을 제안하고 싶다면 PR과 이슈를 환영합니다. 원본 가이드라인은 [CONTRIBUTING.md](CONTRIBUTING.md)를 보세요.

## 라이선스

[MIT](LICENSE) — 원본 [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills)의 라이선스와 저작권 표시(Copyright (c) 2025 Corey Haines)를 그대로 유지합니다. 마음껏 쓰고 바꿔도 됩니다.
