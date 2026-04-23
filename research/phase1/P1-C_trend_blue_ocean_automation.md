# P1-C. IT 트렌드 탐지 및 블루오션 기회 분석 자동화 방법론 (2025+)

> **대상**: 1인 Micro SaaS 창업자를 위한 리서치 랩 구축
> **목적**: AI 에이전트를 활용해 "무엇을 만들 것인가"를 주관이 아닌 **데이터 시그널**에서 찾아내는 파이프라인 설계
> **작성일**: 2026-04-24

---

## 0. Executive Summary

1인 창업자의 가장 큰 위험은 "틀린 것을 만드는 것"이다(Greg Isenberg, Ideabrowser). 본 문서는 다음 4단계 리서치 랩을 구축하는 방법을 제시한다.

```
[1] Signal Collection    →  [2] Clustering & Dedup  →  [3] Blue Ocean Scoring  →  [4] Opportunity Pipeline
   (일일 수집·적재)          (임베딩·주제 군집화)         (JTBD·Pain·ICE/RICE)         (누적 KB·주간 리포트)
```

핵심 원칙:
- **"Insight is leverage"** — 단일 시그널은 노이즈, 반복되는 시그널이 신호 (Ideabrowser 철학)
- **Boring SaaS 재부상** — 2026년은 AI 래퍼 포화, 좁은 ICP·명확한 통증 해결 우위 (r/SaaS 2025-2026 담론)
- **솔로프리너 스택 $3K–$12K/년** — 운영비 95–98% 감소, 6–7자리 매출 가능 (Entrepreneur Loop, 2026)

---

## 1. 트렌드 탐지 소스 및 시그널 맵

### 1.1 시그널 소스 분류

| 계층 | 목적 | 주요 소스 | 시그널 성격 | 수집 빈도 |
|-----|------|---------|------------|---------|
| **개발자 얼리 시그널** | 기술 대두 | GitHub Trending, HackerNews (Show/Ask HN), Product Hunt | 6–12개월 선행 | 매일 |
| **창업자 담론** | 아이디어/검증 | IndieHackers, r/SaaS, r/Entrepreneur, r/microsaas, r/startups | 실전 피드백·MRR 공유 | 매일 |
| **소비자 담론** | 불만·JTBD | Reddit(주제별 sub), X/Twitter, TikTok, Threads | 감정·통증 원문 | 매일 |
| **검증된 구매자** | B2B 지불의사 | G2, Capterra, TrustRadius, Gartner Peer Insights | 1–2star 리뷰=예산 공백 | 주 1회 |
| **검색 수요** | 지속성 | Google Trends, Exploding Topics, Glimpse, Answer Socrates, AlsoAsked | 수요 곡선·계절성 | 주 1회 |
| **앱 리뷰** | 기능 공백 | Google Play/App Store 리뷰, Apptopia | 저평점 + 장문=기회 | 주 1회 |
| **유료 용역 수요** | 즉시 상용화 가능성 | Upwork, Fiverr, Toptal, Contra, YC work-at-startup | "사람이 돈 주고 시키는 일"→SaaS化 | 주 1회 |
| **VC/M&A** | 자본 동향 | Crunchbase, PitchBook, Product Hunt Upcoming | 후행 지표(검증용) | 월 1회 |

> **법칙**: `remove.bg`는 "포토샵으로 배경 빼주세요" Fiverr 긱을 SaaS화한 것. Upwork/Fiverr는 **이미 돈이 오가는 미세 JTBD 카탈로그**다.

### 1.2 시그널 품질 가중치 (제안)

```
Weight = log(반복_횟수) × 플랫폼_신뢰도 × 지불_의사_증거
```

| 플랫폼 | 신뢰도 | 지불의사 |
|--------|-------|---------|
| G2 1-star (유료고객) | 1.0 | 1.0 |
| Upwork 활성 공고 | 0.9 | 1.0 |
| Reddit 창업 sub | 0.7 | 0.5 |
| X/Twitter 랜트 | 0.5 | 0.3 |
| HackerNews | 0.8 | 0.4 |

---

## 2. 연구 에이전트용 Search/Crawl API (2025-2026 벤치마크)

