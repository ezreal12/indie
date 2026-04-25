# 신뢰성 기반 글로벌 리서치 환경 설계서 (v2.0 — Global-First)

**문서 목적**: 트렌드 조사·정보 조사·블루오션 조사·검증을 *전 세계 시장*을 대상으로 신뢰성 있는 출처 기반으로 수행하기 위한 데이터·도구·워크플로우 설계.
**대상 권역**: 영어권(미국·영국·캐나다·호주·뉴질랜드) 중심, 그 외 권역은 시장 크기(GDP·디지털 GDP·VC 펀딩 규모) 순으로 가중.
**버전**: v2.0 (2026-04-25). v1.0 (한국 편향)은 `research-stack-design.ko-biased.bak.md`로 보관.

---

## 0. 요약 (TL;DR)

1. **단일 도구(Tavily) 의존을 4-Tier 출처 위계로 대체**한다. T1(1차 데이터) > T2(공식 정량) > T3(실시간 시그널) > T4(2차 종합).
2. **글로벌 영어권 중심 + 시장 크기순 동등 매트릭스**로 데이터 소스를 매핑한다. 미국·EU·영국·일본·중국·인도·캐나다·호주를 동등하게 다룬다.
3. **블루오션은 검색이 아니라 5단 게이트 실험**으로 검증한다 (의도→경쟁/기술→사이징→정성→정량).
4. **모든 사실 주장은 Tier 표시 + 트라이앵귤레이션 의무화**. 메커니즘이 다른 3개 출처가 일치할 때만 결정 근거로 사용.
5. **MCP 서버 우선순위 재조정**: 글로벌 학술(OpenAlex)·미국 공시(SEC EDGAR)·자본(Bright Data Crunchbase)·기술 스택·Reddit이 1순위.
6. 한국 시장 데이터는 **부록(섹션 16)** 으로 압축. 한국 진출 또는 한국 단독 가설 검증 시에만 활성화.

---

## 1. 문제 정의

### 1.1 단일 도구 의존의 인식론적 함정
- **인덱스 한계**: Tavily 한 검색 엔진의 인덱스는 결국 표층 웹의 부분집합. 학술 DB·정부 OpenAPI·결제 데이터·1차 인터뷰는 인덱싱되지 않는다.
- **확증 편향**: 같은 키워드를 같은 인덱스에 반복 질의해도 "검증"이 아니라 같은 정보의 재확인일 뿐.
- **시간성 부족**: 정량 시계열, 실시간 검색량, 출원 추이 등 *시간 함수* 데이터는 검색 엔진이 아닌 통계 API에서만 권위 있게 얻는다.
- **권위성 미보장**: Tavily는 LLM 친화 정제 검색이지 *원전(primary source)*  아님.

### 1.2 한국 편향 진단 (v1.0의 결함)
- v1.0은 한국 정부 OpenAPI(KOSIS·OpenDART·KIPRIS·ECOS·빅카인즈) 7개에 글로벌 4개를 부록처럼 부여 → 글로벌 시장(영어권+EU+동아시아)이 매핑에서 빠짐.
- 도메인 가이드 11개가 *전부* 한국 산업 부처/협회 기준 → 글로벌 B2B SaaS·D2C·AI/ML·DevTools·Climate 같은 권역 무관 카테고리가 누락.
- 워크플로우 예시도 한국 단일 시나리오 → 글로벌 진출/글로벌 시장 가설 검증 사례 부재.

### 1.3 누락되어 있던 9개 데이터 계층 (글로벌 관점)
1. **미국 정부 OpenAPI** — SEC EDGAR / FRED / BLS / Census / BEA / USPTO PatentsView
2. **영연방·EU 공식 통계** — UK ONS, Companies House / Stats Canada / ABS Australia / Stats NZ / Eurostat / Destatis
3. **글로벌 학술 메타데이터** — OpenAlex(250M, CC0), Semantic Scholar(200M+TLDR), Crossref, arXiv, PubMed
4. **글로벌 특허 메타** — USPTO PatentsView, EPO OPS, WIPO Patentscope, Lens.org
5. **글로벌 웹 트래픽** — Similarweb, SEMrush, Ahrefs (검색 의도 + 도메인 트래픽 분포)
6. **모바일 앱 시장** — Sensor Tower(=data.ai), AppMagic, Apptopia
7. **B2B 리뷰 의도** — G2, Capterra, TrustRadius (AI 모델이 인용하는 1차 평가 텍스트)
8. **개발자/오픈소스 시그널** — GitHub Trending, OSS Insight, npm/PyPI, Stack Overflow Survey
9. **글로벌 자본** — Crunchbase / PitchBook / Dealroom / Tracxn / CB Insights / Beauhurst / Signal NFX

---

## 2. 핵심 모델: 출처 위계 4-Tier 아키텍처

### 2.1 위계 정의

| Tier | 명칭 | 정의 | 가중치(결정용) |
|---|---|---|---|
| **T1** | 1차 데이터 | 자체 수집 (인터뷰·서베이·관찰·Fake Door 결제 시도) | 1.0 |
| **T2** | 공식 정량 | 정부·국제기관·공시·특허·학술 OpenAPI / SDMX | 0.9 |
| **T3** | 실시간 행동 시그널 | 검색량·웹트래픽·앱 다운로드·소셜·커뮤니티·리뷰 | 0.6 |
| **T4** | 2차 종합·큐레이션 | Tavily / Statista / Gartner / 미디어 보도 | 0.2 (*발견 단계만*) |

### 2.2 작업 방향 원칙
- **발견(Discovery)** : T4 → T3 (가설 형성)
- **사이징(Sizing)** : T2 (정량 근거)
- **검증(Validation)** : T1 (실재성·결제 의사)
- **트라이앵귤레이션(Triangulation)**: 메커니즘이 다른 3개 출처 (예: 검색량 + 특허 + 자본 + 인터뷰)

### 2.3 Tier 메타데이터 스키마 (Memory MCP / 인용 표준)

```json
{
  "claim": "글로벌 plant subscription 시장은 2024~2026 CAGR ≥ 25%",
  "tier": 2,
  "source_url": "https://api.openalex.org/works?...",
  "source_org": "OpenAlex",
  "retrieved_at": "2026-04-25",
  "geographic_scope": ["US", "EU", "UK"],
  "method": "publication-count-trend",
  "independent_corroborations": [
    {"tier": 3, "source": "Google Trends global +186%"},
    {"tier": 2, "source": "USPTO PatentsView class A01G '20→'24 ×4.2"},
    {"tier": 2, "source": "Crunchbase rounds 2023-2025 $112M"}
  ],
  "confidence": "high",
  "freshness_days": 14
}
```

### 2.4 인용 표기 표준
모든 사실 주장은 다음 표기 의무화:
- `[T1: User Interview n=12, 2026-04]`
- `[T2: SEC EDGAR 10-K Apple FY24]`
- `[T2: OpenAlex query, retrieved 2026-04-25]`
- `[T3: Similarweb, 90-day window]`
- `[T4: Tavily search — 발견 단계, 검증 미수행]`

---

## 3. Tier 1 — 1차 데이터: 가장 결정적이면서 가장 부족한 영역

### 3.1 이론적 기반: Mom Test (Rob Fitzpatrick)
세 가지 절대 규칙:
1. **미래 가정 금지** — "쓰실 거예요?" / "얼마면 사실래요?" 같은 질문은 항상 거짓 양성을 만든다.
2. **과거 행동만 묻기** — "지난 30일 동안 그 문제를 어떻게 해결하셨나요?" / "마지막으로 그 일이 발생한 게 언제인가요?"
3. **약속 없는 칭찬은 0점** — 시간(time)/평판(reputation)/돈(cash) 약속만이 진짜 시그널.

