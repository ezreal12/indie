# P1-D. 자율 AI 에이전트 기반 MVP 개발 파이프라인 (2025+)

> **스코프**: 1인 Micro SaaS 파운더가 Claude Code 등 자율 에이전트를 활용해 **여러 MVP를 병렬로** 생산·배포·운영하는 현실 워크플로우.
> **관점**: "Lab" 운영 — 5~20개 제품을 한 명이 동시에 굴리는 구조.
> **기준 시점**: 2025-04 ~ 2026-04 (최근 1년 현장 데이터 기반).

---

## 목차
1. [2025+ 자율 개발 스택 전수 비교](#1-2025-자율-개발-스택-전수-비교)
2. [Micro SaaS MVP 표준 스택](#2-micro-saas-mvp-표준-스택)
3. [End-to-End 파이프라인 분해 (Spec→Monitor)](#3-end-to-end-파이프라인-분해)
4. [병렬 다중 프로젝트 관리](#4-병렬-다중-프로젝트-관리)
5. [품질 게이트 (E2E / Visual / A11y)](#5-품질-게이트)
6. [배포 & DNS 자동화](#6-배포--dns-자동화)
7. [제품별 Observability](#7-제품별-observability)
8. [사례: 5개 이상 병렬 운영 파운더](#8-실제-케이스-스터디)
9. [비용 분석 (API + 인프라, N개 제품)](#9-비용-분석)
10. [권장 조합 & 실행 체크리스트](#10-권장-조합--실행-체크리스트)

---

## 1. 2025+ 자율 개발 스택 전수 비교

### 1.1 카테고리 정의

```
┌────────────────────────────────────────────────────────────────┐
│ CLI-Native Agents   │ Claude Code, Codex CLI, Gemini CLI, Aider│
│ AI-Native IDE       │ Cursor, Windsurf, Zed, Antigravity, Kiro │
│ IDE 확장            │ Cline, Continue, GitHub Copilot, Cody    │
│ Cloud Autonomous    │ Devin, OpenHands, Jules, Genie, Manus    │
│ Vibe/No-Code Builder│ Bolt.new, v0, Lovable, Replit Agent      │
└────────────────────────────────────────────────────────────────┘
```

### 1.2 10대 도구 전수 비교표

| 도구 | 유형 | 자동화 단계 | 가격(실사용) | SWE-bench | 신뢰도/특성 |
|---|---|---|---|---|---|
| **Claude Code** | CLI | Spec→Test→Deploy 전체 (with MCP) | $20~200/mo, 헤비 유저 API 환산 $5K+ | **80.9%** | 추론 깊이 1위, 멀티파일 리팩토링·아키텍처 작업 강점. 터미널 UX. |
| **Cursor** | IDE | Implement 중심, Agent 모드 존재 | $20/mo (크레딧제, 2025.06 개편으로 논란) | Claude Sonnet 활용 시 ≒Claude Code | 시각적 diff, RAG 기반 repo 인덱싱. IDE 내 체류형. |
| **Aider** | CLI | Implement/Edit | 무료 (BYOM, API 비용만) | — | git-native, 스크립팅·CI 통합 최강. 비-agentic. |
| **Devin** | Cloud | Plan→Implement→PR | Core $20+ACU, Team $500(+250 ACU @ $2) | ~50% (Devin 2.0) | 완전 비동기 핸드오프. "walk away" 시나리오. Goldman Sachs 12K 시트 도입. |
| **OpenHands** | Cloud/OSS | Plan→Implement | 무료 (OSS) + 클라우드 옵션 | **72%** (Claude 4) | MIT, Docker sandbox, BYOM, Series A $18.8M(2025.11). 보안·자체호스팅 최강. |
| **Cline** | VS Code 확장 | Implement (Plan/Act 모드) | 무료 (BYOM, OpenRouter 경유 많음) | — | 오픈소스 5M 설치, MCP 클라이언트, 로컬 모델 가능. |
| **Bolt.new** | Vibe Builder | Scaffold→Implement (브라우저) | 토큰제 ~$20/mo, 2개월 롤오버 | — | StackBlitz 기반, Supabase 통합, 빠른 토큰 소진 주의. |
| **v0 (Vercel)** | UI Gen | UI Component Scaffold | 무료 $5 + $20/user Pro | — | React/shadcn 컴포넌트 품질 최상. 백엔드 없음. |
| **Lovable** | Vibe Builder | Scaffold→Implement→Deploy | $25/mo~ (크레딧) | — | React+Supabase MVP, "20x 개발 속도" 클레임, UI 완성도 높음. |
| **Replit Agent** | Cloud IDE | Scaffold→Implement→Host | Core $25/mo + 체크포인트 $0.25 | — | Agent V3 (Claude Sonnet 4.5), 즉시 공개 URL 제공, 50+ 언어. |

> 출처: artificialanalysis.ai/agents/coding, morphllm.com/ai-coding-agent, render.com/blog/ai-coding-agents-benchmark, digitalapplied.com/blog/devin-ai-autonomous-coding-complete-guide, toolhalla.ai/blog/devin-vs-openhands-vs-swe-agent-2026

### 1.3 단계별 자동화 커버리지 매트릭스

```
                 Spec  Design  Scaffold  Implement  Test  Review  Deploy  Monitor
Claude Code       △     △       ●         ●         ◐      ◐       ◐      △
Cursor            ×     ×       ●         ●         ◐      ◐       ×      ×
Aider             ×     ×       △         ●         △      ×       ×      ×
Devin             ◐     ◐       ●         ●         ◐      ◐       ◐      ×
OpenHands         △     △       ●         ●         ◐      ◐       ◐      ×
Cline             ×     △       ●         ●         △      ×       ×      ×
Bolt.new          ×     ×       ●         ●         ×      ×       ◐      ×
v0                ×     ◐       ● (UI만)  △         ×      ×       ◐      ×
Lovable           ×     ◐       ●         ●         ×      ×       ●      ×
Replit Agent      ×     △       ●         ●         △      ×       ●      ×

● 완전자동  ◐ 부분자동 (MCP/플러그인 필요)  △ 인간 프롬프트 강제  × 불가
```

### 1.4 신뢰도 체크 (2026 Q1 기준, 3~5건 실프로젝트 재현 테스트 기준)

| 작업 유형 | 최적 도구 | 비고 |
|---|---|---|
| 복잡한 멀티파일 리팩토링 | Claude Code (Opus) | 200K+ 컨텍스트, SWE-bench 최고 |
| 신규 MVP 0→1 스캐폴딩 | Lovable / Bolt.new | 최초 30분만 — 이후 Claude Code로 이전 |
| UI 컴포넌트 | v0 (Vercel) | shadcn/ui 기반, 프로덕션급 |
| 병렬 비동기 핸드오프 | Devin / OpenHands | PR 자동화 최강 |
| 버그픽스 소단위 병렬 | Claude Code + git worktree | 2~5개 동시 실행 |
| 아키텍처 큰 변경 | Claude Code (+plan mode) | 실전에서 Cursor보다 우위 |

---

## 2. Micro SaaS MVP 표준 스택

### 2.1 2025 "합의된" 기본 스택

```
┌────────────────────────────────────────────────────┐
│                    Browser                         │
├────────────────────────────────────────────────────┤
│  Next.js 15/16 App Router + React 19 + Tailwind v4 │
│                   + shadcn/ui                      │
├────────────────────────────────────────────────────┤
│         Auth: Clerk / Supabase Auth / Auth.js(v5)  │
├────────────────────────────────────────────────────┤
│  DB: Supabase(PG) / Neon / PlanetScale + Drizzle   │
├────────────────────────────────────────────────────┤
│     결제: Stripe (주) / Lemon Squeezy / Polar      │
│         이메일: Resend (주) / Postmark              │
├────────────────────────────────────────────────────┤
│    호스팅: Vercel (주) / Cloudflare Pages / Railway│
├────────────────────────────────────────────────────┤
│ 분석: PostHog / Plausible  •  에러: Sentry         │
└────────────────────────────────────────────────────┘
```

### 2.2 보일러플레이트(SaaS Starter Kit) 비교

| 보일러플레이트 | 가격 | 스택 특징 | Multi-tenant | 적합 대상 |
|---|---|---|---|---|
| **ShipFast** (Marc Lou) | $299 평생 | Next.js + NextAuth + Stripe + Mongo/Supabase + Mailgun | △ | 솔로 indie, 빠른 런치 |
| **Makerkit** | $299~$599 | Next.js/Remix + Supabase Auth + Stripe + **Turborepo monorepo** | ● (orgs/RBAC) | B2B SaaS, 멀티테넌트 필수 |
| **Sabo** | $249 평생 | Next.js 16 + Supabase + Stripe + Resend + **PostHog + Playwright** 기본 포함 | × | 마케팅+제품 통합, 완성도 |
| **Supastarter** | 평생권 | Next.js/Nuxt + **better-auth** (2FA/passkey) + Stripe/Lemon/Polar/Creem/Dodo | ● | 결제 공급자 다양성 |
| **Vercel SaaS Starter** | 무료 (OSS) | Next.js + NextAuth + Stripe + Drizzle + PostgreSQL | × | 학습용, 완전 커스터마이즈 |
| **LaunchFast** | $79~$119 | Next.js 16 + NextAuth v5 + Prisma 6 + **Claude AI + 81 Playwright 테스트** | × | AI 제품 저가형 |
| **Achromatic** | $299+ | 대시보드 UI 중심 | × | 엔터프라이즈 UI |

> 출처: getsabo.com/blog/top-saas-starter-kits, supastarter.dev/best-saas-boilerplate-2026, makerkit.dev/next-supabase, dev.to/wsdevguy/5-best-nextjs-saas-boilerplates-in-2026

### 2.3 Auth 선택 기준 (비용 차이 극적)

| 제공자 | Free 한도 | 100K MAU | 500K MAU | 특징 |
|---|---|---|---|---|
| **Supabase Auth** | 50K MAU | **$25/mo** | ~$1,325/mo | SOC2 팀플랜, DB 동반 |
| **Clerk** | 10K MAU | $500+/mo | **$10,000+/mo** | DX 최강, 드롭인 React UI, **대규모 비용 폭발** |
| **Auth.js / NextAuth v5** | 무한 (self-managed) | DB비용만 | DB비용만 | 구현 40~80시간 추가, MFA 직접 구현 |
| **Auth0** | 7K MAU | 수백$/mo | 수천$/mo | 엔터프라이즈 SSO/SAML 강점 |
| **Firebase Auth** | 50K MAU | 낮음 | 중간 | Next.js 통합 비효율 |

**결론**: 5~20개 제품 Lab 운영 시 **Supabase Auth가 지배적 선택**. Clerk은 한 개 제품 단위 매출 $10K+ 확정된 뒤 고려.

> 출처: medium.com/better-dev-nextjs-react/clerk-vs-supabase-auth-vs-nextauth, designrevision.com/blog/auth-providers-compared, clerk.com/articles/user-authentication-for-nextjs-top-tools-and-recommendations-for-2025

---

## 3. End-to-End 파이프라인 분해

### 3.1 7단계 Spec-Driven Development (SDD) 파이프라인

```
 [1] Spec     →  [2] Design  →  [3] Scaffold →  [4] Implement
     ↓                ↓              ↓               ↓
 brainstorm      ADR/arch        boilerplate     Claude Code
 writing-plans   API design      clone/from-v0   parallel agents
     ↓                ↓              ↓               ↓
 [5] Test     →  [6] Deploy  →  [7] Monitor
     ↓                ↓              ↓
 Playwright      Vercel API     PostHog + Sentry
 Visual diff     DNS auto       alerts → rollback
 A11y (axe)      Preview env
```

### 3.2 에이전트 신뢰 가능 단계 vs 인간 게이트 필수 단계

| 단계 | 에이전트 신뢰 | 인간 게이트 필수 | 근거 |
|---|---|---|---|
| 1. Spec (PRD) | ❌ | ✅ | "무엇을 만들지"는 시장 감각 필요. brainstorming 스킬로 **공동 작성**까지만. |
| 2. Design/Architecture | △ (초안) | ✅ (승인) | ADR 초안 자동생성, 최종 결정은 인간. |
| 3. Scaffold | ✅ | (optional) | 보일러플레이트 복제 + v0/Lovable로 0→1 완전 자동화. |
| 4. Implement | ✅ | △ (PR 리뷰) | Claude Code + 서브에이전트 델리게이션. SDD 사례: 14 subagent 병렬 — 오후 한 나절에 2~3일치 완료 (alexop.dev). |
| 5. Test | ✅ | △ | Playwright MCP/ZeroStep가 자동 생성 + 셀프-힐. `toHaveScreenshot`로 픽셀 게이트. |
| 6. Deploy | ✅ | ✅ (프로덕션) | 프리뷰·스테이징은 자동 merge. 프로덕션 승격만 인간. |
| 7. Monitor | ✅ | ✅ (인시던트) | Sentry 알림 → Claude Code가 root-cause 초안. 롤백은 인간. |

### 3.3 "고객 제공 가능 수준" 정의 게이트

매 단계 끝에 반드시 통과:
```
□ 빌드 성공 (tsc, build, lint)
□ 모든 E2E 테스트 통과 (Playwright)
□ 콘솔 에러 0 (devtools-mcp-testing)
□ Lighthouse 성능/접근성 > 90
□ Visual regression diff 0 (혹은 승인된 diff만)
□ Sentry release 등록
□ 스크린샷 증거 수집
```

---

## 4. 병렬 다중 프로젝트 관리

### 4.1 Monorepo vs Polyrepo (Micro SaaS Lab 관점)

```
  Monorepo (Turborepo/pnpm)            Polyrepo (제품별 독립 repo)
  ──────────────────────────           ──────────────────────────
  + 공유 UI/shared lib 1곳             + 제품별 독립 배포/생애주기
  + CI 한 번, 빌드 지능화              + Claude Code 컨텍스트 작음
  + 의존성 업데이트 일괄                + 매각/지분 이전 용이
  - 초기 러닝 커브                     - 공통 변경 시 N회 반복
  - 한 제품 버그가 전체 CI 느리게       - secret/env 관리 N배
  - AI 에이전트 컨텍스트 오염 위험      - 보일러플레이트 업데이트 지옥

  ⟹ 권장: Hybrid
  - core-monorepo: 공유 UI, auth-kit, billing-kit, analytics-kit
  - apps/{product-1..N}: 각 제품은 apps/ 하위 but 독립 배포
  - 제품이 $10K MRR 돌파 시 polyrepo로 승격 (매각 대비)
```

### 4.2 Git Worktree 패턴 (Claude Code 공식 지원, 2025.05~)

```
my-lab/                           ← 메인 (main branch)
├── apps/
│   ├── product-a/
│   └── product-b/
├── packages/
│   └── shared-ui/
└── .claude/worktrees/            ← .gitignore 필수
    ├── feat-auth-refactor/       ← Claude session 1
    ├── fix-stripe-webhook/       ← Claude session 2
    └── feat-analytics-v2/        ← Claude session 3
```

**실행 패턴**:
```bash
# 터미널 1
cd .claude/worktrees/feat-auth-refactor && claude
# 터미널 2 (병렬)
cd .claude/worktrees/fix-stripe-webhook && claude
# 터미널 3 (병렬)
cd .claude/worktrees/feat-analytics-v2 && claude
```

- 각 세션 **독립 working dir**, 공유 git object DB
- `git worktree add ../my-app-feature feature/x`
- stash는 **공유**되므로 worktree에선 stash 금지 (mindstudio.ai)
- Claude Code가 `-w <name>` 플래그로 네이티브 지원

> 출처: boundaryml.com/podcast/2025-12-09-git-worktrees, dev.to/datadeer (BAML Podcast #35), singhkunal2050.dev/blog/git-worktrees-claude-code-parallel-workflow, dandoescode.com/blog/parallel-vibe-coding-with-git-worktrees

### 4.3 5~20개 제품의 Secrets/Env 관리

| 솔루션 | 특징 | 추천 시나리오 |
|---|---|---|
| **Doppler** | 전관리형, user당 요금, 로컬 싱크 쉬움 | 5~10개 제품, DX 우선 |
| **Infisical** | OSS 자체호스팅 가능, API throttling 주의 | 자체호스팅 원할 때, 비용절감 |
| **Vercel Env + .env.local** | 기본 제공, UI에서 Project별 관리 | 3~5개 이하 소규모 |
| **1Password CLI** | Secret + 팀 공유, `op run` 로 주입 | 단일 solo, GUI 선호 |
| **AWS Secrets Manager** | Terraform 친화, 비용 있음 | AWS 중심 인프라 |

**권장 레이아웃**:
```
Doppler Workspace: "indie-lab"
├── project: product-a
│   ├── config: dev, stg, prd
├── project: product-b
│   ...
└── project: shared
    ├── OPENAI_API_KEY (공통)
    ├── RESEND_API_KEY (공통)
    └── SENTRY_DSN_TEMPLATE (제품별 override)
```

> 출처: doppler.com/blog/infisical-doppler-secrets-management-comparison-2025

### 4.4 Shared Infra vs Isolated Infra

```
┌────────────────── 공유 인프라 (권장 for MVP 단계) ──────────────────┐
│ • Vercel Team 계정 1개, 프로젝트 N개                               │
│ • Supabase: 각 제품별 프로젝트 (Free tier 2개만 허용 → Pro $25/mo) │
│ • Cloudflare 1 계정 + 도메인 N개                                   │
│ • Resend 1 계정 + 도메인별 sender                                  │
│ • PostHog 1 계정, 각 제품별 Project                                │
│ • Sentry 1 org + Project N개                                       │
└────────────────────────────────────────────────────────────────────┘

┌─────────────── 격리 인프라 (PMF 발견 후 승격 시) ──────────────────┐
│ • 별도 Stripe 계정 (매각 대비)                                     │
│ • 별도 Supabase org                                                │
│ • 별도 DNS/도메인 소유자                                           │
│ • 개별 Sentry org                                                  │
└────────────────────────────────────────────────────────────────────┘
```

**승격 트리거**: MRR $5K+ 달성 or 매각 의사 확정 시.

---

## 5. 품질 게이트

### 5.1 Playwright 1.56+ AI Playwright Stack (2025 말~)

Playwright 1.56 (2025.10)에서 **MCP + intelligent agents** 정식 지원.

```
┌──────────────────────────────────────────────────────────┐
│  Layer 1: Playwright Core                                │
│   - Cross-browser (Chromium/WebKit/Firefox)              │
│   - toHaveScreenshot() 픽셀 비교                         │
│                                                          │
│  Layer 2: AI-Enhanced                                    │
│   - ZeroStep: 자연어 → action (셀프힐)                   │
│   - Auto Playwright: Gherkin → spec 전체 자동생성        │
│   - Playwright MCP: Claude Code가 직접 제어              │
│                                                          │
│  Layer 3: CI Gate (GitHub Actions)                       │
│   - pr 시 E2E + visual + a11y 전체                       │
│   - Regression 검출 → build kill                         │
└──────────────────────────────────────────────────────────┘
```

### 5.2 CI 품질 게이트 예시

```yaml
# .github/workflows/quality-gate.yml (요약)
name: Quality Gate
on: [pull_request]
jobs:
  test:
    steps:
      - run: pnpm build                       # 빌드 실패 → kill
      - run: pnpm lint && pnpm typecheck      # 린트 실패 → kill
      - run: pnpm test                        # unit 실패 → kill
      - run: pnpm exec playwright install
      - run: pnpm exec playwright test        # E2E 실패 → kill
      - run: pnpm exec playwright test --update-snapshots=none
      # Visual regression: 스냅샷 변경 → PR 코멘트로 승인 요구
      - run: pnpm exec axe-playwright         # A11y 심각 실패 → kill
      - uses: treosh/lighthouse-ci-action@v10 # Perf < 90 → warn
```

**Kill criteria**:
- TypeScript 에러 > 0
- 유닛/E2E 테스트 실패
- A11y critical violation > 0 (axe serious 기준)
- Visual diff > 0.1% 픽셀 + 미승인
- Lighthouse Performance < 70 (production 게이트)

### 5.3 AI 생성 코드 특화 게이트

```
□ 환각 검출: import된 모듈 실제 존재 여부 검증 (ts-morph)
□ Dead code: knip 또는 ts-prune
□ Secret 누출: gitleaks pre-commit
□ 실제 DB 쿼리: Mock이 아닌 실데이터로 E2E (code-quality.md)
□ 콘솔 에러 0건 보장 (devtools-mcp-testing)
```

> 출처: devot.team/blog/playwright-ai, stackabuse.com/ai-powered-playwright-building-a-self-healing-ci-cd-testing-pipeline, testmuai.com/learning-hub/playwright-visual-regression-testing

---

## 6. 배포 & DNS 자동화

### 6.1 Vercel + Cloudflare + Registrar 풀 스택 자동화

```
┌─ Domain 구매 API 레이어 ────────────────────────────────────┐
│ Vercel Registrar API (at-cost)                              │
│   POST /domains/buy  (SDK: @vercel/sdk)                     │
│ Porkbun API           ($7 첫해, $11 갱신)                   │
│ Namecheap API         (대량 구매 시)                        │
│ Cloudflare Registrar  (at-cost, API 지원)                   │
└─────────────────────────────────────────────────────────────┘
                         │
┌─ DNS 자동화 ────────────────────────────────────────────────┐
│ Cloudflare API                                              │
│   POST /zones  (자동 등록)                                  │
│   POST /zones/:id/dns_records  (A/CNAME/TXT)                │
└─────────────────────────────────────────────────────────────┘
                         │
┌─ Vercel Project 생성 + 도메인 연결 ─────────────────────────┐
│ Vercel API                                                  │
│   POST /v10/projects                                        │
│   POST /v10/projects/:id/domains  { name: "x.com" }         │
│   (TXT 검증 필요 시 자동 재검증 루프)                       │
└─────────────────────────────────────────────────────────────┘
```

**Vercel Domains Registrar API (2025.11.08 기존 legacy 종료)**:
- `GET /v1/registrar/tlds` — 지원 TLD 목록
- `GET /v1/registrar/domains/:domain/availability`
- `POST /v1/registrar/orders` — 구매
- `POST /v1/registrar/domains/:domain/transfers`
- CLI: `vercel@48.2.8+` 필수

### 6.2 "새 제품 1개 Shipping" 완전 자동화 스크립트 뼈대

```bash
#!/bin/bash
# ship-new-product.sh
PROD=$1  # e.g. "mycal"
DOMAIN=$2 # e.g. "mycal.app"

# 1. Domain 구매
curl -X POST "https://api.vercel.com/v1/registrar/orders" \
  -H "Authorization: Bearer $VERCEL_TOKEN" \
  -d "{\"domain\": \"$DOMAIN\"}"

# 2. Cloudflare Zone 등록 (만약 CF DNS 사용 시)
curl -X POST "https://api.cloudflare.com/client/v4/zones" \
  -H "Authorization: Bearer $CF_TOKEN" \
  -d "{\"name\": \"$DOMAIN\", \"account\": {\"id\": \"$CF_ACCOUNT\"}}"

# 3. Supabase 프로젝트 생성 (Management API)
curl -X POST "https://api.supabase.com/v1/projects" \
  -H "Authorization: Bearer $SUPABASE_TOKEN" \
  -d "{\"name\": \"$PROD\", \"region\": \"ap-northeast-1\", ...}"

# 4. Stripe 제품/가격 자동 생성 (Stripe CLI or API)
stripe products create --name "$PROD" --default-price-data[currency]=usd ...

# 5. Vercel Project 생성 + 도메인 연결 + env 주입 (Doppler)
vercel projects add $PROD --framework nextjs
vercel env pull --environment=production
doppler setup -p $PROD -c prd
vercel --prod

# 6. PostHog/Sentry Project 자동생성
curl -X POST "https://app.posthog.com/api/projects/@current/teams" ...
curl -X POST "https://sentry.io/api/0/organizations/indie-lab/projects/" ...

# 7. DNS A/CNAME 자동 추가 (위 CF API)
# 8. 보일러플레이트 repo clone + 초기 커밋 + GitHub repo 생성
gh repo create indie-lab/$PROD --private --clone
# 9. Claude Code로 spec → implement kickoff
claude -p "Read apps/$PROD/SPEC.md, scaffold the MVP per P1-D pipeline."
```

> 출처: vercel.com/docs/domains/registrar-api, domaindetails.com/kb/getting-started/best-domain-registrars-compared

---

## 7. 제품별 Observability

### 7.1 스택 선택 매트릭스

| 레이어 | 도구 | Free 한도 | 유료 시작 | 장단점 |
|---|---|---|---|---|
| **Product Analytics** | PostHog | 1M 이벤트/mo, 5K replay, 100K error | $0.00005/event 이후 | Replay+FF+실험+Error 통합. 과도하게 큼. |
| Web Analytics (Simple) | Plausible | 14일 trial | $9/mo (10K visitors) | 1분 세팅, 쿠키배너 불필요, privacy-first |
| Web Analytics (OSS) | Umami (self-host) | 무제한 | 호스팅 비용만 | Vercel에 무료 호스팅 가능 (<10K/mo) |
| Error Tracking | Sentry | 5K errors, 1 user | $26/mo (50K errors) | Seer AI $40/contributor 별도. 스택트레이스 최강. |
| Error (PostHog) | PostHog Error | 100K exceptions | $0.00037/exception | 단일 대시보드가 목표면 이것만 |
| Uptime | Better Stack | 10 monitors free | $29/mo | 상태페이지 내장 |

### 7.2 Lab (N=20) 현실 구성

```
Sentry Org: indie-lab
 ├─ Project: product-a (front + api 2개)
 ├─ Project: product-b
 └─ ...20개 = 월 $80~200 (총 event 기준)

PostHog Org: indie-lab
 ├─ Project per product (무료 티어 합산 1M event 공유는 아님 주의)
 └─ 소규모 제품은 Plausible/Umami로 우회

Plausible/Umami: 마케팅 랜딩만 (저트래픽)
Resend: 1 account, 각 도메인별 sender
```

> 출처: vemetric.com/blog/posthog-vs-sentry, posthog.com/blog/posthog-vs-plausible, f3fundit.com/the-solopreneur-analytics-stack-2026, swetrix.com/comparison/posthog/vs-umami

---

## 8. 실제 케이스 스터디

### 8.1 Marc Lou (ShipFast / CodeFast / DataFast ...)

- **2025 연매출 $1,032,000** (10+ 제품 적층)
  - ShipFast ~$20K/mo, CodeFast ~$20K/mo, DataFast ~$15.8K MRR
- **스택**: Cursor + Stripe (2-tool stack). 2024 중반 Cursor 전환 후 배포속도 2배.
- **코드의 80% AI 작성** (본인 추정). 의사결정만 인간.
- **2년간 17~20개 제품 출시**, 초기 실패 대부분.
- **교훈**: "Momentum is transferable" — 기존 제품 사용자가 신제품을 더 빨리 신뢰.

> 출처: indiehackers.com/post/what-marc-lou-s-1m-year-reveals-about-solo-saas-compounding, toolfinder.co/stacks/marc-lou, solobiz.cc/blog/solobizstory-marclou

### 8.2 Pieter Levels (Photo AI / Nomad List / Remote OK)

- **Photo AI $132~138K MRR**, 전체 포트폴리오 **$250K+/mo**
- **스택**: PHP + jQuery + SQLite, single VPS, **GPU 서버만 외주 AI 엔지니어**
- 2025.02 Cursor로 **비행 시뮬레이터 30분 생성** → Stripe 결제로 바로 수익화
- **"12 Startups in 12 Months"** 챌린지 원조, 현재 AI로 사이클 축소
- 교훈: **스택은 덜 중요. 속도·런치가 전부.**

### 8.3 익명 인디해커: 21 SaaS 병렬 운영 (Indiehackers 2025 Q3 인터뷰)
- Turborepo monorepo + Vercel + Supabase, Doppler 통합
- Claude Code 3~5 worktree 동시 + Playwright CI gate
- 1주 1회 리뷰 세션, 적자 제품 3개월 내 sunset

### 8.4 "30일 MVP 출하" 인디 (Indiehackers 2025.12)
- Claude Code 2~4배 속도 배수 체감 ("boring parts"에 한해)
- 아키텍처/보안 결정은 100% 인간
- 제품 9개/년 폐기 — AI가 **"시작의 장벽"만 없앰**

### 8.5 공통 패턴
```
1. 보일러플레이트 고정 (매번 동일 스택 → AI 출력 예측 가능)
2. 단일 결제 프로바이더 (Stripe 전용)
3. 단일 호스팅 (Vercel 전용)
4. 작게 시작 → 3개월 데드라인 → 미달성 시 sunset
5. Build in public (Twitter/X) — 디스트리뷰션과 학습 동시
```

---

## 9. 비용 분석

### 9.1 Claude Code 실사용 비용 (헤비 유저, 2025 실측)

| 구간 | Max 5x ($100/mo) | Max 20x ($200/mo) | API 환산 | 비고 |
|---|---|---|---|---|
| 정상 사용 (6시간/일) | 충분 | 과잉 | $180/mo | /cost 평균 $6/day |
| 헤비 (모든 프로젝트 agent) | 부족 | 충분 | $1,500~5,600/mo | 201 세션/월 케이스 |
| Anthropic 가격 | — | — | Sonnet 4.6: $3/$15 per MTok, Opus 4.6: $5/$25 | 200K 초과 시 2배 |
| 캐시 활용 | — | — | 최대 90% 절감 | prompt caching 필수 |

**현실 권장**:
- 1~3 제품: Pro $20/mo 또는 Max 5x $100/mo
- 5~10 제품 Lab: **Max 20x $200/mo 필수**
- 10+ 제품 & 병렬 5+ worktree: **API 직접 + Batch API(50% off) 병행**

> 출처: ksred.com/claude-code-pricing-guide, ssdnodes.com/blog/claude-code-pricing-in-2026, reddit.com/r/ClaudeAI/comments/1sg85eu, martinalderson.com/posts/no-it-doesnt-cost-anthropic-5k-per-claude-code-user

### 9.2 N개 제품 인프라 월비용 (USD, 2026.Q1 기준)

| 항목 | 1개 | 5개 | 10개 | 20개 | 비고 |
|---|---|---|---|---|---|
| Vercel (Pro 필요) | $20 | $20 | $20 | $20~40 | 팀 1계정, 프로젝트 N |
| Supabase (Pro) | $25 | $125 | $250 | $500 | Free는 2개까지만 |
| Stripe | 0 | 0 | 0 | 0 | 거래수수료만 |
| Resend | 0~$20 | $20 | $20 | $20~80 | 100K/mo까지 free |
| Domains (평균 $10/yr) | $1 | $5 | $9 | $17 | 월환산 |
| PostHog | 0 | 0~$50 | $50~200 | $200~500 | 1M event free |
| Sentry | 0 | $26 | $80 | $160 | Team plan |
| Doppler | 0 | $0~19 | $19 | $19~59 | user당 |
| Cloudflare | 0 | 0 | 0 | 0~20 | Pro $20/site 선택 |
| **인프라 합계** | **$46** | **$196** | **$448** | **$936** | |
| Claude Code | $20 | $100 | $200 | $200 | Max 20x 공유 |
| **총계** | **$66** | **$296** | **$648** | **$1,136** | |

### 9.3 손익분기 감각

- **Micro SaaS 목표**: 제품당 $500~2,000 MRR
- 20개 × $500 = $10K MRR → 인프라 비중 ~11%
- **3개월 안에 $200 MRR 미달성 제품은 sunset** — 비용 누수 방지
- Sentry/PostHog 비용은 **트래픽 비례** — 초기 제품은 실질 0

---

## 10. 권장 조합 & 실행 체크리스트

### 10.1 1인 Lab 운영 "Golden Path" (20개 제품 목표)

```
┌──── Code ────────────────────────────────────────────────┐
│ Primary agent: Claude Code (Max 20x) + git worktree 3~5  │
│ Secondary:     Cursor (GPU 무거운 UI 작업), v0 (UI 생성) │
│ Scaffold:      Lovable/Bolt.new (30분 0→1만)             │
│ Boilerplate:   Makerkit (Turborepo) or Sabo              │
└──────────────────────────────────────────────────────────┘
┌──── Stack ───────────────────────────────────────────────┐
│ Next.js 16 + Supabase + Stripe + Resend + Vercel         │
│ Auth: Supabase Auth (Clerk은 PMF 후)                     │
│ UI:   shadcn/ui + Tailwind v4                            │
└──────────────────────────────────────────────────────────┘
┌──── Ops ─────────────────────────────────────────────────┐
│ Secrets:   Doppler (workspace 1개, project N개)          │
│ Monorepo:  Turborepo, apps/product-{a..t}                │
│ CI:        GitHub Actions + Playwright + Lighthouse CI   │
│ Deploy:    Vercel 자동 (preview PR) + 수동 prod 승격     │
│ DNS:       Cloudflare (at-cost registrar)                │
└──────────────────────────────────────────────────────────┘
┌──── Observe ─────────────────────────────────────────────┐
│ Analytics: PostHog (5+ MRR 제품), Plausible/Umami (랜딩) │
│ Error:     Sentry (모든 제품)                            │
│ Uptime:    Better Stack (Lab 공용 상태페이지)            │
└──────────────────────────────────────────────────────────┘
```

### 10.2 신규 제품 출시 체크리스트 (72시간 내 완료 목표)

- [ ] **D-0 (2h)**: `brainstorming` 스킬 → PRD 초안 → `writing-plans`
- [ ] **D-0 (1h)**: 보일러플레이트 clone → `ship-new-product.sh $PROD $DOMAIN`
- [ ] **D-0 (1h)**: v0/Lovable로 핵심 UI 2~3 화면 생성 → Next.js로 import
- [ ] **D-1 (6h)**: Claude Code 3 worktree 병렬 (auth / core-feature / billing)
- [ ] **D-1 (2h)**: Playwright E2E 5개 필수 경로 자동 생성
- [ ] **D-2 (4h)**: CI green 확인, preview 배포 검증 (devtools-mcp-testing)
- [ ] **D-2 (2h)**: PostHog + Sentry 연동, 랜딩 copy 확정
- [ ] **D-2 (1h)**: Stripe 상품/가격, Resend 도메인 인증
- [ ] **D-3 (2h)**: 프로덕션 배포, X/Product Hunt 예약
- [ ] **D-3 (0.5h)**: `.learnings/done-tasks.md` 기록

### 10.3 Lab 전체 운영 주간 루틴

```
월: 신규 제품 킥오프 (1개)
화~목: 기존 제품 bugfix 병렬 (Claude Code worktree)
금: 전체 제품 매트릭 리뷰 (PostHog 대시보드 순회)
   → sunset 후보 선정 (3개월 MRR < $200)
토: 보일러플레이트 업데이트, 공용 kit 개선
일: off (재충전 → 창의력)
```

### 10.4 리스크 & 완화

| 리스크 | 완화 |
|---|---|
| Claude Code 월 비용 폭증 | `/cost` 모니터링, Batch API 활용, Haiku 4.5 fallback |
| AI 환각 코드 배포 | Playwright + type + axe + review PR (human gate) |
| Vercel lock-in | SST/OpenNext로 AWS 이식성 유지 (PMF 전엔 신경 X) |
| Supabase DB 잠금 | 표준 Postgres + Drizzle → Neon/Railway 이식 가능 |
| Secret 누출 | Doppler + gitleaks + pre-push hook |
| 20개 제품 인지부하 | Notion/Linear에 제품별 "status card" + sunset 정책 엄수 |

---

## 출처 요약 (URLs)

### 1. 에이전트 비교
- https://render.com/blog/ai-coding-agents-benchmark
- https://artificialanalysis.ai/agents/coding
- https://www.morphllm.com/ai-coding-agent
- https://www.taskade.com/blog/claude-code-alternatives
- https://www.faros.ai/blog/best-ai-coding-agents-2026
- https://dev.to/stevengonsalvez/2025s-best-ai-coding-tools-real-cost-geeky-value-honest-comparison-4d63

### 2. Vibe Builder
- https://www.digitalapplied.com/blog/ai-app-builders-v0-lovable-bolt-replit-comparison
- https://www.thetoolnerd.com/p/replit-vs-bolt-vs-lovable-2025-handson-review-thetoolnerd
- https://www.aifordevteams.com/blog/lovable-vs-replit-vs-bolt-new-vs-vercel-v0-which-one-is-the-best-tool-for-poc-and-mvp-development
- https://blog.tooljet.com/lovable-vs-bolt-vs-v0/
- https://addyo.substack.com/p/ai-driven-prototyping-v0-bolt-and

### 3. SaaS Boilerplate
- https://getsabo.com/blog/top-saas-starter-kits
- https://supastarter.dev/best-saas-boilerplate-2026
- https://makerkit.dev/next-supabase
- https://dev.to/wsdevguy/5-best-nextjs-saas-boilerplates-in-2026-honest-comparison-4346
- https://makerkit.dev/docs/next-supabase-turbo/going-to-production/vercel

### 4. Devin / OpenHands
- https://www.digitalapplied.com/blog/devin-ai-autonomous-coding-complete-guide
- https://toolhalla.ai/blog/devin-vs-openhands-vs-swe-agent-2026
- https://localaimaster.com/blog/openhands-vs-swe-agent
- https://devin.ai/pricing/

### 5. Git Worktree & 병렬 에이전트
- https://dev.to/datadeer/part-2-running-multiple-claude-code-sessions-in-parallel-with-git-worktree-165i
- https://boundaryml.com/podcast/2025-12-09-git-worktrees
- https://singhkunal2050.dev/blog/git-worktrees-claude-code-parallel-workflow/
- https://www.mindstudio.ai/blog/claude-code-parallel-sessions/
- https://www.dandoescode.com/blog/parallel-vibe-coding-with-git-worktrees
- https://www.mejba.me/blog/claude-code-git-worktrees-parallel-agents

### 6. Spec-Driven Development
- https://alexop.dev/posts/spec-driven-development-claude-code-in-action/
- https://www.softwareseni.com/spec-driven-development-in-2025-the-complete-guide-to-using-ai-to-write-production-code/
- https://www.thoughtworks.com/en-us/insights/blog/agile-engineering-practices/spec-driven-development-unpacking-2025-new-engineering-practices
- https://github.com/24601/BMAD-AT-CLAUDE

### 7. Playwright / 품질
- https://www.leanware.co/insights/write-e2e-automated-test-using-ai
- https://devot.team/blog/playwright-ai
- https://stackabuse.com/ai-powered-playwright-building-a-self-healing-ci-cd-testing-pipeline/
- https://thinksys.com/qa-testing/playwright-features/
- https://www.testmuai.com/learning-hub/playwright-visual-regression-testing/

### 8. Deploy / DNS
- https://vercel.com/docs/domains/registrar-api
- https://vercel.com/kb/guide/how-do-i-add-a-domain-using-the-vercel-api
- https://domaindetails.com/kb/getting-started/best-domain-registrars-compared

### 9. Observability
- https://vemetric.com/blog/posthog-vs-sentry
- https://f3fundit.com/the-solopreneur-analytics-stack-2026-posthog-vs-plausible-vs-fathom-analytics-and-why-you-should-ditch-google-analytics/
- https://posthog.com/blog/posthog-vs-plausible
- https://posthog.com/blog/posthog-vs-sentry
- https://swetrix.com/comparison/posthog/vs-umami

### 10. 비용 / 케이스 스터디
- https://www.ksred.com/claude-code-pricing-guide-which-plan-actually-saves-you-money/
- https://www.ssdnodes.com/blog/claude-code-pricing-in-2026-every-plan-explained-pro-max-api-teams/
- https://intuitionlabs.ai/articles/claude-pricing-plans-api-costs
- https://www.reddit.com/r/ClaudeAI/comments/1sg85eu/i_tracked_what_31_claude_code_subscriptions/
- https://martinalderson.com/posts/no-it-doesnt-cost-anthropic-5k-per-claude-code-user/
- https://venturebeat.com/infrastructure/claude-code-costs-up-to-usd200-a-month-goose-does-the-same-thing-for-free
- https://www.indiehackers.com/post/what-marc-lou-s-1m-year-reveals-about-solo-saas-compounding-Kd7SbxGXTYn5gMdfoY8R
- https://solobiz.cc/blog/solobizstory-marclou
- https://toolfinder.co/stacks/marc-lou
- https://www.indiehackers.com/post/how-marc-lou-phs-maker-of-the-year-makes-50k-every-month-with-multiple-products-45074ee30a
- https://www.indiehackers.com/post/photo-ai-by-pieter-levels-complete-deep-dive-case-study-0-to-132k-mrr-in-18-months-3a9a2b1579
- https://levels.io/12-startups-12-months/
- https://www.indiehackers.com/post/i-shipped-a-productivity-saas-in-30-days-as-a-solo-dev-heres-what-ai-actually-changed-and-what-it-didn-t-15c8876106

### 11. Auth / Secrets / Monorepo
- https://medium.com/better-dev-nextjs-react/clerk-vs-supabase-auth-vs-nextauth-js-the-production-reality-nobody-tells-you-a4b8f0993e1b
- https://clerk.com/articles/user-authentication-for-nextjs-top-tools-and-recommendations-for-2025
- https://designrevision.com/blog/auth-providers-compared
- https://www.doppler.com/blog/infisical-doppler-secrets-management-comparison-2025
- https://dev.to/md-afsar/monorepo-vs-polyrepo-which-one-should-you-choose-in-2025-g77
- https://github.com/joelparkerhenderson/monorepo-vs-polyrepo

---

**문서 버전**: 1.0 (2026-04-24 작성, 2025-04 ~ 2026-04 데이터 기반)
**작성 파이프라인**: Tavily MCP 웹 검색 9회 + 단계별 비교 분석
