# P1-E. Sales, Marketing, Analytics & Kill/Iterate Framework for Indie SaaS Portfolio
> 1인 운영자가 Micro SaaS 랩(여러 제품 동시 운영)을 체계적으로 굴리기 위한 영업·마케팅·분석·사망판정 통합 플레이북 (2025+)
> 작성일: 2026-04-24 / 연구 범위: Phase 1-E

---

## 0. Executive Summary

1인 Micro SaaS 포트폴리오 운영자의 핵심 과제는 **"무엇을 만들지"가 아니라 "무엇을 죽일지 언제 판단할지"**이다. Pieter Levels는 70개 이상의 제품을 런칭했고 그 중 소수만이 살아남았다. Marc Lou는 "2주 안에 지표가 안 나오면 다음 것"을 원칙으로 $100k+/월을 구축했다. Paul Graham의 "default alive/dead"는 이 판단을 숫자로 정량화한다.

이 문서는:
- **런칭 채널 8개** (PH / Show HN / Reddit / X / SEO pSEO / Cold email / Community / Micro-influencer)별 2025년 기준 플레이북
- **마케팅 자동화 스택** (Beehiiv, Unbounce Smart Traffic, Leadpages AI Variant 등)
- **분석 통합 스택** (PostHog + Stripe Revenue Analytics 네이티브 연동, ChartMogul, Baremetrics)
- **Kill/Iterate 의사결정 프레임워크** (구체적 숫자 임계치 포함)
- **Decision Agent 자동화 아키텍처** (Stripe + PostHog → Keep/Kill/Pivot 추천)
- **Post-mortem / 재배분 / Pricing 실험** 워크플로우

를 포함한다.

---

## 1. 솔로 오퍼레이터 런칭 플레이북 (2025)

### 1.1 채널별 특성 매트릭스

| 채널 | 가성비 | 셋업 시간 | 지속성 | B2C/B2B | 반감기 | 2025 트렌드 |
|------|--------|----------|--------|---------|--------|------------|
| **Product Hunt** | 중 | 2-4주 준비 | 1-3일 스파이크 | B2C+PLG | 24h | AI 범람으로 차별화 어려움, Top 5 진입 경쟁 심화 |
| **Show HN (HN)** | 상 | 1일 | 6-48h 스파이크 | Dev/B2B | 12h | 2024년 대비 2.2배 증가 (~30→65+/주), 희석됨 |
| **Reddit** | 상 | 커뮤니티 체류 2-4주+ | 영구 (검색 유입) | Niche | 지속 | Gary Vee식 가치 우선, "I will not promote" 플레어 존중 |
| **X/Twitter BiP** | 상 (시간 투자↑) | 3-6개월 누적 | 영구 자산화 | Solo/PLG | 복리 | BiP 포화 → "진짜 숫자+후행" 이 신호 |
| **SEO/pSEO** | 최상 (장기) | 3-9개월 | 영구 복리 | 모두 | 12-24개월 | AI+programmatic 결합, Google AIO 이후 롱테일만 생존 |
| **Cold Outreach** | 중 | 1-2주 셋업 | 지속 가능 (메일 도메인 관리) | B2B only | 캠페인 단위 | Instantly/Smartlead 딜리버러빌리티 전쟁 |
| **Community-led** | 상 | 6-12개월 | 영구 | 모두 | 복리 | Discord/Slack 참여형 |
| **Micro-influencer** | 중 | 1-2주 협상 | 단발 | B2C | 1-4주 | 1k-50k 팔로워, $50-500 단가 |

### 1.2 Product Hunt 2025 플레이북

**목표 수치**: Top 5 (Product of the Day) = 약 500-1,500 upvotes
- Top 1: 대략 1,000+ upvotes (카테고리 따라 상이)
- 트래픽 기대치: 3,000-15,000 UV (D-day), launch 후 7일간 롱테일 2-3k
- 전환: 일반적으로 0.5-2% signup (AI/dev툴은 2-5%)

**체크리스트**:
1. **D-30 ~ D-14**: Hunter 선정(Jiaqi, Chris Messina 등 top hunter), Teaser 페이지 업로드
2. **D-14 ~ D-7**: BiP 팔로워·이메일 리스트·Discord에 "supporter seed" 요청 (실제 댓글 유도)
3. **D-day 00:01 PST**: 런칭. 첫 3시간 내 upvote 100+ 확보가 결정적
4. **D-day 동안**: 댓글 30분 내 답변, 설립자 스토리 영상 삽입, AMA 스타일
5. **D+1**: 결과와 상관없이 후기·학습 블로그 공개 → HN/Reddit/X로 순환 재활용

**2025 주의**: AI 런칭 범람으로 "AI를 강조하는 제품"은 불리. 구체적 use-case + 30초 데모 영상이 필수.

출처:
- https://www.linkedin.com/pulse/solo-ai-builders-playbook-debasish-bhattacharjee-w4hnc
- https://www.f22labs.com/blogs/how-to-launch-a-startup-alone-and-thrive-in-2025/

### 1.3 Show HN (Hacker News) 플레이북

**현황 (2025년 11월 기준)**:
- 주당 런칭 ~65개 (2024년 초 ~30개에서 2.2배 증가)
- YC 배치 + 인디 해커 물결이 주도
- 출처: https://www.reddit.com/r/SaaS/comments/1p72v5g/i_scraped_and_analyzed_1200_show_hn_launches_from/