### 3.2 시그널 위계 (응답의 신뢰도 순)

| 신호 | 가치 | 예 |
|---|---|---|
| 결제 시도 (환불 가능) | ★★★★★ | "지금 사전결제 $20" |
| 평판 약속 | ★★★★ | "내 동료 3명 소개해드릴게요" |
| 시간 약속 | ★★★ | "다음 주 수요일 30분 더 통화" |
| 구체적 과거 행동 | ★★★ | "지난달에 X 시도, Y 비용 지출" |
| 일반적 불만 | ★★ | "그거 정말 짜증나죠" |
| 미래 의향 | ★ (잡음) | "있으면 쓸 것 같아요" |
| 칭찬 | 0점 | "아이디어 멋지네요" |

### 3.3 표준 인터뷰 가이드 (5문항)
1. **마지막 발생 시점** — "지난번에 X 문제가 발생한 게 언제, 어떤 상황이었나요?"
2. **현재 해결책** — "지금은 어떻게 해결하고 계세요? 어떤 도구/사람/방법을 쓰시나요?"
3. **현재 비용** — "현재 해결책에 시간/돈을 얼마나 쓰시나요?"
4. **불만 지점** — "현재 방식에서 가장 짜증나는/오래 걸리는 부분은 어디인가요?"
5. **이상 상태** — "마법처럼 해결된다면 일주일 후 어떤 모습일까요?" (*마지막에만, 그 외 미래형 금지*)

### 3.4 1차 데이터 도구 스택 (글로벌)

#### 3.4.1 인터뷰·모집
| 도구 | 용도 | 가격 | 권역 |
|---|---|---|---|
| **User Interviews** | 글로벌 패널 모집·스케줄링 | $45~$150/응답자 | US 중심, 글로벌 가능 |
| **Respondent.io** | 전문직·B2B 패널 | $50~$300/응답자 | US/EU |
| **Wynter** | B2B 메시지 테스트 | $1,200+/연구 | 글로벌 B2B |
| **Calendly + Zoom** | 자체 모집 인터뷰 | 무료~$15/월 | 글로벌 |
| **LinkedIn Sales Navigator** | B2B 타겟팅 + 콜드 아웃리치 | $99/월 | 글로벌 |
| **Reddit / Slack 커뮤니티** | 무료 모집 | 무료 | 영어권 |

#### 3.4.2 서베이·테스크
| 도구 | 용도 | 가격 |
|---|---|---|
| **Typeform** | 정성·정량 서베이 | $25~$83/월 |
| **Tally** | 무료 무제한 서베이 | 무료 |
| **Maze** | 프로토타입 사용성 + 설문 | $99~$299/월 |
| **UserTesting** | 비디오 사용성 테스트 | 엔터프라이즈 |
| **Lookback** | 라이브 사용성 인터뷰 녹화 | $25~$159/월 |
| **Dovetail** | 인터뷰 분석·태깅·인사이트 통합 | $49~$199/월 |

#### 3.4.3 분석·태깅
| 도구 | 용도 |
|---|---|
| **Otter.ai / Fireflies / Grain** | 인터뷰 자동 전사 |
| **Dovetail** | 정성 분석 + 테마 추출 |
| **Notion / Airtable** | 인사이트 보관·연결 |

### 3.5 Fake Door 테스트 SOP

**목적**: 실제 빌드 전에 결제 의향을 측정.

```
Step 1: 랜딩페이지 (1~2시간)
  - Carrd ($19/년) / Framer / Webflow / Vercel + Next.js
  - 가치 제안 + Hero + 기능 3개 + 가격 + CTA "Start Free Trial / Pre-order"

Step 2: 광고 ($50~$150)
  - Meta Ads (글로벌 B2C/D2C)
  - Google Ads (검색 의도가 있을 때)
  - LinkedIn Ads (B2B SaaS)
  - Reddit Ads (특정 서브레딧)

Step 3: 측정 (Plausible / GA4 / PostHog)
  - 광고 → LP CTR
  - LP → CTA 클릭률
  - CTA → 결제 시도율 (Stripe Checkout 환불 가능)
  - "결제 시도 후 완료 못 한 사용자에게 환불 + 인터뷰 요청" 자동화

Step 4: 임계값
  - LP CTR ≥ 2%
  - CTR → CTA ≥ 3%
  - 결제 시도 ≥ 5건 (소액 ARPU 기준) / ≥ 1건 (B2B 고가)
```

**원칙**: Fake Door는 *기만이 아니다*. 결제 시도자에게는 즉시 환불 + 솔직한 사정 설명 + 베타 우선권. 이 단계에서 결제 시도자는 가장 가치 있는 인터뷰 자원.

---

## 4. Tier 2 — 공식 정량 데이터 (글로벌 매트릭스)

### 4.1 미국 (영어권 1순위, 글로벌 기준점)

| 출처 | URL | 데이터 | API | 가격 |
|---|---|---|---|---|
| **SEC EDGAR** | data.sec.gov | 10-K, 10-Q, 8-K, XBRL 재무 | REST JSON, 실시간 (delay <1초), 벌크 ZIP | 무료 (User-Agent 등록) |
| **FRED** (St. Louis Fed) | fred.stlouisfed.org | 거시 시계열 816,000+ (BLS·BEA·Census 통합) | REST JSON, API key | 무료 |
| **BLS** | bls.gov/data | 직무·고용·물가·생산성 | REST JSON, 등록 시 50 series · 500 query/day | 무료 |
| **US Census Bureau** | census.gov/data | 인구·사업체·산업분포 | REST JSON | 무료 (key 필요) |
| **BEA** (Bureau of Economic Analysis) | bea.gov | GDP·산업·국제수지 | REST JSON | 무료 |
| **USPTO PatentsView** | patentsview.org | AI 인명 disambig 처리된 미국 특허 | REST + 벌크 다운로드 | 무료 |
| **Data.gov** | data.gov | 모든 연방 부처 데이터셋 카탈로그 | 다양 | 무료 |
| **Grants.gov / SBIR.gov** | — | 미국 정부 보조금/창업 지원 | REST | 무료 |

**활용**:
- 미국 상장 경쟁사: SEC EDGAR XBRL → 매출·R&D·세그먼트 추적 자동화
- 거시 사이클: FRED `DGS10`/`UNRATE`/`CPIAUCSL` → 시장 타이밍 판단
- 미국 노동시장: BLS OEWS → 직무별 고용·임금 (B2B SaaS TAM 산정용)
- 미국 사업체: Census County Business Patterns → SIC/NAICS별 사업체 수 (SAM 산정용)

### 4.2 영연방·기타 영어권

| 출처 | 권역 | 데이터 | API | 가격 |
|---|---|---|---|---|
| **Companies House** | UK | 등기·회계·임원·실소유주 | REST OpenAPI 3.0, Streaming, URI | 무료 (10년+ 100% 개방, 16B+ 호출/년) |
| **ONS** (Office for National Statistics) | UK | 인구·경제·노동·물가 | REST JSON | 무료 |
| **Statistics Canada** | CA | 거시·인구·산업 | Web Data Service (WDS) REST | 무료 |
| **ABS Data API** | AU | 호주 통계청 (CPI, GDP, 노동, Census) | SDMX 2.1 REST (Beta) | 무료 |
| **Stats NZ** | NZ | 뉴질랜드 통계 | OData / CSV | 무료 |
| **Reserve Bank** (Fed/BoE/BoC/RBA/RBNZ) | 각국 | 금리·환율·통화 | 각자 REST | 무료 |
| **IPO** (UK Patent Office) | UK | 영국 특허 | OPS 경유 | 무료 |
| **Beauhurst** | UK | UK 비상장사 (스타트업·SMB 깊이) | REST | 유료 |

### 4.3 EU·서유럽