[Firecrawl Blog 2026](https://www.firecrawl.dev/blog/best-ai-search-engines-agents), [AIMultiple 2026 Benchmark](https://aimultiple.com/agentic-search), [Alphacorp 2025](https://alphacorp.ai/blog/perplexity-search-api-vs-tavily-the-better-choice-for-rag-and-agents-in-2025)

| API | 강점 | 약점 | 가격 (2026) | Agent Score |
|-----|-----|-----|------|------|
| **Brave Search** | 최고 Agent Score, 669ms 초저지연, 독립 인덱스 | 컨텐츠 스크랩 별도 | 쿼리당 저가 | **14.89** |
| **Firecrawl** | Search+Scrape 1콜, RAG 최적 | 크레딧 가중치↑ | 500 free credits | 14.58 |
| **Exa** | 시맨틱 임베딩, Find Similar | API 전용, UI 부실 | 1K free credits | 14.39 |
| **Parallel Search Pro** | 하드 멀티홉 리서치 | 지연 큼 | Pro 티어 | 14.21 |
| **Tavily** | 에이전트 친화, 도메인 allow/deny, include_domains/time_range | SERP 지오타겟 약함 | $0.008/credit, $30/mo | 13.67 |
| **Perplexity Sonar** | 인용+답변 단일콜, sub-400ms | 결정적 SERP 아님 | 토큰+요청 이중가격 | 12.96 |
| **SerpAPI** | Google SERP 정밀 | AI 에이전트 관점 낮음 | 쿼리당 | 12.28 |

**권장 스택(1인 창업자 예산 기준)**:
- **Primary**: Tavily(에이전트 리서치) + Firecrawl(딥 스크랩)
- **Semantic discovery**: Exa ("Find Similar" 경쟁사 탐색)
- **일상 답변**: Perplexity Pro ($20/mo)
- **메모리 레이어**: Memory MCP + Postgres+pgvector

> Tavily는 `include_domains`, `time_range`, `start_date/end_date`로 "지난 30일 r/SaaS 내용만" 같은 타깃팅이 쉬움 → 트렌드 레이더에 적합.

---

## 3. 자동화 파이프라인 아키텍처

### 3.1 전체 구성도 (ASCII)

```
┌─────────────────────── Layer 1: Collectors (Cron/Edge Functions) ───────────────────────┐
│  gh_trending.py   hn_api.py   ph_daily.py   reddit_pushshift.py   x_list.py   rss.py   │
│  g2_scraper.py    capterra.py   play_reviews.py   upwork_rss.py   gtrends_pytrends.py  │
└──────────────────────────────────────┬──────────────────────────────────────────────────┘
                                       │ raw_items (jsonl, s3/minio)
                                       ▼
┌─────────────────────── Layer 2: Normalize & Dedup ──────────────────────────────────────┐
│  Firecrawl (URL→markdown)  →  LLM 전처리(정제/요약 256토큰)  →  text-embedding-3-large   │
└──────────────────────────────────────┬──────────────────────────────────────────────────┘
                                       │ embedded_items
                                       ▼
┌─────────────────────── Layer 3: Storage (pgvector + DuckDB) ─────────────────────────────┐
│  signals(id, source, ts, raw, summary, embedding, weight, url)                          │
│  clusters(id, centroid, first_seen, momentum_7d, momentum_30d)                          │
│  opportunities(id, cluster_id, jtbd, ice, rice, blue_ocean_score, status)               │
└──────────────────────────────────────┬──────────────────────────────────────────────────┘
                                       │
                                       ▼
┌─────────────────────── Layer 4: Analysis Agents (LangGraph/CrewAI) ──────────────────────┐
│  ClusteringAgent  →  JTBDMinerAgent  →  CompetitorGapAgent  →  ScoringAgent              │
│                                                     │                                    │
│                                                     ▼                                    │
│                                    OpportunityReportAgent (주간 MD→Notion/Obsidian)     │
└──────────────────────────────────────────────────────────────────────────────────────────┘
```

### 3.2 수집 주기 및 도구

| 소스 | 도구 | 주기 | 비고 |
|------|------|------|------|
| GitHub Trending | `github-trending-api` / scraping | 일 1회 06:00 KST | 언어별 daily/weekly |
| Hacker News | Firebase HN API (무료) | 30분 | top/new/show/ask/job |
| Product Hunt | GraphQL API | 일 1회 | `makers`, `upvoteCount` 필터 |
| Reddit | PRAW (공식) + Pushshift 대체 | 시간 1회 | subreddit 리스트 yaml로 |
| X/Twitter | twscrape(미승인) / X API Basic $100/mo | 시간 1회 | 키워드/리스트 기반 |
| G2/Capterra | Playwright + rotating proxies | 주 1회 | 카테고리별 1★–2★ |
| Upwork/Fiverr | Upwork RSS + Firecrawl | 일 1회 | 키워드 "AI", "automation" 등 |
| Google Trends | pytrends | 일 1회 | 키워드 pool 비교 |
| Google Play 리뷰 | `google-play-scraper` (npm/py) | 주 1회 | `score<=2 and len(text)>100` |
| App Store | `app-store-scraper` | 주 1회 | 동일 |
| Exploding Topics | Trends API (유료) | 주 1회 | 폴백: 수동 export |
| RSS | `feedparser` + miniflux self-host | 15분 | 뉴스레터 RSS 모음 (TLDR, Ben's Bites, Lenny's) |

### 3.3 코드 스켈레톤 (Python, 단일 파일 < 600줄 원칙 준수)

```python
# collectors/hn.py
import httpx, asyncio, datetime as dt
HN = "https://hacker-news.firebaseio.com/v0"

async def fetch_story(client, sid):
    r = await client.get(f"{HN}/item/{sid}.json")
    return r.json()

async def collect_hn(kinds=("topstories","showstories","askstories"), limit=100):
    async with httpx.AsyncClient(timeout=30) as c:
        out = []
        for k in kinds:
            ids = (await c.get(f"{HN}/{k}.json")).json()[:limit]
            out += await asyncio.gather(*[fetch_story(c, i) for i in ids])
        return [{"source":"hn","id":s["id"],"ts":dt.datetime.fromtimestamp(s["time"]).isoformat(),
                 "title":s.get("title"),"url":s.get("url"),"score":s.get("score",0),
                 "text":s.get("text","")} for s in out if s]
```

```python
# pipeline/embed_cluster.py
from sklearn.cluster import HDBSCAN
import numpy as np, openai
def embed(texts): 
    r = openai.embeddings.create(model="text-embedding-3-large", input=texts)
    return np.array([d.embedding for d in r.data])

def cluster(X, min_cluster_size=5, min_samples=2):
    return HDBSCAN(min_cluster_size=min_cluster_size, 
                   min_samples=min_samples, 
                   metric="cosine").fit_predict(X)
```

> **HDBSCAN**을 권장(DBSCAN 대비 밀도 가변, k-Means처럼 클러스터 수 사전 지정 불필요). 3–14일 롤링 윈도우로 재클러스터링하여 **모멘텀** 계산.

### 3.4 모멘텀 지표

```
momentum_7d   = count(signals in last 7d)  / count(signals in prior 7d)
momentum_30d  = count(signals in last 30d) / count(signals in prior 30d)
velocity      = d(count)/dt (로그 선형 회귀 slope)
```

클러스터 탐지 조건: `momentum_7d >= 2.0 AND first_seen <= 60d ago AND unique_sources >= 3`
→ **"여러 플랫폼에서 동시에 터지는 신규 주제" = 블루오션 후보**

---

## 4. 블루오션 분석 프레임워크 (AI 적용)

### 4.1 Blue Ocean + JTBD 통합 접근

Aktia Solutions(Canva 케이스 분석)이 검증한 접근:
> "산업을 제품 카테고리로 정의하지 말고 **JTBD(고객이 완수하려는 일)**로 정의하라. 그 다음 비고객(non-customers)을 찾아라."

출처: https://aktiasolutions.com/revolutionizing-product-strategy-blue-ocean-strategy-and-jobs-to-be-done/

**1인 창업자용 3단계 JTBD+BOS 프로세스**:
1. **Job Discovery**: Reddit/리뷰 원문 → LLM이 functional/emotional/social jobs 추출
2. **Non-Consumer 탐지**: "현재 도구가 왜 안 맞는가"의 공통 패턴 → Strategyn ODI의 Opportunity Algorithm 적용 (Importance + Unsatisfaction)
3. **ERRC Grid 자동 생성**: Eliminate/Reduce/Raise/Create — LLM에게 경쟁사 5개 feature-matrix를 주고 각 feature를 ERRC 분류

참고: https://strategyn.com/jobs-to-be-done/ (ODI 86% 성공률 주장)

### 4.2 Pain Point Mining 프롬프트 (재현 가능)

aianalyse의 바이럴 프롬프트 + 저자 보완판:

```
# System
You are a SaaS opportunity researcher. You analyze user complaints to
find productizable pain points with demand signals.

# Input
- platform: reddit/g2/appstore
- n_items: 500 posts/reviews in last 90 days
- domain: {target_niche, e.g. "project management for agencies"}

# Task
For the provided corpus, produce a JSON array of the TOP 10 recurring
complaints with the schema:

{
  "pain_id": "P-001",
  "pain_statement": "한 문장 통증 서술 (유저의 목소리 보존)",
  "category": "workflow_gap | integration_missing | pricing | ux | reliability | data_export",
  "frequency": int (멘션 수),
  "severity_1to5": int,
  "exemplar_quotes": [3 raw quotes with source URL],
  "workaround_today": "유저가 현재 사용하는 임시방편",
  "hired_tool_today": "현재 'hire'하고 있는 제품",
  "jtbd_functional": "기능적 일",
  "jtbd_emotional": "감정적 일",
  "budget_signal": "언급된 지출·예산·결제의사 근거",
  "productizable": true/false (SaaS로 해결 가능한가),
  "micro_saas_angle": "1인이 6주 내 MVP 가능한 좁은 각도"
}

Rules:
- Do not invent quotes.
- "hired_tool_today" empty이면 명시.
- productizable=false면 이유 서술.
```

### 4.3 Competitor Gap 프롬프트

```
# System
Competitor feature gap analyst using ERRC (Blue Ocean) + feature matrix.

# Input
- incumbents: [{"name":..., "landing_url":..., "g2_1star_reviews":[...]}]
- user_jobs: [P-001, P-002, ...] from Pain Miner

# Steps
1) For each incumbent, extract feature list from landing + G2 "cons"
2) Build matrix rows=jobs, cols=incumbents, cell={covered|partial|missing}
3) Identify "unserved_intersections" (row has all missing/partial)
4) Propose 3 Blue Ocean angles:
   - Eliminate: 업계가 당연시하지만 제거해도 되는 요소
   - Reduce: 평균 이하로 줄일 요소
   - Raise: 업계 평균 이상으로 올릴 요소
   - Create: 업계가 제공한 적 없는 요소

# Output JSON
{
  "matrix": [[...]],
  "whitespace": ["...unserved job clusters..."],
  "errc_angles": [{angle:"...", evidence:[...], icp:"..."}]
}
```

### 4.4 TAM/SAM 추정 (AI 보조)

순수 LLM 추정은 위험. **다단계 크로스체크**를 강제:
1. Semrush/Ahrefs API로 시드 키워드 `global monthly volume × CPC`
2. BuiltWith / Wappalyzer로 유사 솔루션 설치 수
3. Reddit 해당 subreddit 구독자 × 평균 활성비(5–10%)
4. G2 해당 카테고리 등재 제품 수 × 평균 고객사 수
5. LLM이 위 4개 숫자를 삼각측량 후 신뢰구간 제시 ("보수·중립·낙관")

프롬프트 snippet:
```
Given these independent data points [d1..d4], triangulate TAM (annual $).
Return {pessimistic, base, optimistic, assumptions[], confidence_0to1}.
Never use a single source. If sources disagree >3x, flag as "low_confidence".
```

---

## 5. 실존 사례: AI로 아이디어를 찾는 솔로프리너 도구

| 도구 | URL | 접근 방식 | 가격 | 1인 창업자 활용 |
|------|-----|---------|------|---------------|
| **Ideabrowser** | https://www.ideabrowser.com/ | AI 에이전트 + 인간 큐레이터, "Signal+Execution" | 월 구독 | 매주 큐레이션된 아이디어 + Research Agent로 검증 |
| **Venturekit** | https://www.venturekit.ai/ | AI 사업계획서·재무 예측·LLC 설립 | 요금 차등 | 아이디어 확정 후 문서화 자동화 |
| **Exploding Topics Pro** | https://explodingtopics.com/ | 자체 크롤러로 750K+ 트렌드 DB, Meta Trends, TikTok 인사이트 | 유료(Pro) | 카테고리×성장률로 필터 |
| **Glimpse** | https://meetglimpse.com/ | Google Trends 증강, 계절성/12M 예측 | Free 10/mo, $99/mo | Pytrends 대안 |
| **Trends.co** | https://trends.co/ | 커뮤니티+리포트 기반 트렌드 | $299/yr | 주간 리포트 소비 |
| **Answer Socrates** | https://answersocrates.com/ | 키워드·질문 군집화 | Free–$49/mo | 콘텐츠 SEO 공백 |
| **StartupIdeasDB** | (r/SaaS 출처) | 스타트업 pain point 집계 | - | 반복 통증 카탈로그 |
| **OpinionBase** | opinionbase.io 유형 | 리뷰 집계·감성 분석 | - | B2B 불만 큐레이션 |
| **BuzzSumo** | https://buzzsumo.com/ | 바이럴 콘텐츠·인플루언서 | $199–$999/mo | PR·콘텐츠 각도 |
| **PH Daily Digest** | Product Hunt 이메일 | 큐레이션 신제품 | Free | 경쟁사·각도 파악 |
| **IndiePA** | - | 인디해커용 리서치 PA | - | 아이디어 검증 보조 |

출처:
- https://meetglimpse.com/software-guides/exploding-topics-alternatives/
- https://explodingtopics.com/blog/trend-tools
- https://www.linkedin.com/posts/gisenberg_im-launching-a-new-startup-called-ideabrowsercom-activity-7331731471465914368-gQR3 (Greg Isenberg Ideabrowser 출범 포스트)
- https://answersocrates.com/blog/exploding-topics-alternatives/

### 5.1 실전 워크플로우 예시 (Ideabrowser 스타일 재현)

```
[매일] Tavily 에이전트가 아래 쿼리 실행:
  1. "site:reddit.com/r/SaaS rant OR complaint" time_range=day
  2. "site:g2.com {category} 1-star review" time_range=week  
  3. GitHub trending (언어: Python/TS)
[주 1회] Exa "Find Similar" — 지난주 탑 클러스터의 경쟁 제품 자동 매핑
[주 1회] Pain Miner + Competitor Gap 프롬프트 실행
[주 1회] Opportunity Report MD 파일 생성 → Obsidian vault에 추가
```

---

## 6. 기회 순위화: ICE/RICE + LLM 프롬프트 패턴

### 6.1 프레임워크 요약

| 프레임워크 | 공식 | 용도 | 1인 창업자 적합도 |
|-----------|-----|------|---------------|
| **ICE** | Impact × Confidence × Ease (각 1–10) | 빠른 랭킹 | ★★★★★ |
| **RICE** | (Reach × Impact × Confidence) / Time | 스케일 고려 | ★★★★ |
| **Weighted Scoring** | Σ(wᵢ × scoreᵢ) | 커스텀 기준 | ★★★ |
| **6R** | Reach/Revenue/Resources/Risk/Relationships/Reputation | 복합 의사결정 | ★★ |
| **Kano** | Must-have/Performance/Delight 분류 | 기능 평가 | ★★ |

출처: 
- https://www.kaizenko.com/scoring-frameworks-ice-rice-and-weighted-scoring-for-product-prioritization/
- https://pmtoolkit.ai/learn/prioritization/prioritization-frameworks-comparison

### 6.2 AI 스코어링 프롬프트 (근거 강제형)

```
# System
Opportunity prioritization judge for a solo Micro SaaS founder.
You MUST cite evidence from the attached signals. If evidence is 
absent, lower Confidence to <=3.

# Input
opportunity: {
  id, pain_id, proposed_solution, icp, competitors, 
  signals_refs: [signal_id...]  # supporting evidence links
}

# Scoring rubric (1..10)
Impact: 고객이 기꺼이 월 $30 이상 지불할 가능성
  - 10: 이미 G2에서 대체 구매·Upwork 공고 반복
  - 7:  Reddit에서 "누가 이거 좀 만들어줘" 반복
  - 4:  단일 플랫폼 불만
Confidence: 시그널 품질+반복
  - 10: 3+ 독립 플랫폼, 90일 내 50+ 멘션
  - 6:  2 플랫폼, 20+ 멘션
  - 3:  1 플랫폼 또는 <10 멘션
Ease (1인 6주 MVP):
  - 10: 기존 API 조합 가능, no custom ML
  - 7:  경량 백엔드+프론트만
  - 3:  도메인 전문성·규제·커스텀 모델 필요

# Output
{
  "ice": {"impact":, "confidence":, "ease":, "score": I*C*E, 
          "evidence_refs": [signal_id...]},
  "rice": {"reach_monthly_users_est":, "impact":, "confidence":, 
           "time_weeks":, "score": (R*I*C)/T},
  "blue_ocean_score_0to100": int,  # ERRC 각도 + whitespace 반영
  "kill_criteria": ["어떤 검증 실패 시 즉시 폐기할지 3개"],
  "first_test": "48시간 내 실행 가능한 Smoke Test 1개"
}
```

> "kill_criteria"와 "first_test"를 강제해 **실행 가능한 가설**로만 살아남게 한다.

### 6.3 멀티에이전트 순위화 (재현 패턴)

```
┌─ PainMinerAgent ──────┐
│                       │
├─ CompetitorGapAgent ──┤─→ SynthesisAgent ──→ ScoringAgent (ICE/RICE)
│                       │                          │
└─ DemandSignalAgent ───┘                          ▼
   (Google Trends + Upwork)                 CriticAgent (devil's advocate)
                                                   │
                                                   ▼
                                           Final Ranked Backlog
```

CrewAI/LangGraph 기준. **CriticAgent**는 항상 별도 LLM 인스턴스에서 실행(프롬프트 오염 방지).

---

## 7. 지식 베이스: 주 단위 트렌드 축적 패턴

### 7.1 저장소 설계 (pgvector + DuckDB)

```sql
-- raw signals (append-only)
CREATE TABLE signals (
  id BIGSERIAL PRIMARY KEY,
  source TEXT NOT NULL,          -- 'hn','reddit','g2','upwork',...
  source_id TEXT NOT NULL,
  ts TIMESTAMPTZ NOT NULL,
  url TEXT,
  title TEXT,
  raw_text TEXT,
  summary TEXT,                  -- LLM 256토큰 요약
  embedding VECTOR(3072),        -- text-embedding-3-large
  weight REAL DEFAULT 1.0,
  meta JSONB,
  UNIQUE(source, source_id)
);
CREATE INDEX ON signals USING hnsw (embedding vector_cosine_ops);
CREATE INDEX ON signals (ts DESC);

-- clusters (rolling)
CREATE TABLE clusters (
  id BIGSERIAL PRIMARY KEY,
  label TEXT,
  centroid VECTOR(3072),
  first_seen TIMESTAMPTZ,
  last_seen TIMESTAMPTZ,
  signal_count INT,
  momentum_7d REAL,
  momentum_30d REAL,
  unique_sources INT,
  status TEXT DEFAULT 'active'   -- 'active','peaked','dead'
);

-- opportunities (derived)
CREATE TABLE opportunities (
  id BIGSERIAL PRIMARY KEY,
  cluster_id BIGINT REFERENCES clusters(id),
  jtbd JSONB,
  icp TEXT,
  competitors JSONB,
  errc JSONB,
  ice_score REAL, rice_score REAL, blue_ocean_score REAL,
  kill_criteria JSONB,
  first_test TEXT,
  status TEXT DEFAULT 'candidate', -- candidate/in_test/built/killed
  updated_at TIMESTAMPTZ DEFAULT now()
);
```

### 7.2 시간 축적 패턴

- **Hot (0–7일)**: 새 시그널 raw 저장, 클러스터 임시 라벨
- **Warm (7–30일)**: 반복 검증, 모멘텀 계산, Opportunity 후보 승격
- **Cold (30일+)**: LLM이 "주간 메타 요약" 생성 후 raw→압축 archive
- **승격 룰**: `momentum_7d ≥ 2 AND unique_sources ≥ 3 AND 반복 ≥ 3회` → opportunity 자동 생성

### 7.3 주간 리포트 산출물 (Obsidian/Notion 호환 MD)

```markdown
# Week 17 · 2026-04-20 ~ 2026-04-26

## Top 5 Emerging Clusters
1. **[C-442] "AI meeting notes for field sales"** (momentum 3.4x)
   - Sources: HN(3), r/sales(7), G2 Gong 1★(2), Upwork gigs(4)
   - JTBD: 통신 불안정한 현장에서 오프라인 캡처 후 동기화
   - Whitespace: Gong/Chorus 모두 온라인 전제
   - ICE: 7×8×7=392, RICE: 280
   - First test: 48h Carrd + Reddit 광고 $50 → waitlist CTR

## Killed This Week
- [C-401] "Another AI resume builder" — confidence drop, 포화

## Watchlist (not yet promoted)
- [C-455] ...
```

### 7.4 Memory MCP 연동

모든 에이전트가 `mcp__memory__search_nodes()`로 과거 맥락 조회:
- 동일 아이디어 재출현 시 누적 멘션 합산
- "이미 죽인 아이디어" 플래그로 재탐색 방지
- Learnings(에러/가설 실패) 기록 → 프로젝트 CLAUDE.md 규칙으로 승격

---

## 8. 실행 체크리스트 (1인 창업자용 4주 부트스트랩)

**Week 1 — Collectors**
- [ ] HN/PH/GitHub/Reddit(5 sub)/RSS 수집기 배포 (n8n 또는 cron+python)
- [ ] Postgres + pgvector, Supabase 무료 티어 가능
- [ ] Tavily API 키 ($30/mo)

**Week 2 — Pipeline**
- [ ] OpenAI text-embedding-3-large 적재 파이프라인
- [ ] HDBSCAN 클러스터링 주간 job
- [ ] 모멘텀 SQL 뷰

**Week 3 — Agents**
- [ ] PainMiner, CompetitorGap, Scoring 프롬프트 저장(git)
- [ ] CrewAI 또는 LangGraph로 멀티에이전트 플로우
- [ ] Obsidian vault 연결

**Week 4 — Report & Loop**
- [ ] 주간 MD 자동 생성 + 이메일
- [ ] Kill-criteria 기반 백로그 정리
- [ ] 상위 3개 기회에 smoke test(Carrd+광고 $50) 실행

---

## 9. 리스크와 회피

| 리스크 | 회피책 |
|--------|------|
| LLM 환각으로 허구 quote 생성 | "raw URL 참조 없으면 생략" 프롬프트 강제, Citation Agent 분리 |
| Reddit/X 스크랩 ToS | 공식 API 우선, PRAW/X API Basic($100/mo) |
| G2/Capterra 차단 | Playwright + 저속도(1 rpm) + 자체 큐레이션 |
| 시그널 편향 (영미권) | 한국어 소스(뽐뿌, DC, OKKY, r/korea) 별도 pool |
| 에이전트 무한 루프·비용 폭증 | 토큰 예산 cap, Tavily credit alarm |
| 스코어링의 주관성 | CriticAgent + evidence_refs 강제 |

---

## 10. 출처 (주요)

- Ideabrowser 런칭 포스트 (Greg Isenberg): https://www.linkedin.com/posts/gisenberg_im-launching-a-new-startup-called-ideabrowsercom-activity-7331731471465914368-gQR3
- Ideabrowser: https://www.ideabrowser.com/ · Tools: https://www.ideabrowser.com/tools
- Venturekit: https://www.venturekit.ai/
- Exploding Topics 가이드: https://explodingtopics.com/blog/how-to-find-new-trends · https://explodingtopics.com/blog/trend-tools · https://explodingtopics.com/blog/trend-spotting-websites
- Glimpse Alternatives: https://meetglimpse.com/software-guides/exploding-topics-alternatives/
- Answer Socrates vs alts: https://answersocrates.com/blog/exploding-topics-alternatives/
- Firecrawl 2026 AI Search 가이드: https://www.firecrawl.dev/blog/best-ai-search-engines-agents · Exa 대체: https://www.firecrawl.dev/blog/exa-alternatives
- Firecrawl Alternatives (Crawleo): https://www.crawleo.dev/blog/firecrawl-alternatives-7-search-and-crawl-apis-compared-pricing-params-geo-and-language
- Agentic Search Benchmark (AIMultiple 2026): https://aimultiple.com/agentic-search
- Perplexity vs Tavily RAG: https://alphacorp.ai/blog/perplexity-search-api-vs-tavily-the-better-choice-for-rag-and-agents-in-2025
- Alexander Young — Reddit+AI로 스타트업 아이디어: https://blog.alexanderfyoung.com/how-i-use-reddit-and-ai-to-find-winning-startup-ideas-2025-tutorial/
- aianalyse Pain Point Prompt: https://www.threads.com/@aianalyse/post/DXWdCqnDDPp
- r/SaaS "Boring SaaS 2026" 담론: https://www.reddit.com/r/SaaS/comments/1r964ay/i_think_boring_saas_is_about_to_outperform_ai/
- Deep Research Agents 2025: https://alici.ai/blog/top-deep-research-agents-2025
- Microns Top AI Micro-SaaS 2025: https://www.microns.io/blog/best-ai-micro-saas-startup-ideas-solopreneurs-examples
- Entrepreneur — Solopreneur AI Tools: https://www.entrepreneur.com/business-news/7-ai-tools-solopreneurs-are-using-to-build-7-figure-businesses-with-no-team-and-no-stress
- Entrepreneur Loop — 2026 Solo Founder Tools: https://entrepreneurloop.com/ai-tools-to-scale-solo-business/
- Blue Ocean + JTBD (Aktia): https://aktiasolutions.com/revolutionizing-product-strategy-blue-ocean-strategy-and-jobs-to-be-done/
- JTBD + AI (Mike Boysen): https://medium.com/@mikeboysen/ai-strategy-a-practical-framework-using-jobs-to-be-done-jtbd-5e86f3fa7528
- JTBD original (Strategyn/Ulwick): https://strategyn.com/jobs-to-be-done/
- Designative JTBD+AI: https://www.designative.info/2024/05/26/ai-human-needs-jobs-to-be-done/
- ICE/RICE Kaizenko: https://www.kaizenko.com/scoring-frameworks-ice-rice-and-weighted-scoring-for-product-prioritization/
- Prioritization Frameworks 비교 (pmtoolkit.ai): https://pmtoolkit.ai/learn/prioritization/prioritization-frameworks-comparison
- UX Research Blog 6R/Opportunity Scoring: https://www.uxresearchblog.com/post/insight-prioritization-templates-ice-rice-6r-and-opportunity-scoring
- Ahrefs vs Semrush 2026: https://explodingtopics.com/blog/ahrefs-vs-semrush · https://seomator.com/blog/semrush-vs-ahrefs · https://www.brafton.com/blog/seo/semrush-vs-ahrefs/
- SEO API 카탈로그: https://adsy.com/blog/twenty-eight-plus-seo-apis-for-businesses
- 임베딩 클러스터링 케이스: https://medium.com/towardsdev/mastering-data-clustering-with-embedding-models-87a228d67405
- 벡터 DB 지식 관리: https://www.ais.com/vector-databases-explained-a-key-tool-for-knowledge-management/ · https://blog.naitive.cloud/vector-databases-distributed-knowledge-base-architectures/ · https://aws.amazon.com/blogs/machine-learning/dive-deep-into-vector-data-stores-using-amazon-bedrock-knowledge-bases/
- IndieHackers 아이디어 검증: https://www.indiehackers.com/post/validating-a-job-board-for-indie-hackers-with-founder-experience-125a7db79d
- Startup Idea Validation (Isabella Pennington): https://medium.com/@isabellapennington/startup-idea-validation-basics-how-i-test-my-next-big-idea-before-i-build-d706d3f3397b
- Perplexity for Freelance (Aleksandr Manokhin): https://www.linkedin.com/posts/hinocode_rip-upwork-freelancers-use-perplexity-activity-7388231071840038912-OFId

---

## 부록 A. 통합 에이전트 프롬프트 (CrewAI / LangGraph용 System Message)

```
당신은 1인 SaaS 창업자의 리서치 디렉터이다. 매주 다음을 수행한다:

1. signals DB에서 momentum_7d>=2 AND unique_sources>=3 클러스터 조회
2. 각 클러스터에 대해 PainMiner → CompetitorGap → Scoring 순 실행
3. CriticAgent로 kill_criteria 검증
4. 최상위 5개를 주간 리포트 MD로 작성
5. 각 기회에 48시간 내 실행 가능한 Smoke Test 제안

원칙:
- 모든 주장에는 signals.url 인용 필수 (미인용=Confidence≤3)
- "예상된 오류"·"가설 미검증"도 정상 상태로 간주 금지
- 한국어 시장 시그널(OKKY, DC, 뽐뿌)은 별도 가중치
- Blue Ocean 각도(ERRC) 최소 1개 제시 없으면 reject
```

## 부록 B. 최소 운영 비용 추정 (월)

| 항목 | 비용 |
|------|-----|
| Supabase (Postgres+pgvector) | $0–25 |
| OpenAI embeddings + LLM | $30–100 |
| Tavily Search | $30 |
| Firecrawl | $0–20 |
| X API Basic (선택) | $100 |
| Exploding Topics Pro (선택) | $0–99 |
| Cron 호스트 (Fly.io/Railway) | $5 |
| **합계** | **$95–380/월** |

1인 창업자 스택 $3K–$12K/년 범위 내 ([Entrepreneur Loop, 2026](https://entrepreneurloop.com/ai-tools-to-scale-solo-business/) 기준).

---

_문서 끝. 승격 규칙: 본 파이프라인을 3회 이상 실제 운영하며 반복 발견한 함정은 `.claude/rules/`로 승격._