**성공 공식**:
- 제목: `Show HN: <What it is> – <specific outcome/mechanism>` (예: "Show HN: Simple Stripe analytics dashboard – MRR, churn, LTV on one page" — https://news.ycombinator.com/item?id=47286883)
- 제출 시간: 화~목, PST 오전 6-9시
- 첫 1시간: 본인이 절대 upvote 요청 금지 (shadowban 위험), 대신 즉각적인 댓글 답변
- 데모 링크: 로그인 없이 즉시 사용 가능해야 함 (회원가입 페이지=사망)
- 후속: 2일 내 장문의 "lessons learned" 블로그 포스트

**트래픽 기대치**:
- Front page (Top 30): 20,000-80,000 UV / 24h
- 그 이하도 기술직군 타겟엔 가치 있음 (2,000-5,000 UV)

### 1.4 Reddit 전략

**주의사항**:
- 직접 홍보 금지 subreddit 다수, 계정 "age + karma" 확인 (보통 30일+, 100+ karma 필요)
- r/startups는 "I will not promote" 플레어 존중 필수

**Top Subreddits for B2B SaaS (2025)**:
- r/SaaS, r/indiehackers, r/startups, r/Entrepreneur
- r/microsaas, r/buildinpublic, r/sideproject
- 버티컬별: r/webdev, r/productivity, r/ecommerce, r/marketing 등

출처: https://dev.to/infrasity-learning/best-subreddits-to-join-for-b2b-saas-startups-in-2025-4pap

**콘텐츠 공식**:
- "Struggled with X, built Y, here's what I learned (no link unless asked)" — 본문에 링크 없이 프로필에 링크
- 실제 숫자 공유 → 신뢰, 댓글 폭발
- ultra-niche 콘텐츠가 2025년 최고 효과: "Not blog posts... [but] community engagement" — r/SaaS 인용

### 1.5 X/Twitter Build-in-Public

**Pieter Levels의 10년 공식** (600k followers):
- 월 매출 + Stripe 스크린샷 공개
- 40+ 제품 런칭, 각 런칭이 콘텐츠가 됨
- 투명성 = 마케팅 채널
- 출처: https://www.softwareseni.com/building-in-public-the-10-year-distribution-strategy-behind-solo-founder-revenue/

**2025년 현실 체크**:
- "BiP is dead" 논의 증가 (https://www.reddit.com/r/Entrepreneur/comments/1r5id5k/build_in_public_is_the_biggest_lie_indie_hackers/)
- 대부분의 BiP 포스트는 AI slop에 묻힘. **진짜 숫자 + 뼈아픈 실패담 + 기술 상세**만이 생존
- 성공 지표: 팔로워 1k → 10k → 30k가 MRR 변곡점과 상관관계 (Marc Lou 관찰)

**콘텐츠 프레임워크**:
- 월/주 단위 MRR 공개 + 스크린샷
- 코드·데모 스레드 (이미지 + 캡션)
- 실패 post-mortem (가장 공유 많이 됨)
- "상세 튜토리얼 → 자연스러운 제품 언급"

출처: https://inflowlabs.com/blog/how-to-use-buildinpublic-on-x/

### 1.6 Programmatic SEO + AI Content

**2025년 성공 케이스: ModelsLab → $1M ARR**
- 0 → 50,000+ 모델 페이지 (programmatic)
- 각 페이지 = 고유 메타데이터 + 라이브 API 예제 + docs
- 내부 링크로 권한 집중
- "search → try → pay" 루프
- 출처: https://www.indiehackers.com/post/how-seo-helped-to-scale-modelslab-to-1m-arr-fad83e7529

**Watching Agents 패턴**:
- "Every prediction topic = potential search query"
- AI agent가 각 주제당 페이지 생성 + 실제 예측 데이터 + 소스
- 핵심: "if your product already has the data, turning it into indexable pages is mostly an engineering problem, not a content problem"
- 출처: https://www.indiehackers.com/post/how-i-used-ai-agents-to-build-hundreds-of-seo-pages-and-why-it-actually-works-b07808b632

**pSEO 체크리스트 (2025 Google AIO 대응)**:
| 요소 | 기준 |
|------|------|
| 페이지 수 | 최소 200+, 이상적 5,000-50,000 |
| 각 페이지 고유성 | 유니크 데이터 블록 60%+ (템플릿 문자열 40% 이하) |
| 롱테일 키워드 CPC | 탐색용 $0.5-$5 범위 |
| 내부 링크 | 각 페이지당 5-15개 |
| Schema | FAQPage, Product, HowTo 적용 |
| E-E-A-T | 저자명 + 실제 사용 스크린샷 |
| AI Overview 대응 | 답이 명확한 질문 H2, 답 블록 40-60자 요약 |

**툴**:
- Whalesync (Airtable/Notion → Webflow/Next.js): https://www.whalesync.com/blog/programmatic-seo-the-ultimate-guide-in-2025
- PageForge, SEObot, Byword.ai (AI writing)
- Next.js ISR + Supabase/Postgres 데이터

### 1.7 Cold Outreach 자동화 (B2B 전용)

**2025 툴 선택 기준**:

| 도구 | 월 발송량 | 강점 | 약점 | 가격 (시작) |
|------|----------|------|------|------------|
| **Instantly** | <50k | 가장 쉬움, warmup 내장, UI 친화적 | 고급 자동화 제한 | $37/mo |
| **Smartlead** | 100k-500k+ | 무제한 inbox, API, 고급 자동화 | 학습 곡선, UI 구세대 | $39/mo |
| **Apollo** | 모든 규모 | 무료 리드 DB (275M+ contacts), all-in-one | warmup 약함 → Instantly 병행 필요 | Free + $49+ /mo |
| **Lemlist** | <100k | 비디오·이미지 퍼스널라이제이션 | 가격↑ | $69/mo |

**추천 스택 (1인 운영자)**:
- 리드: Apollo Free / Clay
- 발송 + warmup: Instantly (<50k/mo) 또는 Smartlead (100k+)
- 이메일: Google Workspace (Gmail) 여러 도메인 + SendGrid/Mailgun SMTP

출처:
- https://www.latestly.ai/p/apollo-vs-instantly-vs-smartlead-best-cold-email-tool-2025
- https://aiagenix.com/blog/blog-post-2-best-cold-email-software-2025.html

**딜리버러빌리티 체크리스트 (2025)**:
- SPF/DKIM/DMARC 설정 (DMARC p=none → quarantine 단계적 이동)
- 도메인당 일 40-50통 이하, 신규 도메인 4주 warmup
- 보조 도메인 (alt TLD) 사용, 메인 도메인 보호
- 답장률 8%+ = 양호, <2% = 메시지/타겟팅 재설계

### 1.8 Community-led & Micro-influencer

**Community-led (저비용, 복리)**:
- 자기 Discord/Slack 운영보다 **기존 커뮤니티 기여자 전략**이 빠름
- 무료 도구/가치 먼저 제공 → 문맥 내 제품 언급
- Marc Lou의 LogoFast 전략: "무료 로고 만드는 사람은 지금 창업 중 → ShipFast 타겟"
- 출처: https://blog.startupstash.com/the-marc-lou-playbook-15-ship-fast-truths-for-the-modern-solopreneur-075ed612a4d7

**Micro-influencer (1k-50k 팔로워)**:
- 단가: 포스트당 $50-500 (뉴스레터 스폰서 $100-1,500 / 1만 구독)
- 매크로 인플루언서 대비 engagement 3-7배 높음
- 플랫폼: PassionFroot, SparkLoop, Twitter 뉴스레터 허브
- 출처: https://www.insightiq.ai/blog/micro-influencer-marketing

**B2B/Indie 전용 뉴스레터 스폰서 ROI**:
- TLDR, Bytes, Indie Hackers Weekly 등 니치 뉴스레터 = $500-3,000/발송
- 전환율 0.3-1.5% (1만 명당 30-150 방문)
- CAC가 Google Ads보다 보통 30-50% 낮음

---

## 2. 마케팅 자동화 스택

### 2.1 Newsletter: Beehiiv vs Substack (2025)

| 항목 | Beehiiv | Substack |
|------|---------|----------|
| 수수료 구조 | 월정액 (~$0 무료 / $39 / $99) | 10% platform fee (paid subs) |
| 자동화 | 시퀀스, 세그먼트, API | 제한적 |
| 성장 도구 | 내장 Ad Network + Boosts (유료 추천) | Notes (소셜 발견) |
| SEO | 커스텀 도메인 + 완전 통제 | 서브도메인 기본 |
| Indie 추천 | **월 $1k+ 유료 구독 + 마케팅 중심** | **글쓰기 중심 + 커뮤니티** |

**계산 예시**: 월 paid MRR $2,500 → Substack은 연 $3,000 수수료, Beehiiv는 $468 (Scale $39/mo). MRR $500+이면 Beehiiv가 압도적으로 유리.

출처: https://www.blogbowl.io/blog/posts/beehiiv-vs-substack-which-newsletter-platform-wins-in-2025

### 2.2 자동 콘텐츠 생성 + 배포 스택

```
[아이디어 소스]
  ├─ Twitter API / 트렌드 검색
  ├─ Reddit 핫 토픽 (Reddit API)
  └─ Google Search Console 쿼리
        ↓
[n8n / Make.com 워크플로우]
        ↓
[Claude/GPT 초안] → [수동 30분 수정]
        ↓
[동시 배포]
  ├─ Beehiiv (뉴스레터)
  ├─ Blog (Next.js + Sanity)
  ├─ Twitter (Typefully/Hypefury 스레드)
  ├─ LinkedIn (Buffer)
  └─ Reddit (수동, 컨텍스트 맞춤)
```

**스택 권장**:
- 파이프라인: n8n (self-host) 또는 Make.com
- 작성: Claude Sonnet / Opus (팩트 체크용 Claude) + ChatGPT (초안)
- CMS: Sanity / Supabase / Contentful
- 배포: Typefully (Twitter), Buffer, Beehiiv API

### 2.3 AI 생성 Landing Page + A/B 테스트

**Unbounce Smart Traffic**:
- 여러 variant 만들면 AI가 방문자별로 라우팅 (A/B 아닌 multi-armed bandit)
- 출처: https://unbounce.com/landing-pages/optimize-with-smart-traffic-landing-page-variants/

**Leadpages Full Optimization ($399/mo, Scale tier)**:
- AI가 페이지 분석 → variant 후보 자동 생성
- 자동 테스트 → 승자 선언 → 다음 variant 생성 (연속 루프)
- 출처: https://www.leadpages.com/features/ab-testing

**저비용 DIY 스택 (추천)**:
- Next.js + Vercel Edge Middleware (50/50 쿠키 기반 split)
- PostHog Experiments (무료 tier, feature flag + 통계 검정 내장)
- Claude API로 variant copy 생성 → Vercel KV 저장
- 최소 샘플 크기 계산: 베이스라인 3% 전환 → 20% 개선 탐지 = variant당 ~1,500 방문자

**A/B 테스트 규칙**:
- 최소 95% confidence, 최소 1주 (주별 트래픽 패턴)
- 동시 실행 1개씩 (cross-contamination 방지)
- 프로모션 기간 동안 동결 (출처: https://verycreatives.com/blog/saas-pricing-experiment-playbook)

---

## 3. Analytics & Attribution

### 3.1 통합 스택 (1인 포트폴리오 최적)

**권장 스택 (SaaSHero "Revenue-First Stack")**:
- **PostHog**: 행동 분석 + Feature flag + Session replay + Experiments (자체 호스팅 or cloud 무료 1M events/mo)
- **Stripe** (raw data)
- **ChartMogul**: 구독 메트릭 (MRR, churn, LTV, cohort) — MRR 기반 플랜
- **GA4**: 트래픽 귀속 (UTM, organic) 전용

출처: https://www.saashero.net/customer-retention/best-saas-analytics-tools-2026/

**대안 1 (최저 비용)**:
- PostHog (cloud, free tier) + **네이티브 Stripe 커넥터** — Revenue Analytics 대시보드
  - MRR/ARR, subscription/customer 뷰, 목표선까지 대시보드 내 자동
  - 출처: https://posthog.com/docs/revenue-analytics/dashboard / https://posthog.com/docs/revenue-analytics/payment-platforms/stripe
- → **단일 대시보드에서 행동 + 수익 통합**, 다른 툴 불필요

**대안 2 (프리미엄 편의)**:
- Baremetrics: 본전 단일 제품부터 OK, $50-129/mo에 MRR/ARR/LTV/churn 자동
- ChartMogul: 포트폴리오(여러 Stripe 계정) 통합 강점
- 출처: https://www.quantledger.app/blog/baremetrics-vs-chartmogul

### 3.2 핵심 메트릭 정의 + 벤치마크 (2025)

| 메트릭 | 계산식 | Indie SaaS 벤치마크 | 판단 기준 |
|--------|--------|-------------------|----------|
| **MRR** | Σ(active subs × normalized monthly price) | - | 성장률 월 15%+ = 건강 |
| **Gross Churn (monthly)** | 취소 고객 / 전월 고객 | 5-7% OK, <3% 우수 | >10% 2개월 연속 = 경보 |
| **Net Revenue Retention** | (시작 MRR + 확장 - 축소 - 이탈) / 시작 | >100% = healthy, >110% 우수 | <90% = kill 신호 |
| **Activation Rate** | 활성화 이벤트 도달 / 신규 가입 (7일) | 25-30% 일반, 40%+ 우수 | <15% = onboarding 문제 |
| **CAC** | 마케팅+영업 비용 / 신규 유료 고객 | 제품별 상이 | LTV/CAC ≥ 3:1 필요 |
| **LTV** | ARPU / churn (approx) | - | ARPU $30, churn 5% → LTV $600 |
| **LTV/CAC** | LTV / CAC | ≥ 3:1 | < 1:1 = 수익성 kill |
| **Payback Period** | CAC / (ARPU × margin) | < 12개월 | > 18개월 = 위험 |
| **TTMO** (Time to Meaningful Outcome) | 가입→첫 가치 실현까지 시간 | < 1일 우수 | > 7일 = 문제 |

출처:
- https://jimo.ai/glossary/activation-rate
- https://payproglobal.com/answers/what-is-saas-activation-rate/
- https://stripe.com/resources/more/cac-in-saas
- https://medium.com/@2nick2patel2/the-indie-saas-kpi-youre-not-tracking-6430d5d0fb2b

### 3.3 포트폴리오 통합 대시보드 패턴

```
+---------------------------------------------------+
|   INDIE LAB — PORTFOLIO DASHBOARD (일간 갱신)       |
+---------------------------------------------------+
| Product  | MRR   | Δ30d  | Churn | Act%  | Status |
|----------|-------|-------|-------|-------|--------|
| App A    | $3.2k | +18%  | 4.1%  | 42%   | GROW   |
| App B    | $480  | +3%   | 9.2%  | 22%   | WATCH  |
| App C    | $120  | -12%  | 14%   | 18%   | KILL?  |
| App D    | $0    | -     | -     | -     | MVP    |
+---------------------------------------------------+
| Aggregate MRR: $3.8k | Runway: 24 mo | Alive: ✓   |
+---------------------------------------------------+
```

**구현**:
- PostHog Dashboards (각 제품 = project, portfolio dashboard = SQL-backed)
- 또는 Metabase (self-host) + Postgres (Stripe webhooks 누적)
- 혹은 단순: Airtable/Notion DB + Zapier로 주간 자동 업데이트

---

## 4. Kill/Iterate Decision Framework

### 4.1 Paul Graham: Default Alive / Default Dead

**정의** (PG 2015 essay):
> "Assuming their expenses remain constant and their revenue growth is what it has been over the last several months, do they make it to profitability on the money they have left?"

**필요 4개 지표**: (1) 현금 잔고, (2) 월 burn rate, (3) 월 매출, (4) 월 성장률

**Indie 1인 적용**:
- Expense = 생활비 + 인프라 비용 (서버, API, 구독)
- Burn = (생활비 - 외부 수입) + 인프라
- Runway 계산: 포트폴리오 총 MRR growth가 burn을 언제 cross하는가?
- **기준**: 현재 지출·성장률로 12개월 내 profitability 도달 못하면 "default dead"

출처:
- https://kruzeconsulting.com/blog/default-alive-or-default-dead/
- https://medium.com/swlh/are-you-default-alive-or-default-dead-151118025a13
- https://www.opencoreventures.com/blog/founder-compensated-startups-are-default-dead (2025-10-13, 창업자 급여를 포함하면 거의 모든 스타트업이 default dead임을 지적)

### 4.2 Marc Lou의 속도 법칙 & 2주 원칙

핵심 원칙 (https://blog.startupstash.com/the-marc-lou-playbook-15-ship-fast-truths-for-the-modern-solopreneur-075ed612a4d7):
- "If you're not embarrassed by the first version, you've launched too late"
- MVP: 2주 이내 런칭. 2주 후에도 관심 0이면 다음 아이디어
- **Free plan 제거**: Marc은 free → 일회성 지불 전환 후 한 달에 $40k (subscription fatigue 대응)
  - 출처: https://newsletter.marclou.com/p/ditch-your-free-plan
- Portfolio 네트워크 효과: 무료 툴 (LogoFast) → 유료 제품 (ShipFast)

**2주 Kill 규칙 (실무용)**:
```
D0    — 런칭 (PH + HN + Twitter)
D3    — 첫 유저 대화 5건 확보
D7    — 가입 50+ OR 피드백 요청 10+
D14   — 유료 전환 1건 이상 OR WTP 시그널(waitlist $1+)
안되면 → 아카이브
```

### 4.3 Pieter Levels: 12x12 & Keep/Kill

- 연간 12 제품 × 12개월 (12startups)
- 70개+ 런칭 중 **대부분 실패** (indiehackers.com 인용: "Of 70+ products Pieter launched, most failed. The math is simple: if you can build one product that generates $10k/month, you can probably build another.")
- 유지: **Nomad List (~$30k/mo), RemoteOK (~$20k/mo), Photo AI ($132k MRR within 18 months)**
- Kill 기준 (암묵적): 런칭 후 3-6개월 내 트랙션 없으면 유지보수 모드로 전환, 실제 끄지 않고 domain/code 보존
- 출처:
  - https://www.indiehackers.com/post/from-google-sheets-to-3-6m-as-a-solo-founder-de782f722a
  - https://www.indiehackers.com/post/are-you-doing-a-12x12-challenge-you-might-be-doing-it-wrong-17bf4f998b
  - https://jakobgreenfeld.com/make-levels

### 4.4 구체적 숫자 임계치 (통합 Decision Tree)

**결정 트리 (Day N 기준)**:

```
                        ┌─ D14: 유료 1건+ or waitlist deposit 10+ ?
          Launch ─────► │    YES → 계속 반복 iterate
                        └─ NO  → 2주 더 테스트 1 cycle (총 D28)

D30 check:
  ├─ MRR ≥ $100 AND activation ≥ 25%  → ITERATE (더블다운)
  ├─ MRR < $100 BUT signups ≥ 30/wk   → PIVOT (가격/포지셔닝)
  └─ MRR < $100 AND signups < 10/wk   → SUNSET (인프라 정지, 도메인 유지)

D60 check:
  ├─ MRR ≥ $500                       → SCALE (마케팅 투자)
  ├─ $100 ≤ MRR < $500                → ITERATE (retention 집중)
  └─ MRR < $500                       → KILL 권장 (sunset + postmortem)

D90 check:
  ├─ MRR ≥ $2k AND NRR ≥ 100%         → PORTFOLIO KEEPER
  ├─ MRR ≥ $500 AND growth ≥ 10%/mo   → 계속
  └─ 그 외                             → KILL

D180 check (default alive test):
  ├─ current_growth × runway ≥ profitability  → ALIVE
  └─ else                                      → KILL or 유지보수 모드
```

**권장 기본값 (조정 가능)**:
- Sunset 기준 예시 1: "MRR < $500 by Day 60" → 대부분의 조기 kill 신호
- Sunset 기준 예시 2: "MRR < $1,000 by Day 90 + 월 성장 <10%"
- Keeper 기준: "MRR ≥ $2k + NRR ≥ 100% + churn < 7%"

### 4.5 Leading Indicators (선행 지표, 후행 MRR보다 중요)

| 선행 지표 | 의미 | 1주차 관찰 기준 |
|----------|------|----------------|
| **Signups/day** | 마케팅 채널 작동 여부 | ≥ 5/day 유지 가능? |
| **Activation %** | 제품 가치 전달 | ≥ 25% 7일 내 |
| **Week-2 retention** | PMF 시그널 | ≥ 20% (B2C), ≥ 40% (B2B) |
| **Organic vs paid ratio** | 입소문 존재 여부 | organic ≥ 30% = 양호 |
| **Reply rate (콜드 메일)** | ICP 맞음 여부 | ≥ 8% |
| **NPS / PMF survey** | "매우 실망" ≥ 40% (Sean Ellis test) | PMF 최소선 |
| **Feature request 집중도** | 니즈 명확성 | 상위 3개가 50%+ 집중 |

### 4.6 Keep/Kill/Pivot 의사결정 매트릭스

| | Low Effort to Fix | High Effort to Fix |
|-|-------------------|-------------------|
| **High Value/Signal** | ITERATE (빠른 수정) | PIVOT (방향 전환) |
| **Low Value/Signal** | 유지보수 모드 | **KILL** |

출처: https://www.coinjarinsights.com/post/keep-kill-or-pivot-a-strategic-guide-to-critical-product-decisions

---

## 5. 의사결정 자동화 (Decision Agent)

### 5.1 아키텍처

```
                ┌────────────────────┐
                │  Stripe (webhooks) │
                └────────┬───────────┘
                         │
┌─────────────┐          ▼            ┌──────────────┐
│  PostHog    │────► [Postgres DW] ◄──│  GA4 Export  │
│  (events)   │          │            │  (BigQuery)  │
└─────────────┘          │            └──────────────┘
                         ▼
                ┌────────────────────┐
                │  Metric Aggregator │
                │  (daily cron)      │
                └────────┬───────────┘
                         ▼
                ┌────────────────────┐
                │ Decision Agent     │
                │ (Claude/GPT + 룰)   │
                └────────┬───────────┘
                         ▼
                ┌────────────────────┐
                │  알림 + 대시보드     │
                │  Slack/Email/Notion│
                └────────────────────┘
```

### 5.2 Decision Agent 프롬프트 템플릿

```python
# pseudo-code
metrics = {
  "product": "App C",
  "day_since_launch": 72,
  "mrr": 280,
  "mrr_delta_30d": -0.08,
  "signups_7d": 12,
  "activation_rate": 0.19,
  "w2_retention": 0.14,
  "churn_monthly": 0.11,
  "ltv_cac_ratio": 1.3,
  "organic_ratio": 0.22,
}

prompt = f"""
You are a portfolio decision agent for a solo indie SaaS operator.
Apply this framework:

1. Paul Graham default alive/dead test
2. Marc Lou 2-week/30/60/90 day thresholds
3. Pieter Levels keep-if-revenue rule

Given metrics: {metrics}

Rule checks:
- D60 kill trigger if MRR < $500 AND growth < 10%/mo
- D90 kill trigger if MRR < $1000 OR churn > 10%
- Activation < 25% = onboarding issue (pivot signal)
- LTV/CAC < 2 = unit economics issue (pricing pivot)
- W2 retention < 20% = no PMF (kill unless cheap iterate)

Output JSON:
{{
  "recommendation": "KEEP" | "ITERATE" | "PIVOT" | "KILL",
  "confidence": 0.0-1.0,
  "primary_reason": "...",
  "actions": ["...", "..."],
  "kill_date_if_no_improvement": "YYYY-MM-DD"
}}
"""
```

**실제 구현 옵션**:
1. **Claude Code + MCP Stripe/PostHog**: 1인 operator가 `/review-portfolio` 스킬로 주 1회 실행
2. **Cron + Python**: `stripe-python` + `posthog-python` → 메트릭 수집 → Claude API 호출 → Notion 페이지 업데이트
3. **n8n 워크플로우**: Stripe node + PostHog HTTP node + OpenAI/Anthropic node → Slack 알림

### 5.3 대시보드 패턴

**1페이지 KPI 대시보드 (Notion or Metabase)**:
- 상단: 포트폴리오 총 MRR + 30d 성장 + runway
- 중단: 각 제품별 row (MRR / Δ / churn / activation / retention D30 / status badge)
- 하단: 금주 의사결정 알림 ("App C: kill 추천 (D72, MRR $280, -8%)")
- 주간 post-mortem 자동 링크

---

## 6. Post-mortem / 학습 포착 워크플로우

### 6.1 Kill 결정 후 72시간 내 실행

**Kill checklist**:
1. 고객 공지 (기존 유료 고객 30-60일 전 예고 + refund 옵션)
2. 데이터 export + 보관 (고객 데이터 + 코드 + 도메인)
3. Stripe 구독 중지 (신규만 차단, 기존 환불)
4. 인프라 축소 (DB snapshot → cheap tier, 도메인 유지비만)
5. 랜딩 페이지 → "Sunset + lessons learned" 포스트로 리디렉션

### 6.2 Post-mortem 템플릿

```markdown
# [Product Name] Post-mortem
- **Dates**: Launch YYYY-MM-DD → Sunset YYYY-MM-DD
- **Peak MRR / Users**: $X / N
- **Total revenue**: $Y
- **Time invested**: H hours
- **$/hour**: $Y/H

## What I expected
(가설 / 예상 TAM / 예상 CAC·LTV)

## What actually happened
(실제 signups, activation, retention, channel breakdown)

## Top 3 mistakes
1. ...
2. ...
3. ...

## Top 3 learnings (transferable)
1. ...
2. ...
3. ...

## Assets to reuse
- Code modules: [list]
- Content/SEO pages: [list]
- Audience: [email list export, X followers]
- Lessons: → apply to [next product]
```

출처 참고: https://www.indiehackers.com/post/most-startup-post-mortems-are-written-too-late-here-is-how-to-spot-the-fire-early-f7a57f29fb

### 6.3 Continuous Learning System (이 프로젝트 context)

- `.learnings/` 디렉토리에 기록 (ERRORS/LEARNINGS/FEATURE_REQUESTS)
- 3회 반복 → `.claude/rules/`로 승격
- Post-mortem마다 자산 목록을 `portfolio/assets.md`에 추가 → 다음 제품에 재활용

---

## 7. Reallocation Strategy (Kill 후 주의 재배분)

### 7.1 37개 제품의 저자가 얻은 교훈

출처: https://www.indiehackers.com/post/ive-launched-37-products-in-5-years-and-not-doing-that-again-0b66e6e8b3

- 37개 런칭 후 결론: "집중하지 않으면 어떤 것도 크지 않는다"
- Build-Fast-Fail-Forever trap: "indie hackers love building, but hate selling" (https://echopointglobal.com/the-indie-hacker-cycle-that-leads-to-nowhere-build-fast-fail-forever/)

### 7.2 재배분 공식

Kill 발생 시 해방된 시간/주의:
```
Freed time T (주당 시간, 예: 15h)

분배:
  50% (7.5h) → Top performer의 retention/expansion (확실한 MRR 증가)
  30% (4.5h) → #2 제품의 activation 개선
  20% (3h)   → 다음 아이디어 검증 (interview 5건, NO 코딩)
```

**규칙**: Kill 직후 2주 내에는 **새 빌드 금지**. 반드시 기존 자산 (audience, SEO, 코드) 분석 후 다음 베팅.

### 7.3 Kill-Build 비율

- 일반적 실패 확률: "1 in 35 ~ 1 in 100" (Pieter Levels 1/35 관찰)
- 권장: 3 kills당 1 builds (성급한 반복 방지)
- 대안: "Expand existing winner" vs "새 제품" 비교 시, winner의 CAC < 새 제품 CAC/2 이면 expand 선택

---

## 8. Pricing Experimentation for MVPs

### 8.1 Van Westendorp Price Sensitivity Meter

4개 질문으로 최적 가격대 발견:
1. 너무 비싸서 사지 않을 가격?
2. 비싸지만 고려할 가격?
3. 싸게 느껴지는 가격 (bargain)?
4. 너무 싸서 품질이 의심되는 가격?

→ 누적 응답 곡선 교차점 = 최적 가격대(OPP), 가격 탄력 범위

출처:
- https://getlago.com/blog/van-westendorp-pricing-model
- https://www.surveyking.com/help/van-westendorp-analysis
- https://www.forbes.com/sites/rebeccasadwick/2020/06/22/how-to-price-products/

**1인 Indie 적용**:
- SurveyKing / Typeform 무료 tier
- 30-50 응답으로도 방향 잡기 가능 (통계적 유의미는 약하지만 MVP 단계엔 충분)
- 경쟁이 많으면 Van Westendorp보다 **경쟁 앵커링 + 반응 테스트**가 실용적

### 8.2 MVP Pricing 실험 플레이북

출처: https://verycreatives.com/blog/saas-pricing-experiment-playbook

**원칙**:
1. 제한된 데이터로는 **가격 숫자보다 value metric (단위)** 변경이 더 중요
   - "seat당 $X" → "project당 $X" 변경이 ARPA 15%+ 상승
2. 프로모션 기간 동안 가격 테스트 금지 (2주 동결)
3. 패키징 혼란 (checkout drop-off 높음)이면 가격 이전에 패키징 수정

### 8.3 Indie 실험 시퀀스

```
Week 1-2: 유료 플랜 하나만 (고정 가격, 예 $29/mo)
          → baseline conversion 측정

Week 3-4: 가격 A/B ($19 vs $49)
          → 가격 탄력성 발견
          → signup→paid 전환률 & ARPA 비교

Month 2:  티어 3개 테스트 (Bronze/Silver/Gold or Starter/Pro/Business)
          → anchoring 효과, expansion revenue

Month 3:  One-time 가격 vs 구독 테스트 (Marc Lou 스타일)
          → 해당 세그먼트 WTP 유형 확인
          → 참조: Marc은 $10/mo 판매 난이도가 $100 one-time과 유사
                 하지만 후자가 cash 즉시 + 해지 없음 → $40k/월 달성
```

### 8.4 Free plan 결정 매트릭스

| 상황 | 추천 |
|------|------|
| Viral 제품, 네트워크 효과 | Free tier 유지 (Nomad List 케이스) |
| B2B 고관여, 파워유저 | Free trial 7-14일 (free tier 제거) |
| 낮은 WTP + 긴 세일즈 사이클 | **Free 제거** (Marc Lou 방식) |
| 개발자 툴 | Free tier + API rate limit |

---

## 9. 통합 운영 체크리스트 (주간/월간 루틴)

### 9.1 Weekly (매주 월요일 30분)

- [ ] 포트폴리오 대시보드 확인 (MRR / Δ / churn / activation / signups/day)
- [ ] Decision Agent 자동 리포트 읽기 (Slack/Notion)
- [ ] Kill 트리거 발동한 제품 있나? → D60/D90 체크리스트
- [ ] Top performer 1개에 50% 시간 투입 확정
- [ ] BiP 포스트 1개 (숫자 공개)

### 9.2 Monthly (월 1회 2-3시간)

- [ ] Default alive/dead 계산 (포트폴리오 합산 runway)
- [ ] 각 제품 NRR, LTV, CAC 갱신
- [ ] Kill/Pivot 결정 (의사결정 매트릭스 적용)
- [ ] Post-mortem (kill 있으면) + `.learnings/` 기록
- [ ] Pricing 실험 결과 확정 → 다음 실험 설계
- [ ] 재배분 계획 (freed time 분배)

### 9.3 Quarterly (분기 1회 반나절)

- [ ] Portfolio rebalance: KEEP / EXPAND / MAINTENANCE / KILL 전제품 재분류
- [ ] Channel ROI 재평가: SEO, outbound, paid, community
- [ ] 차기 분기 "1 big bet" 선정 (3-kill당 1-build 원칙)
- [ ] 기술 부채 정리 (공용 컴포넌트 추출, 새 제품 부트스트랩)

---

## 10. 핵심 References (URL 목록)

### 의사결정 프레임워크
1. Paul Graham default alive/dead — https://kruzeconsulting.com/blog/default-alive-or-default-dead/
2. Default alive 계산 예제 — https://medium.com/swlh/are-you-default-alive-or-default-dead-151118025a13
3. Founder-compensated → default dead (2025-10) — https://www.opencoreventures.com/blog/founder-compensated-startups-are-default-dead
4. Keep/Kill/Pivot 전략 가이드 — https://www.coinjarinsights.com/post/keep-kill-or-pivot-a-strategic-guide-to-critical-product-decisions
5. Marc Lou playbook 15 truths — https://blog.startupstash.com/the-marc-lou-playbook-15-ship-fast-truths-for-the-modern-solopreneur-075ed612a4d7
6. Marc Lou "Ditch your free plan" — https://newsletter.marclou.com/p/ditch-your-free-plan
7. Marc Lou 2 week challenge (reddit) — https://www.reddit.com/r/microsaas/comments/1hsheoj/i_challenge_you_to_ship_something_in_2_weeks/
8. Pieter Levels $3.6M solo — https://www.indiehackers.com/post/from-google-sheets-to-3-6m-as-a-solo-founder-de782f722a
9. Pieter Levels solopreneur's path — https://entrepreneurbrief.substack.com/p/the-solopreneurs-path-pieter-levels
10. Pieter Levels 12x12 분석 — https://www.indiehackers.com/post/are-you-doing-a-12x12-challenge-you-might-be-doing-it-wrong-17bf4f998b
11. 37 products in 5 years (안 그럴 거다) — https://www.indiehackers.com/post/ive-launched-37-products-in-5-years-and-not-doing-that-again-0b66e6e8b3
12. Indie hacker failure cycle — https://echopointglobal.com/the-indie-hacker-cycle-that-leads-to-nowhere-build-fast-fail-forever/

### 런칭 & 성장
13. Show HN 1200개 분석 (2025) — https://www.reddit.com/r/SaaS/comments/1p72v5g/i_scraped_and_analyzed_1200_show_hn_launches_from/
14. Solo AI Builder Playbook — https://www.linkedin.com/pulse/solo-ai-builders-playbook-debasish-bhattacharjee-w4hnc
15. 2025 solo SaaS stack $10k/mo — https://medium.com/@dev_tips/the-solo-dev-saas-stack-powering-10k-month-micro-saas-tools-in-2025-da79bffbad34
16. Starting SaaS in 2025 playbook — https://www.indiehackers.com/post/if-i-had-to-start-a-saas-from-scratch-in-2025-i-d-do-this-1b828afc53
17. Build in Public on X 가이드 — https://www.wisp.blog/blog/how-to-get-started-with-build-in-public-on-x-a-complete-guide
18. BiP 비판 (2025) — https://www.reddit.com/r/Entrepreneur/comments/1r5id5k/build_in_public_is_the_biggest_lie_indie_hackers/
19. #BuildInPublic on X — https://inflowlabs.com/blog/how-to-use-buildinpublic-on-x/
20. 10-year distribution strategy (Levels) — https://www.softwareseni.com/building-in-public-the-10-year-distribution-strategy-behind-solo-founder-revenue/

### SEO / pSEO
21. pSEO ultimate guide 2025 — https://www.whalesync.com/blog/programmatic-seo-the-ultimate-guide-in-2025
22. ModelsLab $1M ARR via SEO — https://www.indiehackers.com/post/how-seo-helped-to-scale-modelslab-to-1m-arr-fad83e7529
23. AI agents for SEO pages — https://www.indiehackers.com/post/how-i-used-ai-agents-to-build-hundreds-of-seo-pages-and-why-it-actually-works-b07808b632
24. AI SEO tools 2025 — https://www.indiehackers.com/post/the-ultimate-guide-to-seo-the-rise-of-ai-seo-tools-best-practices-for-2025-rGJfktcIvK3qDHIvYhrH

### Cold Outreach
25. Apollo vs Instantly vs Smartlead — https://www.latestly.ai/p/apollo-vs-instantly-vs-smartlead-best-cold-email-tool-2025
26. Best Cold Email Software 2025 — https://aiagenix.com/blog/blog-post-2-best-cold-email-software-2025.html
27. Smartlead vs Instantly — https://www.saleshandy.com/blog/smartlead-vs-instantly/

### Reddit / Community
28. B2B SaaS subreddits 2025 — https://dev.to/infrasity-learning/best-subreddits-to-join-for-b2b-saas-startups-in-2025-4pap

### Newsletter
29. Beehiiv vs Substack 2025 — https://www.blogbowl.io/blog/posts/beehiiv-vs-substack-which-newsletter-platform-wins-in-2025
30. Substack vs Beehiiv for paid — https://www.blogbowl.io/blog/posts/substack-vs-beehiiv-which-platform-is-best-for-paid-newsletters

### Landing Page A/B
31. Unbounce Smart Traffic — https://unbounce.com/landing-pages/optimize-with-smart-traffic-landing-page-variants/
32. Unbounce A/B testing guide 2025 — https://unbounce.com/landing-page-articles/what-is-ab-testing/
33. Leadpages AI variants — https://www.leadpages.com/features/ab-testing

### Analytics
34. PostHog Revenue Analytics — https://posthog.com/docs/revenue-analytics/dashboard
35. PostHog + Stripe connector — https://posthog.com/docs/revenue-analytics/payment-platforms/stripe
36. PostHog + Stripe reports tutorial — https://posthog.com/tutorials/stripe-reports
37. Baremetrics vs ChartMogul vs Stripe — https://baremetrics.com/blog/baremetrics-vs-chartmogul-vs-stripe-analytics
38. Baremetrics vs ChartMogul 2026 — https://www.quantledger.app/blog/baremetrics-vs-chartmogul
39. Stripe CAC 가이드 — https://stripe.com/resources/more/cac-in-saas
40. Best SaaS analytics tools 2026 — https://www.saashero.net/customer-retention/best-saas-analytics-tools-2026/
41. Activation rate definition — https://jimo.ai/glossary/activation-rate
42. Activation benchmarks — https://payproglobal.com/answers/what-is-saas-activation-rate/
43. PLG metrics benchmarks — https://troylendman.com/product-led-growth-metrics-essential-benchmarks-for-saas-success/
44. SaaS growth metrics retention — https://contentsquare.com/guides/customer-retention/saas-growth-metrics/
45. Indie SaaS KPI TTMO — https://medium.com/@2nick2patel2/the-indie-saas-kpi-youre-not-tracking-6430d5d0fb2b

### Pricing
46. Van Westendorp pricing model — https://getlago.com/blog/van-westendorp-pricing-model
47. Van Westendorp method guide — https://www.intotheminds.com/blog/en/van-westendorp-pricing-study/
48. Forbes Van Westendorp — https://www.forbes.com/sites/rebeccasadwick/2020/06/22/how-to-price-products/
49. SurveyKing Van Westendorp — https://www.surveyking.com/help/van-westendorp-analysis
50. SaaS pricing experiment playbook — https://verycreatives.com/blog/saas-pricing-experiment-playbook

### Post-mortem / 운영
51. 38 years of post-mortems — https://www.indiehackers.com/post/38-years-of-startup-post-mortems-taught-me-one-thing-you-re-probably-in-the-wrong-circle-7cc996f21b
52. Post-mortem 시기 — https://www.indiehackers.com/post/most-startup-post-mortems-are-written-too-late-here-is-how-to-spot-the-fire-early-f7a57f29fb
53. HN front page post-mortem — https://www.indiehackers.com/post/front-page-of-hn-the-full-postmortem-traffic-lessons-surprises-cbe9e0a7f6
54. Solo founder $0→$10k MRR — https://www.softwareseni.com/solo-founder-saas-metrics-from-0-to-10k-mrr-in-6-months-with-realistic-timelines/
55. $15k MRR 전환 후 배움 — https://www.indiehackers.com/post/ditching-saas-how-i-went-from-zero-to-15k-mrr-1f9aaed5ef
56. Zero to $45k MRR (Upvoty) — https://www.indiehustle.co/p/from-zero-to-45k-mrr-the-feedback

---

## 부록 A. 1인 Indie Lab "Minimum Viable Decision Stack"

최저 비용 통합 스택 (월 $100 미만):

| 용도 | 툴 | 비용/월 |
|------|-----|--------|
| 행동 분석 + 실험 | PostHog (cloud free tier 1M events) | $0 |
| 수익 분석 | PostHog Revenue Analytics (Stripe 네이티브 커넥터) | $0 |
| 뉴스레터 | Beehiiv Free (2,500 subs) | $0 |
| 랜딩 A/B | Next.js + PostHog Experiments | $0 |
| Cold email | Instantly Growth | $37 |
| 자동화 | n8n self-host (Hetzner $5) | $5 |
| CMS + blog | Next.js + Sanity free | $0 |
| 포트폴리오 대시보드 | Notion + Zapier free | $0 |
| LLM (Decision Agent) | Anthropic API (Sonnet, low usage) | ~$10-30 |

**합계: $50-80/mo**, 필요 시 Baremetrics ($129) 추가.

---

끝.