| 출처 | 권역 | 데이터 | API | 가격 |
|---|---|---|---|---|
| **Eurostat** | EU | 거시·인구·산업·SILC·LFS·COMEXT 무역 | REST + SDMX 2.1/3.0 + Catalogue API | 무료 |
| **ECB Statistical Data Warehouse** | EUR area | 통화·금리·환율 | REST SDMX | 무료 |
| **Destatis** (GENESIS-Online) | DE | 독일 통계 | REST (German+English) | 무료 |
| **INSEE** | FR | 프랑스 통계 | REST SDMX | 무료 |
| **EPO Open Patent Services (OPS)** | EU+EU | 유럽특허청 + INPADOC + 국가 패밀리 | REST XML | 무료 (4GB/주) |
| **OpenCorporates** | 글로벌 | 245개국 1억+ 회사 통합 등기 | REST | 무료 티어 + 유료 |

### 4.4 동아시아 (시장 크기 2~3순위)

| 출처 | 권역 | 데이터 | API | 가격 |
|---|---|---|---|---|
| **e-Stat** | JP | 일본 정부 통계 종합 (인구·경제·산업·노동) | REST JSON (App ID 필수) | 무료 |
| **EDINET** | JP | 일본 상장사 공시 (Annual Securities Report 등 XBRL) | REST JSON, API key | 무료 |
| **J-PlatPat** | JP | 일본 특허·실용·디자인·상표 | 검색 + 다운로드 | 무료 |
| **NBS** (National Bureau of Statistics) | CN | 중국 거시·인구·산업 | 웹 + API (중국어) | 무료 |
| **CNINFO / 巨潮资讯** | CN | 중국 상장사 공시 | 웹 + 일부 API | 무료 |
| **CNIPA** | CN | 중국 특허청 | EPO OPS 경유 가능 | 무료 |
| **Bank of Japan / 中国人民银行** | JP/CN | 통화·금리 | REST | 무료 |

### 4.5 인도·신흥시장

| 출처 | 권역 | 데이터 | API | 가격 |
|---|---|---|---|---|
| **MoSPI / data.gov.in** | IN | 인도 통계·OGD | REST | 무료 |
| **MCA21** | IN | 인도 회사 등록 | 검색 | 무료 |
| **Tracxn** | IN/Asia | 인도·동남아 스타트업 1.5M+ | REST 한정 | 유료 (~$300/월) |
| **IBGE** | BR | 브라질 통계 | REST | 무료 |
| **DANE** | CO | 콜롬비아 통계 | REST | 무료 |
| **Singstat** | SG | 싱가포르 | REST | 무료 |
| **DGBAS** | TW | 대만 | REST | 무료 |

### 4.6 국제기관 (지역 무관 글로벌 비교)

| 출처 | 데이터 | API |
|---|---|---|
| **World Bank Open Data** | 230+ 국가 거시·발전 지표 (Data360) | REST JSON, 무료 |
| **OECD Data Explorer** | 38개국 비교 통계 | SDMX REST, 무료 |
| **IMF Data Portal** | World Economic Outlook, IFS, BOP, GFS | REST JSON (data.imf.org), 무료 |
| **BIS** (Bank for International Settlements) | 국제금융·환율·은행 | REST | 무료 |
| **WIPO Patentscope** | 83M+ 특허 (PCT + 국가공보), 9개 언어 | REST + XML | 무료 |
| **UN Comtrade** | 무역 흐름 (HS/SITC 코드별) | REST | 무료 (제한 + 유료 Premium) |
| **ITC Trade Map** | 무역·시장 접근 | 웹 + REST | 무료 + 유료 |
| **ILOSTAT** | 글로벌 노동시장 | REST | 무료 |
| **WHO GHO** | 글로벌 보건 | REST | 무료 |
| **FAO** | 농업·식품 | REST | 무료 |

### 4.7 글로벌 학술 메타데이터 (R&D·기술 성숙도)

| API | 규모 | 인증 | 라이선스 | 핵심 가치 |
|---|---|---|---|---|
| **OpenAlex** | 250M 논문, 100M+ 저자 | 불필요 (`mailto` polite pool 권장) | **CC0** (완전 개방) | 권역·기관·저자 분석. 학술 트렌드의 1순위 |
| **Semantic Scholar** | 200M+ 논문 + AI **TLDR** + 임베딩 | 무료 키 (선택) | 개방 | 의미 검색 + 핵심 요약 자동 |
| **Crossref** | DOI 메타데이터 + 인용 그래프 | 불필요 | 개방 | 인용 네트워크 |
| **arXiv** | 2M+ 프리프린트 | 불필요 | CC | AI/ML/물리/수학 최신성 |
| **PubMed/PMC** | 7.5M 의학 논문 | 불필요 | 개방 | 의학·생명 |
| **CORE** | 207M 오픈액세스 풀텍스트 | 무료 | 개방 | 풀텍스트 검색 |
| **OpenCitations** | 1.4B 인용 | 불필요 | CC0 | 인용 그래프 |

**활용**:
- *기술 성숙도 곡선* — 키워드별 연도별 논문 수 (OpenAlex `works?filter=...&group_by=publication_year`)
- *연구 그룹 매핑* — 저자 협업 네트워크 (OpenAlex authors + institutions)
- *영향력 측정* — 인용 그래프 (Crossref/OpenAlex citing_works_count)

### 4.8 글로벌 특허 (경쟁 진입·기술 강도)

| 도구 | 커버리지 | API | 가격 |
|---|---|---|---|
| **USPTO PatentsView** | US (AI disambig) | REST JSON | 무료 |
| **EPO OPS** | EU + INPADOC + 국가 패밀리 | REST XML | 무료 (4GB/주) |
| **WIPO Patentscope** | 83M, PCT + 국가공보, 9 언어, WIPO Translate | REST + XML | 무료 |
| **Lens.org** | 119M+, 105 jurisdictions, 학술 + 특허 통합 | REST JSON/TSV | 무료 + 유료 벌크 |
| **Google Patents** | 통합 검색 + ML 분류 | BigQuery 공개 데이터셋 | 무료 |
| **PQAI** | 시맨틱 검색 + CPC 예측 | REST JSON | 무료 1k/h, $20/월 |
| **PatSnap** (MCP 지원) | 200M+, R&D 워크플로우 | MCP | 엔터프라이즈 |

**검증 방법**: 한 가설에 대해 **USPTO + EPO OPS + WIPO Patentscope** 3중 검증으로 글로벌 출원 추이 추출. 출원 폭증 + 자본 라운드 동시 시 "후기 블루오션".

### 4.9 글로벌 자본·M&A·스타트업

| 도구 | 강점 | 가격 | API |
|---|---|---|---|
| **Crunchbase** | 4M+ 회사, 자금 라운드, Funding/Exit 예측 | $49~$/사용자, API 별도 | REST |
| **PitchBook** | 사모/벤처 best-in-class, 펀드 LP/GP | 엔터프라이즈 (5자리) | MCP 서버 제공 |
| **Dealroom** | EU 강점, 정부·기업 파트너 | 티어드 (EUR) | REST API |
| **Tracxn** | 인도·동남아 강점, 1.5M+ | ~$300/월 | 제한적 |
| **CB Insights** | 시장 맵, 예측 분석 | 엔터프라이즈 | — |
| **Beauhurst** | UK 비상장사 깊이 | 유료 | REST |
| **Signal NFX** | 무료 (창업자용) | 무료 | — |
| **OpenVC** | 무료 VC 디렉토리 | 무료 | — |
| **AngelList Talent / Wellfound** | 스타트업 채용·자금 | 무료~ | 제한 |
| **Crunchbase News** | 무료 트렌드 보고서 (분기별) | 무료 | RSS |

**2025 시장 데이터** [T2: Crunchbase News 2025]:
- 글로벌 VC 펀딩 $425B, +30% YoY
- AI 부문 megaround ($500M+) 비중 58%
- OpenAI $40B 라운드 (사상 최대 사적 라운드), $500B 밸류

---

## 5. Tier 3 — 실시간 행동 시그널 (글로벌)

### 5.1 검색 트렌드 (의도 신호)

| 도구 | 가격 | 강점 |
|---|---|---|
| **Google Trends** | 무료 | 2004~, 230+ 국가, 상대값 |
| **Glimpse** | $99/월 | Google Trends + **절대 검색량** + 12개월 예측 (87% 정확도) + 채널별 분포 |
| **Exploding Topics** | $39/월 (연간) | 6~24개월 **선행 신호** (Reddit/포럼/팟캐스트 종합) |
| **Answer Socrates** | 무료~$49/월 | 질문 기반 키워드 (PAA, autocomplete) |
| **SparkToro** | $50~$225/월 | 잠재고객이 모이는 채널·해시태그·인플루언서 |
| **Keyword Planner** | 무료 (Google Ads 계정) | 광고 입찰가 (지불 의사 proxy) |

### 5.2 웹 트래픽·SEO (도메인 시그널)

| 도구 | 가격 (2026 기준) | API |
|---|---|---|
| **Similarweb** | Web Intelligence $199+/월, AI Search $129+/월, 엔터프라이즈 별도 | REST |
| **SEMrush** | Pro $139.95 / Guru $249.95 / Business $499.95 (API 포함) | REST (Business+) |
| **Ahrefs** | Starter $29 / Lite $129 / Standard $249 / Advanced $449 / Enterprise $1,499 (API 포함) | REST (Enterprise) |
| **Moz Pro** | $49~$299/월 | 제한 |
| **SE Ranking** | $65~$259/월 | 제한 |
| **Spyfu** | $39~$299/월 | 제한 |

**조합 권장**:
- 검색 의도(키워드 트래픽): **Ahrefs** 또는 **SEMrush**
- 도메인 트래픽 분포·앱 트래픽: **Similarweb**
- 빠른 sanity check: **Google Trends + Glimpse**

### 5.3 모바일 앱 시장

| 도구 | 가격 | 비고 |
|---|---|---|
| **Sensor Tower** | $25k~$40k/년 (소규모) | 2024년 data.ai/App Annie 인수, 사실상 표준 |
| **AppMagic** | 견적 | 18개 도구, 가성비 |
| **Apptopia** | 견적 | 실시간성 |
| **Apptica** | $11k+/년 | 광고 크리에이티브 분석 |
| **Mobile Action** | $69~$ | ASO 특화 |
| **App Store Connect / Google Play Console** | 무료 | 자체 앱 한정 |

### 5.4 기술 스택 탐지 (B2B SaaS 침투 분석)

| 도구 | 가격 | 커버리지 |
|---|---|---|
| **BuiltWith** | $295~$995/월, $5/월 free lookup | 113k tech, 414M 도메인, 주간 크롤 |
| **Wappalyzer** | $450/월 | 클라이언트 렌더링 빠름, closed-source |
| **SimilarTech** | 견적 | 시장 점유율 트렌드 |
| **WhatRuns** | 무료 (브라우저 익스텐션) | 빠른 lookup |
| **DetectZeStack** | $5/월 (RapidAPI) | 신생, 가성비, DNS/TLS 추가 |
| **HG Insights** | 엔터프라이즈 | B2B 인텐트 데이터 |

**활용**: 경쟁사·잠재 고객사가 어떤 SaaS를 쓰고 있는지 → 침투 가능 시장(TAM proxy) + 교체 가능성.

### 5.5 소셜 (글로벌 의도·문화)

| 플랫폼 | 접근 | 가격 |
|---|---|---|
| **Reddit API** | 공식 | $0.24/1k req (2023~ 유료화), Pushshift 차단 |
| **Reddit 대안** | Pullpush.io / Reddscan / BigIdeasDB MCP | 무료~ 사용량 |
| **X (Twitter) API** | 공식 | Basic $100/월, Pro $5,000/월 |
| **YouTube Data API** | 공식 | 무료 (10,000 unit/일) |
| **TikTok Creative Center** | 공식 | 무료 (해시태그·사운드·크리에이터 트렌드) |
| **TikTok Research API** | 공식 | 학술용 무료, 비학술은 제한 |
| **Discord** | 공식 봇 API | 무료 (서버별 권한) |
| **Threads / Bluesky / Mastodon** | 공식 | 무료~ (Bluesky AT Protocol 완전 개방) |

### 5.6 커뮤니티·인디 시그널 (영어권 인디 해커 생태계)

| 출처 | 가치 | API |
|---|---|---|
| **Hacker News (Algolia)** | 영어권 기술·창업 의제 1순위 | REST 무료 (`hn.algolia.com/api`) |
| **HN BigQuery 공개** | 47M+ 글 SQL 분석 | BigQuery 무료 |
| **Product Hunt** | 신제품 출시·투표 | REST 무료 |
| **Indie Hackers** | 영어권 인디 SaaS 매출 공유 | 비공식 스크래핑 + 공식 디렉토리 |
| **Reddit r/SaaS, r/Entrepreneur, r/SideProject, r/microsaas** | 인디 페인·기회 | 위 Reddit API |
| **Stack Exchange (SO/SU/etc.)** | 기술 페인 | REST 무료 |
| **GitHub Discussions / Issues** | 오픈소스 페인 | GitHub REST/GraphQL 무료 |

### 5.7 B2B 리뷰 (구매 의도 + AI 모델 인용)

| 출처 | 규모 | API |
|---|---|---|
| **G2** | 3M+ 리뷰, 150k+ 제품, 2k+ 카테고리, 실시간 인텐트 | 공식 API (Vendor 계약) |
| **Capterra** (Gartner 자회사) | 1.5M+ 리뷰 | 제한 |
| **TrustRadius** | 깊이 있는 검증된 리뷰 | $30k/년 (Vendor) |
| **GetApp / Software Advice** | Gartner 가족 | 제한 |
| **Gartner Peer Insights** | 검증된 엔터프라이즈 리뷰 | 제한 |

**중요**: 2024~2026년 ChatGPT/Perplexity/Gemini 같은 AI 시스템이 B2B 제품 추천 시 G2/Capterra 리뷰 텍스트를 *직접 인용* 한다 [T4: drewtracy.com 2026]. 즉 리뷰 사이트는 AI 검색 시대의 1차 발견 채널이다.

### 5.8 개발자·오픈소스 시그널 (DevTools / AI / Infra 시장)

| 출처 | 데이터 | API |
|---|---|---|
| **GitHub REST/GraphQL** | 모든 공개 활동 | 무료 (인증 시 5k req/h) |
| **GitHub Trending** | 일/주/월 트렌딩 리포 | 비공식 스크래핑 |
| **OSS Insight** (PingCAP) | 10B+ GitHub 이벤트 분석 | 무료 |
| **GH Archive** | 2011~ 모든 이벤트 | BigQuery 무료 |
| **npm registry** | JavaScript 패키지 다운로드 | 무료 |
| **PyPI BigQuery** | Python 패키지 다운로드 | BigQuery 무료 |
| **Crates.io / Packagist / RubyGems** | 각 언어 | 무료 |
| **Docker Hub** | 이미지 풀 카운트 | 무료 |
| **Stack Overflow Developer Survey** | 연간 65k+ 응답, 기술 트렌드 | CSV 다운로드 (CC) |
| **Stack Overflow Trends** | 태그별 질문량 | 무료 |
| **State of JS / Python / DevOps** | 매년 설문 | 무료 |

### 5.9 인재 시장 시그널 (B2B 시장 사이징의 강력한 proxy)

| 출처 | 데이터 |
|---|---|
| **LinkedIn Talent Insights** | 직무·산업·지역별 인재 풀 (유료) |
| **Glassdoor** | 회사 평판·연봉·면접 후기 |
| **Levels.fyi** | 테크 연봉 (스톡 포함) — 글로벌 |
| **Indeed Hiring Lab** | 채용 공고량 시계열 |
| **BLS OEWS** | 미국 직무·임금 |
| **Eurostat LFS** | EU 노동시장 |
| **혁신기업 채용 추이** (예: 5명→50명) → 자본 유입 증거 보완 |

### 5.10 엔터프라이즈 소셜 리스닝

| 도구 | 가격 | 강점 |
|---|---|---|
| **Brandwatch** | 엔터프라이즈 | 모든 플랫폼·고급 AI |
| **Talkwalker** | $9k+/년 | 영상/이미지 인식, 위기 감지 |
| **Meltwater** | 엔터프라이즈 | PR/언론 강점 |
| **Sprinklr** | $299+/월 | 통합 CX |
| **Brand24** | $79~$399/월 | SMB |
| **Mentionlytics** | $49~$399/월 | 가성비 |
| **Awario** | $49~$399/월 | 스타트업 |
| **BuzzSumo** | $199~$999/월 | 콘텐츠 + 인플루언서 |

---

## 6. Tier 4 — 종합·큐레이션 (현재 100% 의존 중인 영역)

### 6.1 도구
| 도구 | 가격 | 용도 |
|---|---|---|
| Tavily MCP | API key 무료~$ | LLM 친화 검색 |
| Statista | $39~$199/월 | 시장 통계 (2차, 추정 다수) |
| Gartner / IDC / Forrester | 수천~수만 달러 | 분석가 보고서 |
| IBISWorld | 견적 | 산업 보고서 |
| AlphaSense (MCP 지원) | 견적 | AI 검색 + 트랜스크립트 |
| Bloomberg Terminal | $2,000+/월 | 금융 데이터 |
| FactSet (MCP 지원) | 견적 | 펀더멘털 |
| TrendWatching / Trend Hunter | 구독 | 큐레이션 트렌드 |

### 6.2 사용 원칙 (절대 규칙)
- **발견(Discovery)·맥락(Context) 단계만**
- 정량 주장은 절대 T4 단독 인용 금지 → T2 원전 추적 의무
- 시간 절약용으로만 사용, 의사결정 근거로는 사용 불가
- T4에서 나온 "시장 규모 X조" 같은 숫자는 *반드시* T2(World Bank/OECD/공시)로 재구성

---

## 7. MCP 서버 통합 (Claude Code 환경)

### 7.1 글로벌 우선 설치 권장 MCP

| MCP 서버 | 데이터 | 가격 | 우선순위 |
|---|---|---|---|
| **OpenAlex MCP** (자체 구축 권장) | 250M 학술 논문 (CC0) | 무료 | ★★★ |
| **Semantic Scholar MCP** | 200M + AI TLDR | 무료 | ★★★ |
| **SEC EDGAR MCP** (Josh Floth 등 커뮤니티) | 미국 공시 | 무료 | ★★★ |
| **Bright Data Web MCP** | Crunchbase, LinkedIn 등 차단 우회 | 5k req 무료/월 | ★★★ |
| **BigIdeasDB Reddit MCP** | 149+ 서브레딧 페인포인트 | 사용량 | ★★★ |
| **Tavily MCP** (이미 설치됨) | LLM 친화 웹 검색 | 무료~ | — |
| **PatSnap MCP** | 200M 특허 + R&D 워크플로우 | 엔터프라이즈 | ★★ |
| **Financial Modeling Prep MCP** | 주가·재무·SEC 보조 | 무료 티어 | ★★ |
| **Alpha Vantage MCP** | 주식·외환·암호화폐 시계열 | 무료 25/일 | ★★ |
| **Finnhub MCP** | 실시간 주가·SEC·인사이더 | 무료 60/분 | ★★ |
| **PitchBook MCP** | 사모/벤처 자연어 쿼리 | 엔터프라이즈 | ★ |
| **FactSet MCP** | 기업 펀더멘털 | 엔터프라이즈 | ★ |
| **AlphaSense MCP** | AI 검색 + 트랜스크립트 | 엔터프라이즈 | ★ |
| **HN MCP** (HackerBook 등) | HN 47M+ 글 | 무료 | ★★ |
| **Memory / Mem0 MCP** | 장기 컨텍스트 + 출처 메타 | 무료 | ★★★ |
| **Context7** (이미 설치됨) | 라이브러리 문서 | 무료 | — |

### 7.2 자체 구축 권장 MCP (글로벌 우선)

각각 50~200줄 규모의 Python/TypeScript MCP SDK 구현. `mcp-builder` 스킬 활용.

1. **OpenAlex MCP** — 학술 메타데이터 (가장 우선, CC0이라 라이선스 안전)
2. **FRED MCP** — 거시 시계열 (Alpha Vantage MCP에 일부 있으나 FRED 전용 필요)
3. **EPO OPS MCP** — 글로벌 특허 패밀리
4. **Eurostat SDMX MCP** — EU 통계
5. **GitHub Trending / OSS Insight MCP** — DevTools 시장 시그널
6. **G2 / Capterra 리뷰 MCP** — B2B 인텐트 (공식 파트너 계약 필요할 수 있음)
7. (보조) ABS / Stats Canada / Companies House MCP — 영연방 정량
8. (보조, 한국 진출 시) OpenDART / KOSIS / KIPRIS MCP

### 7.3 설치 위치

`.claude/settings.json` 또는 `~/.claude/settings.json`의 `mcpServers` 섹션에 추가. 자체 구축 MCP는 `mcp-servers/` 디렉토리에 두고 `command: "node"` 또는 `command: "python"`으로 등록.

---

## 8. 5단 게이트 블루오션 검증 시스템 (글로벌)

블루오션을 "검색"이 아니라 **순차 게이트 통과 여부**로 판정.

### Gate 1: 의도 시그널 (T3) — "사람들이 찾고 있는가"
- **체크**: Google Trends + Glimpse (절대 검색량) + Exploding Topics (선행) + 권역별 (Naver / Baidu / Yandex 필요시)
- **임계값**:
  - 12개월 글로벌 검색량 +50% 이상
  - 절대 검색량 월 1,000+ (롱테일 가능)
  - 검색이 *영어권 + 1개 다른 권역*에서 동시 상승

### Gate 2: 경쟁/기술 시그널 (T2) — "누가 들어오고 있는가"
- **체크**: USPTO PatentsView + EPO OPS + WIPO Patentscope (글로벌 출원) + Crunchbase + Dealroom (자본 라운드) + GitHub Trending (오픈소스 가속도)
- **임계값**:
  - 글로벌 특허 출원 3년간 ×2 이상
  - 글로벌 자본 라운드 1건 이상 ($1M+) *또는* GitHub stars 가속도
- **해석**:
  - 출원 폭증 + 자본 + 검색 → "후기 블루오션 / 초기 레드오션"
  - 출원 미미 + 검색 증가 → 진짜 블루오션 가능성

### Gate 3: 자본/시장 사이징 (T2) — "시장이 충분히 큰가"
- **체크**: 권역별 통계 (FRED + Eurostat + e-Stat + 인도 MoSPI) + 학술 (OpenAlex 인구·소비) + Crunchbase 글로벌 펀딩
- **계산**: TAM/SAM/SOM (Top-down × Bottom-up 둘 다 산정 → 일치 여부)
- **임계값**: SOM(3년차) ≥ 비즈니스 최소 매출 목표

### Gate 4: 1차 정성 검증 (T1) — "진짜 페인인가"
- **체크**: User Interviews / Respondent.io / Wynter / Reddit·Slack 커뮤니티 모집 → Mom Test 인터뷰 8명+ (영어권 5 + 다른 권역 3)
- **임계값**:
  - 8명 중 6명 이상이 "최근 30일 내 그 문제 겪었다"
  - 5명 이상이 현재 어떤 식으로든 (불완전하게) 해결 시도 중
  - 2명 이상이 시간/평판/돈 약속

### Gate 5: 1차 정량 검증 (T1) — "지갑이 열리는가"
- **체크**: Fake Door 랜딩 + 광고 $100~$300 (Meta + Google + LinkedIn 권역별)
- **임계값**:
  - 광고 → LP CTR ≥ 2%
  - LP → 결제 시도율 ≥ 3%
  - 사전예약 결제 ≥ 5건 (소액) / ≥ 1건 (B2B 고가)

### 게이트 통과 표 (예시)

| 가설 | G1 | G2 | G3 | G4 | G5 | 판정 |
|---|---|---|---|---|---|---|
| AI 코드 리뷰 (B2B SaaS) | ✓ | ✓ | ✓ | ✓ | 진행중 | 빌드 진입 직전 |
| 분산형 ID 지갑 (D2C) | ✓ | ✓ | ✗ | — | — | G3 폐기 |
| 펫 텔레헬스 (글로벌 B2C) | ✓ | ▲ | ✓ | ✗ | — | G4 폐기 |
| Climate accounting (B2B) | ✓ | ✓ | ✓ | ✓ | ✓ | 빌드 진입 |

**원칙**: 게이트는 순차 진행. 어느 게이트라도 실패 → 즉시 폐기 또는 가설 재구성. "거의 통과"는 통과 아님.

---

## 9. 환경 개선 로드맵

### Phase 1 — 즉시 적용 (Week 1)
**목표**: Tier 위계 강제 + 글로벌 무료 인프라 확보

#### 1.1 규칙 개정 (`.claude/rules/always-loaded/web-search.md`)
다음 추가:
- 모든 정량 주장은 T2 출처 1개 이상 필수
- 의사결정 근거는 메커니즘이 다른 3개 출처 트라이앵귤레이션
- Tavily 결과는 *발견 단계*로만 사용
- 인용 시 `[T1: ...]` `[T2: ...]` 표기 의무화
- Memory MCP 저장 시 Tier + geographic_scope 메타데이터 함께 저장
- **글로벌 우선**: 권역 명시 없는 검색은 영어권(US/UK/CA/AU/NZ) 기본, 그 외 권역은 시장 크기 가중

#### 1.2 무료 글로벌 API 키 발급 (체크리스트)
- [ ] **SEC EDGAR** — User-Agent 등록 (이메일)
- [ ] **FRED** — fredaccount.stlouisfed.org → API key
- [ ] **BLS** — bls.gov/developers → 등록
- [ ] **US Census** — api.census.gov → key
- [ ] **USPTO PatentsView** — patentsview.org → key
- [ ] **Companies House** — developer.company-information.service.gov.uk
- [ ] **OpenAlex** — `mailto` polite pool (등록 불필요, 이메일만)
- [ ] **Semantic Scholar** — semanticscholar.org/product/api
- [ ] **Eurostat** — 무인증 (URL 직접)
- [ ] **e-Stat** (일본) — App ID
- [ ] **EDINET** (일본) — API key
- [ ] **World Bank** — 무인증
- [ ] **OECD** — 무인증
- [ ] **IMF** — 무인증
- [ ] **Crunchbase** — 무료 티어 + (옵션) Bright Data MCP
- [ ] **Reddit** — OAuth client (사용량 과금)
- [ ] **GitHub** — Personal Access Token

#### 1.3 MCP 서버 즉시 추가
- [ ] Semantic Scholar MCP
- [ ] SEC EDGAR MCP
- [ ] Bright Data Web MCP (5k 무료)
- [ ] BigIdeasDB Reddit MCP
- [ ] HN MCP
- [ ] Mem0 (출처 메타데이터 강제용)

#### 1.4 인용 표준 템플릿
- 모든 리서치 문서 머리에 "출처 표 (Tier × 권역)" 의무화
- 답변 작성 시 Tier 표시 자동화

### Phase 2 — 중기 (Week 2~4)
**목표**: 1차 데이터 + 자체 MCP

#### 2.1 인터뷰 SOP
- `.claude/templates/mom-test-interview-guide.md` 작성
- User Interviews / Respondent.io 계정 개설 + 첫 실험

#### 2.2 Fake Door 키트
- `.claude/templates/fake-door-landing/` (Carrd/Framer 템플릿 + Stripe 통합 + Plausible)
- Meta/Google/LinkedIn Ads 캠페인 구조 표준화

#### 2.3 자체 리서치 스크립트 (Python)
- `scripts/research/openalex_query.py`
- `scripts/research/sec_edgar_xbrl.py`
- `scripts/research/uspto_patent_trend.py`
- `scripts/research/crunchbase_funding.py`
- `scripts/research/triangulate.py` — 3개 소스 결과 일치도 자동 계산

#### 2.4 자체 MCP 서버 구축 (글로벌 우선 3개)
1. **OpenAlex MCP** — 학술 트렌드
2. **FRED MCP** — 거시 시계열
3. **EPO OPS MCP** — 글로벌 특허

### Phase 3 — 시스템화 (Month 2~3)
**목표**: 트라이앵귤레이션 자동화 + 5-게이트 대시보드

#### 3.1 트라이앵귤레이션 봇
- 입력: 가설 1줄
- 자동 실행: T2 (3-5 출처) + T3 (검색·트래픽·앱·리뷰·GitHub) + T4 (Tavily 발견) 병렬
- 출력: 트라이앵귤레이션 매트릭스 (출처×주장 일치도) + 신뢰도 점수

#### 3.2 5단 게이트 대시보드
- 가설 → Gate 1~5 진행 상태 시각화
- 각 게이트 임계값·증거 자동 검증
- 폐기/재구성 알림

#### 3.3 출처 메타데이터 강제
- Memory MCP 저장 시 Tier + geographic_scope + freshness_days 필수 필드

#### 3.4 정기 검증 루틴
- 매주: Crunchbase News·Exploding Topics·HN 트렌딩 모니터링
- 매월: 활성 가설의 5개 게이트 재평가 (데이터 freshness 갱신)
- 매분기: 도구·MCP·API 비용/성능 리뷰

---

## 10. 용도별 권장 워크플로우

### 10.1 트렌드 조사
```
1. T3 발견: Exploding Topics + Glimpse + GitHub Trending + HN 1주 (병렬)
2. T2 검증: OpenAlex 논문 추이 + USPTO PatentsView 출원 추이 + Crunchbase 라운드
3. T1 보강: Reddit 서브레딧 인기 글 정성 분석 → 해시태그·문구 추출
4. 트라이앵귤레이션 매트릭스 생성
5. Top 5 트렌드 → 각각 Tier 표시 + freshness + corroborations
```

### 10.2 정보 조사 (도메인 학습)
```
1. T4 광역: Tavily + Statista (발견)
2. T2 학술: OpenAlex + Semantic Scholar (TLDR로 핵심 논문 5~10개 우선 흡수)
3. T2 공시: SEC EDGAR로 도메인 상장 리더 5~10개 매출/세그먼트
4. T2 특허: EPO OPS + USPTO로 IP landscape
5. T3 인텐트: Ahrefs/SEMrush로 검색 키워드 클러스터
6. T3 커뮤니티: Reddit·HN 핵심 토론 5개
7. 도메인 노트 (Notion/Obsidian) — Tier 표시 의무
```

### 10.3 블루오션 조사·검증
**5단 게이트** (섹션 8) 그대로 적용. T1까지 도달하지 않은 "블루오션 후보"는 가설일 뿐임.

### 10.4 사실 검증
```
1. 주장 분리: "글로벌 X 시장 $50B" → 무엇을 의미? CAGR? TAM? Revenue?
2. T2 원전 추적: 2차 자료(Statista 등)에서 원전 출처 찾기
3. 메커니즘이 다른 3개 출처 비교:
   예: 시장 규모 → World Bank + IMF + 산업협회 + 공시 합산
4. 수치 차이 ≤ 30% → 신뢰
   30~100% → 정의 차이 의심, 분리 보고
   100%+ → 한쪽 폐기
```

---

## 11. 글로벌 도메인별 가이드

각 도메인은 **권역 무관 카테고리**로 정의. 특정 권역 진출 시에만 권역별 보조 출처 활용.

### 11.1 B2B SaaS (글로벌)
- **인텐트**: G2 + Capterra + TrustRadius (리뷰 → AI 인용)
- **시장 사이징**: BLS OEWS + Eurostat LFS (직무·임금) → 직무 × ARPU 곱
- **자본**: Crunchbase + PitchBook
- **트래픽**: Similarweb (경쟁사 도메인)
- **기술 침투**: BuiltWith + SimilarTech

### 11.2 D2C / 이커머스 (글로벌)
- **트렌드**: Glimpse + Exploding Topics
- **트래픽**: Similarweb + SEMrush
- **광고**: Meta Ad Library + TikTok Creative Center (무료 크리에이티브 분석)
- **자본**: Crunchbase
- **시장**: World Bank + 권역별 Census

### 11.3 AI / ML (글로벌)
- **연구**: OpenAlex + arXiv + Semantic Scholar (TLDR)
- **오픈소스**: HuggingFace 모델 다운로드 + GitHub stars + Papers with Code
- **자본**: Crunchbase (AI 부문 2025 megaround 비중 58%)
- **인재**: Levels.fyi + LinkedIn

### 11.4 Fintech (글로벌)
- **공시**: SEC EDGAR + Companies House + EDINET
- **거시**: FRED 금리 + ECB + BIS
- **규제**: SEC + FCA + ESMA + JFSA 공식 사이트
- **자본**: Crunchbase + PitchBook (핀테크는 Dealroom EU 강점)

### 11.5 HealthTech / Bio
- **연구**: PubMed + Semantic Scholar + ClinicalTrials.gov
- **규제**: FDA OpenFDA API + EMA + PMDA
- **공시**: SEC (10-K Risk Factors)
- **자본**: Crunchbase + CB Insights

### 11.6 EdTech
- **연구**: ERIC + OpenAlex 교육 분야
- **시장**: UNESCO Institute for Statistics + OECD Education
- **트렌드**: Glimpse 학습 키워드 + TikTok #EduTok
- **B2B**: G2 EdTech 카테고리

### 11.7 Climate / 지속가능성
- **데이터**: Our World in Data + IEA + IPCC + EU CDR
- **공시**: SEC Climate Disclosure + EU CSRD
- **자본**: Climate Tech VC (Sightline) + Dealroom Climate
- **특허**: EPO Y02 (climate change mitigation) 분류

### 11.8 DevTools / 개발자 시장
- **시그널**: GitHub Trending + OSS Insight + npm/PyPI 다운로드
- **여론**: HN + Reddit r/programming + Stack Exchange
- **설문**: Stack Overflow Developer Survey + State of JS
- **자본**: Crunchbase 카테고리 "Developer Tools"

### 11.9 Creator Economy / 미디어
- **트래픽**: Similarweb (YouTube/TikTok 외부 트래픽)
- **트렌드**: TikTok Creative Center + YouTube Trending API
- **광고**: Meta Ad Library
- **자본**: Crunchbase Creator economy

### 11.10 Mobility / 모빌리티
- **거시**: World Bank Transport + OECD ITF + 권역별 교통부
- **특허**: EPO Y02T (transportation) + USPTO PatentsView class 701
- **자본**: PitchBook Mobility
- **공시**: SEC (Tesla, Lucid, Rivian) + EDINET (Toyota, Honda)

---

## 12. 안티패턴 (절대 하지 말 것)

| 안티패턴 | 이유 |
|---|---|
| Tavily 결과만으로 "검증됨" 표시 | 같은 인덱스 재검색은 검증 아님 |
| Statista 인용 후 원전 미추적 | 2차 자료. 추정값 다수 |
| 인터뷰 5명 중 칭찬 5번 → 검증 | 칭찬은 무가치 (Mom Test) |
| Google Trends 상승만으로 시장 확인 | 후행 + 절대값 없음 |
| 미래 가정형 인터뷰 | "쓰실 거예요?" → 거짓 양성 |
| 자기가 보고 싶은 결과만 검색 | 확증 편향. 반증 시도 의무 |
| 1년 전 통계로 현재 시장 주장 | 시의성 무시 (`freshness_days` 추적) |
| Crunchbase 1건으로 트렌드 단정 | 단일 데이터점 |
| Reddit 인기 글 1건으로 페인 검증 | n=1 |
| **국가 1곳 데이터로 글로벌 주장** | 권역 일반화 오류 (이 v1.0의 결함!) |
| **영어권 데이터로 신흥시장 주장** | 권역별 행동 차이 무시 |
| "직관적으로 시장이 크다" | Tier 표시 없는 주장 |
| AI 모델이 G2 리뷰 인용한다는 것 모르고 SEO만 함 | 새로운 발견 채널 무시 |

---

## 13. 비용 구조 요약

### 13.1 무료 (적극 활용, 글로벌 영어권 + 국제기관)
- **공시·통계**: SEC EDGAR, FRED, BLS, US Census, BEA, Companies House, ONS, Stats Canada, ABS, Eurostat, e-Stat, EDINET, World Bank, OECD, IMF, BIS, ILOSTAT, WHO
- **특허**: USPTO PatentsView, EPO OPS, WIPO Patentscope, Lens.org
- **학술**: OpenAlex, Semantic Scholar, Crossref, arXiv, PubMed, CORE
- **검색·소셜**: Google Trends, TikTok Creative Center, YouTube Data API, HN Algolia, Product Hunt, GitHub
- **개발자**: OSS Insight, Stack Overflow Survey, GH Archive (BigQuery)
- **1차 도구 일부**: Tally, Calendly free, Carrd ($19/년)

### 13.2 저비용 ($50~$200/월)
- Glimpse $99 / Exploding Topics $39
- Brand24 $79 / Mentionlytics $49
- Maze $99 / Typeform $25
- Reddit API 사용량 (월 $10~$50)
- DetectZeStack $5
- X API Basic $100

### 13.3 중비용 ($200~$1,000/월)
- Ahrefs $129~$449
- SEMrush $139.95~$499.95
- Similarweb $199~$
- Crunchbase API $
- Statista $199
- Dovetail $199
- UserTesting (소규모)
- AppMagic / Mobile Action

### 13.4 엔터프라이즈 ($1,000+/월)
- Bloomberg Terminal $2,000+
- FactSet / PitchBook / CB Insights / AlphaSense
- Sensor Tower $25k~$40k/년
- Brandwatch / Talkwalker / Meltwater
- Gartner / IDC / IBISWorld
- TrustRadius for Vendors $30k/년

### 13.5 권장 시작 예산
- **$0/월**: Tier 1 도구 일부 (Tally/Calendly) + Tier 2 글로벌 무료 API 전부 + GitHub/HN/Product Hunt + Google Trends
- **$200/월**: + Glimpse + Exploding Topics + Carrd + 광고 $50 + Reddit API
- **$500/월**: + Ahrefs Lite ($129) + Maze + Typeform + Brand24 + 광고 $100
- **$1,500/월**: + Similarweb + Crunchbase API + Dovetail + 광고 $300

---

## 14. 핵심 원칙 (재확인)

1. **모든 사실 주장에는 Tier + 권역(geographic_scope) 표시**
2. **2차 자료(T4)는 발견용, 1·2차는 결정용**
3. **메커니즘이 다른 3개 출처로 트라이앵귤레이션**
4. **블루오션은 검색이 아니라 5단 게이트 실험으로 검증**
5. **반증 가능성** — 가설을 깨뜨릴 데이터를 의도적으로 찾기
6. **Mom Test** — 미래 가정 금지, 과거 행동만
7. **약속(시간/평판/돈)이 없으면 칭찬으로 분류**
8. **Tavily는 망원경, 천체물리학 전체가 아님**
9. **글로벌 영어권을 기본 권역으로**, 그 외는 시장 크기 가중
10. **권역 일반화 금지** — 1국 데이터로 글로벌 주장 금지

---

## 15. 다음 결정 항목 (사용자 합의 필요)

이 v2.0 설계서를 실행하려면:

- **A. Phase 1 우선순위**: 4개 액션 (규칙 개정 / 무료 API 발급 / MCP 추가 / 인용 템플릿) 중 무엇부터?
- **B. 권역 가중치 확정**: 영어권 60% + EU 15% + 일본·중국 15% + 인도·신흥 10% (기본 제안) — 그대로 / 조정?
- **C. 1차 데이터 인프라**: User Interviews vs Respondent.io vs 자체 모집(Reddit/Slack/LinkedIn) 중 우선?
- **D. 자동화 깊이**: 트라이앵귤레이션 봇 직접 구축 vs 매번 수동
- **E. 예산**: 권장 시작 예산 4단계 ($0 / $200 / $500 / $1,500) 중 어느 수준?
- **F. 자체 MCP 우선순위 확정**: OpenAlex / FRED / EPO OPS 3개부터 (제안) — 그대로 / 변경?
- **G. 한국 시장 활성화 조건**: 부록만으로 충분 / 한국 진출 가설 발생 시에만 / 항상 병행?

---

## 16. 부록 — 한국 시장 (압축본)

> **활성화 조건**: 한국 단독 가설 검증 또는 한국 진출 단계에 한해. 평소 글로벌 조사에서는 비활성.

### 16.1 한국 무료 OpenAPI

| 출처 | 데이터 | URL |
|---|---|---|
| **KOSIS** | 통계청 종합 | kosis.kr |
| **OpenDART** | 한국 상장사 공시 (XBRL) | opendart.fss.or.kr (일 10k 무료) |
| **KIPRIS Plus** | 한국·IP5·글로벌 특허 | plus.kipris.or.kr (월 1k 무료) |
| **한국은행 ECOS** | 거시·금리·환율 | ecos.bok.or.kr |
| **공공데이터포털** | 모든 부처 데이터 | data.go.kr |
| **Naver Developers** | DataLab 검색트렌드/쇼핑인사이트 | developers.naver.com |
| **빅카인즈** | 한국 언론 빅데이터 | bigkinds.or.kr |
| **MDIS** | 통계 마이크로데이터 | mdis.kostat.go.kr |
| **NTIS** | R&D 과제 | ntis.go.kr |
| **AT FIS** | 식품산업 통계 | atfis.or.kr |

### 16.2 한국 유료
- **썸트렌드** — 소셜 리스닝
- **블랙키위 / 판다랭크 / 아이템스카우트** — 키워드/쇼핑 SEO
- **신한카드 빅데이터** — 결제 기반 트렌드

### 16.3 활용 시나리오
- 한국 상장 경쟁사 매출 → OpenDART XBRL
- 한국 시장 검색 의도 → Naver DataLab (글로벌 Glimpse와 별도)
- 한국 진출 TAM → KOSIS 가계동향 + 인구 통계

---

## 17. 참고 자료 (조사 출처)

### 17.1 미국 정부 OpenAPI
- sec.gov/search-filings/edgar-application-programming-interfaces (SEC EDGAR)
- fred.stlouisfed.org/docs/api/fred (FRED)
- bls.gov/bls/api_features.htm (BLS)
- patentsview.org (USPTO PatentsView)

### 17.2 영연방·EU
- developer.company-information.service.gov.uk (Companies House)
- ec.europa.eu/eurostat/web/user-guides/data-browser/api-data-access (Eurostat SDMX)
- abs.gov.au/about/data-services/application-programming-interfaces-apis (ABS)
- statcan.gc.ca (Stats Canada)

### 17.3 일본·중국
- e-stat.go.jp/api/en (e-Stat)
- disclosure2.edinet-fsa.go.jp (EDINET)
- stats.gov.cn (NBS)

### 17.4 국제기관
- data.worldbank.org
- oecd.org/en/data/insights/data-explainers/2024/09/api.html (OECD SDMX)
- data.imf.org

### 17.5 학술 / 특허
- intuitionlabs.ai — Research Paper APIs 2026 (OpenAlex vs Semantic Scholar)
- arxiv.org/html/2301.10140 — Semantic Scholar Open Data Platform
- projectpq.ai/best-patent-search-apis-2025 (PatentsView/Lens/EPO OPS 비교)
- wipo-analytics.github.io/manual/databases.html

### 17.6 트렌드·트래픽·앱
- meetglimpse.com — Google Trends Alternatives 2026
- explodingtopics.com
- brightseotools.com / tekpon.com / ampifire.com — SEMrush vs Ahrefs vs Similarweb 2026
- strataigize.com — Sensor Tower / data.ai 분석

### 17.7 기술 스택
- prospeo.io — BuiltWith vs Wappalyzer 2026
- detectzestack.com — 비교
- revealera.com — 8 BuiltWith Alternatives 2025

### 17.8 자본·M&A
- news.crunchbase.com — Global Venture Funding 2025
- bouncewatch.com — Startup Database Comparison 2026 (Crunchbase vs Dealroom vs Tracxn vs PitchBook)
- fundediq.co — 12 Best Startup Funding Databases 2025

### 17.9 소셜·커뮤니티·리뷰
- hn.algolia.com/api (HN Search)
- partner.g2.com/developer (G2 API)
- drewtracy.com — G2/Capterra/TrustRadius as AI Training Data 2026
- redditcommentscraper.com — Reddit API Pricing 2026

### 17.10 MCP 서버 / 통합
- medium.datadriveninvestor.com — Top MCP Servers for Finance Data 2025
- medium.com/@rohitobrai11 — 32 MCP Servers 2025
- pulsemcp.com/servers/flothjl-edgar-sec
- github.com/PipedreamHQ/awesome-mcp-servers
- marketxls.com — 7 Best Financial Data MCP Servers 2026

### 17.11 검증 방법론
- ricklindquist.com — Mom Test by Rob Fitzpatrick
- sachinrekhi.com — Talking to Customers
- kromatic.com / learningloop.io / evelance.io — Fake Door Testing
- charisol.io — 7 Steps to Validate Before YC
- aktiasolutions.com — Blue Ocean + JTBD
- strategyn.com — Jobs to Be Done (Tony Ulwick)

### 17.12 1차 데이터 도구
- userinterviews.com / respondent.io / wynter.com (모집)
- maze.co / typeform.com / dovetail.com (분석)

### 17.13 개발자 시그널
- ossinsight.io
- survey.stackoverflow.co/2025
- github.com (REST/GraphQL/Trending)

---

**문서 버전**: v2.0 (2026-04-25, Global-First)
**전 버전**: v1.0 (Korea-biased) — `research-stack-design.ko-biased.bak.md`
**다음 갱신 트리거**: 사용자 결정사항 A~G 확정 시 / 또는 90일 경과 시 freshness 점검
