# 신뢰성 기반 리서치 환경 설계서

> **목적**: "더 정확하고 근거 있는 신뢰성 있는 출처로부터 트렌드 조사·정보 조사·블루오션 조사와 검증을 수행"하기 위한 데이터 소스 아키텍처와 운영 SOP.
> **작성일**: 2026-04-25
> **문서 위치**: `research/research-stack-design.md`
> **연관 규칙**: `.claude/rules/always-loaded/web-search.md` (개정 대상)

---

## 0. 요약 (TL;DR)

1. 모든 출처에 **Tier 1~4 위계**를 부여하고, 의사결정은 **Tier 1·2 증거** 위에서만 수행한다.
2. **Tavily는 "발견(Discovery)"에만** 사용한다. 검증·결정·블루오션 판단은 다른 계층 도구로 한다.
3. 한 사실 주장은 **메커니즘이 다른 3개 출처**로 트라이앵귤레이션한다 (예: 공시 + 학술 + 검색트렌드).
4. 블루오션은 "검색"이 아니라 **5단 게이트 실험**(검색량→특허→자본→인터뷰→Fake Door)으로 검증한다.
5. 1차 데이터(인터뷰·실험)는 어떤 2차 자료로도 대체 불가하므로, **Tier 1 수집 인프라**를 별도 구축한다.

---

## 1. 문제 정의: 왜 단일 도구(Tavily) 의존이 위험한가

### 1.1 인식론적 함정
- Tavily는 결국 **웹 검색 인덱스 기반의 LLM 친화 정제 도구**다.
- "Tavily가 인덱싱한 세계 = 우리의 세계"가 되는 순간, **무엇을 모르는지조차 모르는 상태**가 된다.
- "검색"과 "검증"은 다른 행위이다. 같은 인덱스에서 같은 키워드로 재검색하는 것은 **확증 편향만 증폭**시킨다.

### 1.2 도메인별 구조적 한계

| 영역 | Tavily 적합도 | 핵심 결함 |
|------|--------------|----------|
| 트렌드 조사 | ▲ 부분 적합 | 후행 지표(기사화된 시점). 실시간 SNS·검색량·커뮤니티 시그널 부재 |
| 정보 조사 | ● 발견에는 적합 | 2차 자료 위주. 원전 추적 불가, 정량 신뢰도 낮음 |
| 블루오션 조사 | ▽ 거의 부적합 | "검색에 잘 잡힌다 = 이미 누가 글을 썼다 = 블루오션 아닐 가능성"이라는 본질적 모순 |
| 검증 | × 위험 | 같은 인덱스 재검색은 "검증"이 아닌 "추가 검색". 반증 가능성 부재 |

### 1.3 누락되어 온 8개 데이터 계층
1. 공공/통계 (KOSIS, OECD, World Bank, FRED)
2. 학술/논문 (OpenAlex, Semantic Scholar, arXiv)
3. 재무/공시 (DART, SEC EDGAR, 야후 파이낸스)
4. 실시간 소셜 (X API, Reddit, Naver DataLab, TikTok)
5. 한국 커뮤니티 (네이버 카페·블로그, 도메인 갤러리)
6. 특허/상표 (KIPRIS, Patentscope, USPTO)
7. 시장조사 (Statista, Gartner, IDC, IBISWorld)
8. **1차 데이터 (인터뷰·설문·사전예약 실험)** ← 가장 치명적

이 8계층 중 7개를 보지 않고 의사결정을 해 왔다.

---

## 2. 핵심 모델: 출처 위계 4-Tier 아키텍처

### 2.1 위계 정의

```
[Tier 1] 1차 데이터 (직접 수집)
   ├ 신뢰도: ★★★★★
   ├ 거리: 0차 (현실 그 자체)
   └ 용도: 결정·검증
            ↑
[Tier 2] 공식/원전 정량 데이터
   ├ 신뢰도: ★★★★
   ├ 거리: 1차 (출처가 직접 발표)
   └ 용도: 시장 규모·경쟁 강도 측정
            ↑
[Tier 3] 실시간 행동 시그널
   ├ 신뢰도: ★★★
   ├ 거리: 2차 (집계된 행동 데이터)
   └ 용도: 트렌드 발견·예측·시점 판단
            ↑
[Tier 4] 2차 종합·큐레이션
   ├ 신뢰도: ★★
   ├ 거리: 3차 이상 (해석된 정보)
   └ 용도: 발견·맥락 파악·아이디어 트리거
```

### 2.2 작업 방향 원칙

- **발견(Discovery)**: Tier 4 → Tier 3 (위에서 아래로)
- **검증(Validation)**: Tier 3 → Tier 2 → Tier 1 (아래로 내려갈수록 신뢰도↑)
- **결정(Decision)**: Tier 1·2 증거가 모이지 않으면 절대 확정하지 않음
- **반증(Falsification)**: 가설을 깨뜨릴 수 있는 데이터를 의도적으로 찾기

### 2.3 Tier 메타데이터 스키마 (Memory MCP / 문서 인용 표준)

```json
{
  "claim": "한국 노인 가전 시장 규모 2025년 1.2조원",
  "tier": 2,
  "source_name": "KOSIS - 가구 소비지출 통계",
  "source_url": "https://kosis.kr/...",
  "retrieved_at": "2026-04-25",
  "data_period": "2024",
  "methodology": "표본조사 (n=8,000가구)",
  "independent_corroborations": [
    {"tier": 2, "source": "삼성카드 빅데이터 연구소"},
    {"tier": 4, "source": "Statista 2025 보고서"}
  ],
  "confidence": "high",
  "contradictions": []
}
```

**필수 필드**: `tier`, `source_url`, `retrieved_at`, `independent_corroborations`
**의사결정 컷오프**: `tier ≤ 2 AND independent_corroborations.length ≥ 2` 일 때만 "검증됨"

### 2.4 인용 표기 표준

문서/답변에 사실 주장을 쓸 때 반드시 Tier 표시:

```
✓ 한국 65세 이상 인구는 1,034만 명 [T2: KOSIS 2024]
✓ "AI 가전" 검색량은 전년 대비 +180% [T3: Naver DataLab]
✓ 인터뷰 5명 중 4명이 "음성 조작이 핵심" 응답 [T1: 사용자 인터뷰 2026-04]
✗ 시장이 빠르게 성장 중 (Tier 표시 없음 — 사용 금지)
```

---

## 3. Tier 1 — 1차 데이터: 가장 부족한 영역

### 3.1 이론적 배경: Mom Test (Rob Fitzpatrick)

> "당신의 어머니조차 거짓말할 수 없을 정도의 좋은 질문을 던지는 것이 인터뷰어의 책임이다."

**3대 원칙**:
1. **그들의 삶을 묻고, 당신의 아이디어를 말하지 마라** — "이 제품 어때요?"는 칭찬을 유도함
2. **미래 가정이 아니라 과거 사실을 물어라** — "쓸 거예요?" ✗ / "마지막으로 그 문제 겪은 게 언제예요?" ✓
3. **말은 적게, 듣기를 많이 하라** — 인터뷰어가 말할수록 응답자를 편향시킴

### 3.2 시그널 위계 (어떤 응답이 진짜인가)

| 응답 유형 | 가치 | 예시 |
|----------|------|------|
| 칭찬 | 0 (무가치) | "좋은 아이디어네요!" |
| 약한 시그널 | 1 | "출시되면 알려주세요" |
| 시간 약속 | 3 | "베타 테스터로 참여할게요" |
| 평판 약속 | 5 | "팀에 공유해도 될까요? 자료 주세요" |
| **돈 약속** | **10** | "선결제할게요" / "파일럿 시작합시다" |

**원칙**: 시간/평판/돈 약속이 없으면 모두 **칭찬**으로 분류한다.

### 3.3 표준 인터뷰 가이드 (5가지 핵심 질문)

```
1. 그 문제를 마지막으로 겪은 게 언제였나요?
   → 빈도와 최근성 측정. "1년 전"이면 우선순위 낮음.

2. 그때 어떻게 해결하셨어요?
   → 현재 솔루션과 대체재 파악. "그냥 참았어요" = 페인이 약함.

3. 그 해결책에 시간/돈이 얼마나 들어갔나요?
   → 가치 정량화. 시간·돈을 안 썼다 = 페인이 약함.

4. 어떤 점이 가장 답답했나요?
   → 페인의 구체적 형태. "다 짜증나요"는 무가치.

5. 그 문제를 해결하려고 검색하거나 시도해본 게 있나요?
   → 능동적 탐색 행동 = 진짜 페인의 결정적 시그널.
```

### 3.4 1차 데이터 수집 도구 스택

| 단계 | 도구 | 가격 | 비고 |
|------|------|------|------|
| **패널 모집** | User Interviews | $45/세션~ | 글로벌 B2B/B2C |
|  | 오픈서베이 (한국) | 건당 | 한국 시장 강점 |
|  | 디스크라이브 (한국) | 건당 | 모바일 설문 |
|  | Discord/Slack 자체 모집 | 무료 | 도메인 커뮤니티 |
| **모더레이션** | Maze | 무료~$99/월 | AI 모더레이터, 프로토타입 테스트 |
|  | UserTesting | 엔터프라이즈 | 비조정 + 패널 통합 |
|  | Userlytics | $69/세션~ | 비조정 영상 |
| **설문** | Typeform | $25/월~ | 펀넬 스타일 |
|  | Tally | 무료 | 가성비 |
|  | Google Forms | 무료 | 빠른 검증 |
| **분석** | Dovetail | $99/월~ | 인터뷰 분석, AI 테마 추출 |
|  | Notably | 사용량 기반 | 경량 대안 |
|  | Marvin | 무료 플랜 | 경량 |
| **사전예약/Fake Door** | Carrd | $19/년 | 단일 페이지 |
|  | Unbounce | $99/월~ | 본격 LP, A/B |
|  | Framer | $5/월~ | 디자인 친화 |
|  | Tally + 도메인 | $0~ | 최저가 검증 |

### 3.5 Fake Door 테스트 SOP

**목표**: 가설의 수요를 광고 클릭률로 측정

**절차**:
1. 가설 명문화: "[타깃]은 [문제]를 [솔루션]으로 해결하길 원한다"
2. 랜딩페이지 제작 (헤드라인 / 설명 / 가격 / CTA)
3. CTA 클릭 시 → "베타 신청" 폼 (이메일 + 선택적 $5 환불 가능 결제)
4. Meta/Google 광고 $50~$100, 타깃 정확히 설정
5. 측정 지표:
   - 광고 CTR (낮으면 메시지 문제)
   - LP 전환율 (방문 → CTA 클릭)
   - 폼 작성률 (CTA → 이메일)
   - 결제 시도율 (이메일 → 결제)

**의사결정 임계값**:

| 결제 시도율 | 판정 | 다음 단계 |
|------------|------|----------|
| < 1% | 폐기 | 가설 재구성 |
| 1~3% | 약함 | 메시지/타깃 재실험 |
| 3~10% | 검증 | MVP 빌드 진입 |
| > 10% | 강함 | 즉시 빌드 + 사전예약 모집 |

**주의사항**:
- "베타 알림 신청"만 받는 것은 약한 시그널 (이메일은 무료니까)
- **돈을 받으려는 시도** (환불 가능 $5)가 진짜 검증
- CTA 버튼을 일반보다 눈에 띄게 만들면 결과 왜곡

---

## 4. Tier 2 — 공식 정량 데이터

### 4.1 한국 시장 (모두 무료 OpenAPI)

#### 4.1.1 거시·인구·산업: KOSIS
- **URL**: https://kosis.kr
- **데이터**: 인구·고용·물가·산업·국제·북한 통계
- **API**: REST, JSON, 일 호출 제한 있음
- **발급**: 회원가입 → 활용신청 → API Key
- **활용 예**: TAM 산정 (인구 × 1인당 지출), 시장 성장률
- **부속**: MDIS (mdis.kostat.go.kr) — 마이크로데이터 (가구·사업체 원자료)

#### 4.1.2 거시 경제·금융: 한국은행 ECOS
- **URL**: ecos.bok.or.kr
- **데이터**: 금리·환율·통화·국제수지·물가
- **API**: REST, JSON/XML
- **활용 예**: 금리 사이클이 시장에 미치는 영향 분석

#### 4.1.3 상장사 공시: OpenDART
- **URL**: opendart.fss.or.kr
- **데이터**: 사업보고서·재무제표(XBRL)·지분공시·주요사항보고서
- **한도**: 일 10,000건 무료
- **활용 예**:
  - 경쟁사 매출 추이 → 시장 점유율 추정
  - 신생 상장사 공시 → 트렌드 자본 흐름
  - XBRL 파싱 → 재무비율 자동 계산

#### 4.1.4 특허·상표: KIPRIS Plus
- **URL**: plus.kipris.or.kr
- **데이터**: 특허·실용·디자인·상표 (국내 + IP5 + 글로벌)
- **한도**: 월 1,000건 무료, 비영리 50% 할인
- **API 종류**: 50종 (공보·행정·부가·AI 학습 데이터)
- **활용 예**:
  - 출원 추이 → 기술 성숙도, 경쟁 진입 강도
  - 출원인 분석 → 시장 플레이어 매핑
  - 청구항 분석 → 차별화 포인트 발견

#### 4.1.5 무역: KITA
- **URL**: kita.net
- **데이터**: 수출입·무역 통계·해외 시장 정보
- **활용 예**: 수출 가능성, 글로벌 진출 사전 조사

#### 4.1.6 정부 데이터 종합: 공공데이터포털
- **URL**: data.go.kr
- **데이터**: 모든 부처 공공데이터
- **API**: 수만 종의 데이터셋, REST/SOAP

#### 4.1.7 도메인 특화
- **NTIS**: 국가 R&D 과제·성과
- **AT FIS**: 식품산업 통계
- **K-ICT 빅데이터센터**: 분야별 빅데이터셋
- **국토교통부 부동산**: 실거래가
- **건강보험심사평가원**: 의료 통계

### 4.2 글로벌

#### 4.2.1 미국 공시·통계
- **SEC EDGAR API**: 10-K, 10-Q, 8-K (공시 검색·다운로드 무료)
- **US Census Bureau**: 인구·사업체 분포
- **Bureau of Labor Statistics (BLS)**: 직무·고용
- **FRED (St. Louis Fed)**: 거시 시계열 100,000+

#### 4.2.2 학술 (대규모 무료 API)

| API | 규모 | 인증 | 라이선스 |
|-----|------|------|---------|
| **OpenAlex** | 250M 논문 | 불필요 | CC0 (완전 개방) |
| **Semantic Scholar** | 200M 논문 + AI 임베딩 + TLDR | 무료 키 (선택) | 개방 |
| **arXiv** | 2M 프리프린트 | 불필요 | CC |
| **PubMed/PMC** | 7.5M 의학 논문 | 무료 | 개방 |
| **Crossref** | 메타데이터 + 인용 | 불필요 | 개방 |
| **CORE** | 207M 오픈액세스 | 무료 | 개방 |

**활용**:
- 기술 성숙도 곡선 (논문 수 추이)
- 경쟁 연구 그룹 매핑 (저자 협업 네트워크)
- 인용 그래프 (영향력 측정)

#### 4.2.3 국제 기관
- **World Bank Open Data**: 글로벌 거시
- **OECD.Stat**: 선진국 비교
- **UN Comtrade / ITC Trade Map**: 무역 흐름
- **IMF Data**: 재정·금융

#### 4.2.4 자본·자금 흐름 (스타트업/M&A)
- **Crunchbase API**: 600+ 엔드포인트, 자금 라운드, 예측 (Funding/Exit Predictions, 1.5M+ 회사 커버), **유료**
- **PitchBook**: 사모/벤처, MCP 서버 제공, **유료**
- **CB Insights**: 시장 맵, 트렌드 보고서, **유료**
- **DART**: 한국 상장사 (무료, 위 4.1.3)
- **공정거래위원회 기업집단포털**: 한국 대기업 구조

### 4.3 활용 워크플로우 (시장 사이징 예시)

**가설**: "한국 30~40대 1인가구 대상 반려식물 구독 서비스"

```
[T2 단계]
1. KOSIS: 30~40대 1인가구 수 → 약 300만 가구 (2024)
2. KOSIS 가계동향: 1인가구 월평균 취미·여가비 → 8.5만원
3. KOSIS 마이크로데이터: 식물 구매 경험 가구 비율 → 추정 12%
4. 네이버 데이터랩 쇼핑인사이트: "반려식물" 카테고리 클릭 추이 → 24개월 +160%
5. KIPRIS: "스마트 화분" 특허 출원 추이 → 2020년 12건 → 2024년 87건 (×7)
6. DART: 식물 관련 상장사 (그린플러스 등) 매출 추이
7. Crunchbase: 글로벌 plant subscription 자금 → Bloomscape Series B $15M

[TAM 추정]
300만 × 12% × 12개월 × 평균 ARPU 25,000원 = 약 1,080억원/년 (TAM)
→ SAM: 서울/수도권 50% = 540억원
→ SOM (3년차 점유율 1%): 5.4억원

[검증 신호]
- 검색량 +160% (T3)
- 특허 ×7배 (T2)
- 글로벌 자금 유입 (T2)
→ 발견 단계 통과. 다음은 Tier 1 (인터뷰·Fake Door)
```

---

## 5. Tier 3 — 실시간 행동 시그널

### 5.1 검색 트렌드

#### 5.1.1 한국
- **Naver DataLab** (datalab.naver.com)
  - 기능: 통합검색 트렌드 + 쇼핑인사이트 (카테고리별 클릭) + 지역통계 + 댓글통계
  - **API**: Naver Developers — 통합검색어 트렌드 / 쇼핑인사이트 (무료)
  - 한계: **상대값만 제공** (절대 검색량 없음)
  - 가치: 한국 시장 의도(intent) 데이터의 단일 최강 출처

#### 5.1.2 글로벌
- **Google Trends**: 무료, 2004~, 상대값
- **Glimpse** (meetglimpse.com): Google Trends + 절대 검색량 + 12개월 예측 (87% 정확도) + 채널별 분포, $99/월
- **Exploding Topics**: 6~24개월 선행 신호 (Reddit/포럼/팟캐스트 종합), $39/월 (연간)
- **Answer Socrates**: 무료~$49/월, 질문 기반 키워드
- **SparkToro**: 잠재고객이 모이는 채널 매핑

#### 5.1.3 쇼핑/SEO 키워드 (한국)
- **블랙키위**: 네이버·구글 키워드 검색량, 발행량, 연관어
- **판다랭크**: 셀러용 시장 분석
- **아이템스카우트**: 네이버 쇼핑 카테고리 분석

### 5.2 소셜 시그널

#### 5.2.1 한국
- **빅카인즈** (bigkinds.or.kr) — 한국언론진흥재단
  - 기능: 언론기사 빅데이터, 키워드 관계망, 인용문 검색
  - 가격: 무료
  - 가치: 공신력 있는 언론 보도 분석에 유일

- **썸트렌드** (some.co.kr)
  - 채널: 블로그·인스타·트위터·뉴스·커뮤니티
  - 기능: 언급량·연관어·감성분석·커뮤니티 분석
  - 가격: 무료 (1주~3개월 제한) / 유료 STANDARD
  - **API**: 데이터 플러스 (시스템 연동)

- **신한카드 빅데이터 연구소** — 카드 결제 기반 트렌드
- **네이버 데이터랩 댓글통계** — 뉴스 댓글 감성

#### 5.2.2 글로벌
- **TikTok Creative Center**: 무료, 실시간 해시태그·사운드, Z세대 선행 지표
- **Reddit**:
  - 2023년 API 유료화 → $0.24/1k req
  - Pushshift 접근 차단
  - **대안**: Pullpush.io (불안정), Reddscan, BigIdeasDB MCP, 자체 스크래퍼
- **X (Twitter)**: API 유료, Basic $100/월
- **YouTube Data API**: 무료, 일 10k req

#### 5.2.3 엔터프라이즈 소셜 리스닝
| 도구 | 강점 | 가격 |
|------|------|------|
| Brandwatch | 모든 플랫폼, 고급 AI | 엔터프라이즈 |
| Talkwalker | 영상/이미지 인식, 위기 감지 | $9k+/년 |
| Meltwater | PR/언론 강점, 히스토리컬 | 엔터프라이즈 |
| Sprinklr | AI+, 통합 CX | $299+/월 |
| Brand24 | SMB 친화 | $24~$399/월 |
| Mentionlytics | 가성비 | $49~$399/월 |
| Awario | 스타트업 친화 | $49~$399/월 |

---

## 6. Tier 4 — 종합·큐레이션 (현재 100% 의존 중)

### 6.1 도구 목록
- **Tavily MCP** — LLM 친화 정제 검색 (현재 사용)
- **Statista** — 시장 통계 ($39~$199/월)
- **Gartner / IDC / Forrester** — 분석가 보고서 (수천~수만 달러)
- **IBISWorld** — 산업 보고서
- **AlphaSense** — AI 기반 트랜스크립트/리서치 검색 (MCP 지원)
- **Bloomberg Terminal** — 금융 데이터 (월 $2,000+)
- **FactSet** — 펀더멘털, MCP 서버 제공 (85k+ 사용자)
- **TrendWatching** — 장기 소비자 트렌드
- **Trend Hunter** — 큐레이션 혁신 사례

### 6.2 사용 원칙
- **발견(Discovery)·맥락(Context) 단계에서만**
- 정량 주장은 절대 Tier 4 단독으로 인용 금지 → Tier 2 원전 추적
- 시간 절약용으로만 사용, 의사결정의 근거로는 사용 불가

---

## 7. MCP 서버 통합 (Claude Code 환경)

### 7.1 현재 설치 권장 MCP 서버

| MCP 서버 | 데이터 | 가격 | 우선순위 |
|---------|--------|------|--------|
| **Semantic Scholar MCP** | 200M 학술 논문 + TLDR | 무료 | ★★★ |
| **Bright Data Web MCP** | 차단 우회 웹 (Crunchbase, LinkedIn 등) | 5k req 무료/월 | ★★★ |
| **BigIdeasDB Reddit MCP** | 149개 서브레딧 페인포인트 | 사용량 | ★★★ |
| **PatSnap MCP** | 200M 특허 + R&D 워크플로우 | 엔터프라이즈 | ★★ |
| **Financial Modeling Prep MCP** | 주가·재무 무료 API | 무료 티어 | ★★ |
| **PitchBook MCP** | 사모/벤처 자연어 쿼리 | 엔터프라이즈 | ★ |
| **FactSet MCP** | 기업 펀더멘털 | 엔터프라이즈 | ★ |
| **Crunchbase MCP** (Bright Data) | 자금/M&A | 사용량 | ★★ |
| **Context7** (이미 설치됨) | 라이브러리 문서 | 무료 | — |

### 7.2 자체 MCP 서버 구축 권장 항목

내부에서 직접 빌드할 가치가 있는 MCP:

1. **KOSIS MCP** — 한국 통계청 API 래퍼
2. **OpenDART MCP** — 한국 공시 API 래퍼
3. **KIPRIS MCP** — 한국 특허 API 래퍼
4. **Naver DataLab MCP** — 검색 트렌드 API 래퍼
5. **빅카인즈 MCP** — 한국 언론 분석
6. **OpenAlex MCP** — 학술 검색 (무료, 인증 불필요)

각 MCP는 50~200줄 수준의 Python/TypeScript MCP SDK 구현으로 충분하다 (`mcp-builder` 스킬 활용).

### 7.3 설치 위치

`.claude/settings.json` 또는 사용자 레벨 `~/.claude/settings.json`의 `mcpServers` 섹션에 추가.

---

## 8. 5단 게이트 블루오션 검증 시스템

블루오션을 "검색"이 아니라 **순차 게이트 통과 여부**로 판정한다.

### Gate 1: 의도 시그널 (Tier 3) — "사람들이 찾고 있는가"
- **체크**: Naver DataLab + Glimpse / Exploding Topics
- **임계값**:
  - 12개월 검색량 +50% 이상
  - 절대 검색량 월 1,000회 이상 (롱테일 가능)
- **통과**: 가설 살아있음 → Gate 2로

### Gate 2: 경쟁/기술 시그널 (Tier 2) — "누가 들어오고 있는가"
- **체크**: KIPRIS / Patentscope (특허 출원 추이) + Crunchbase (자금 라운드)
- **임계값**:
  - 특허 출원 3년간 ×2 이상
  - 글로벌 자금 라운드 1건 이상 ($1M+)
- **해석**:
  - 출원 폭증 + 자금 + 검색량 → "후기 블루오션 / 초기 레드오션"
  - 출원 미미 + 검색량 증가 → 진짜 블루오션 가능성
- **통과**: 다음 Gate로

### Gate 3: 자본/시장 사이징 (Tier 2) — "시장이 충분히 큰가"
- **체크**: KOSIS + DART + 글로벌 시장 보고서 (Tier 4 sanity check)
- **계산**: TAM/SAM/SOM 정량
- **임계값**: SOM(3년차) ≥ 비즈니스 최소 매출 목표
- **통과**: 경제성 통과

### Gate 4: 1차 정성 검증 (Tier 1) — "진짜 페인인가"
- **체크**: Mom Test 인터뷰 5명+
- **임계값**:
  - 5명 중 4명 이상이 "최근 30일 내 그 문제 겪었다" 응답
  - 5명 중 3명 이상이 현재 어떤 식으로든 (불완전하게) 해결 시도 중
  - 1명 이상이 시간/평판/돈 약속
- **통과**: 페인 실재 확인

### Gate 5: 1차 정량 검증 (Tier 1) — "지갑이 열리는가"
- **체크**: Fake Door 랜딩 + 광고 $50~$100
- **임계값**:
  - 광고 → LP CTR ≥ 2%
  - LP → 결제 시도율 ≥ 3%
  - 사전예약 결제 ≥ 5건 (또는 환불 가능 결제)
- **통과**: **검증 완료 — MVP 빌드 진입**

### 게이트 통과 표 (예시)

| 가설 | G1 | G2 | G3 | G4 | G5 | 판정 |
|------|----|----|----|----|----|------|
| AI 음성 일정 관리 (시니어) | ✓ | ✓ | ✓ | ✓ | 진행중 | 빌드 진입 직전 |
| NFT 기반 멤버십 | ✓ | ✓ | ✗ | — | — | G3에서 폐기 |
| 반려식물 IoT | ✓ | ▲ | ✓ | ✗ | — | G4에서 폐기 |

**원칙**:
- 게이트는 **순차** 진행 (앞 단계 미통과 시 다음 진행 금지)
- 어느 게이트라도 실패하면 **즉시 폐기 또는 가설 재구성**
- "거의 통과"는 통과가 아니다

---

## 9. 환경 개선 로드맵

### Phase 1 — 즉시 적용 (Week 1)
**목표: Tier 위계 강제 + 무료 인프라 확보**

#### 1.1 규칙 개정: `.claude/rules/always-loaded/web-search.md`
다음 내용 추가:
- 모든 정량 주장은 Tier 2 출처 1개 이상 필수
- 의사결정 근거는 메커니즘이 다른 3개 출처 트라이앵귤레이션
- Tavily 결과는 "발견 단계"로만 사용, 의사결정 근거로 사용 금지
- 인용 시 Tier 표시 의무화 `[T1: ...]`, `[T2: ...]` 등
- Memory MCP 저장 시 Tier 메타데이터 함께 저장

#### 1.2 무료 API 키 발급 (체크리스트)

- [ ] KOSIS — kosis.kr 활용신청
- [ ] OpenDART — opendart.fss.or.kr 인증키 신청
- [ ] KIPRIS Plus — plus.kipris.or.kr 회원가입 + 서비스 신청
- [ ] Naver Developers — DataLab 검색트렌드/쇼핑인사이트 API
- [ ] 한국은행 ECOS — 인증키 신청
- [ ] 공공데이터포털 (data.go.kr) — 활용신청
- [ ] Semantic Scholar — 인증키 (선택, 무료)
- [ ] SEC EDGAR — User-Agent 등록 (이메일)
- [ ] OpenAlex — `mailto` 파라미터 (polite pool)

#### 1.3 MCP 서버 즉시 추가
- [ ] Semantic Scholar MCP
- [ ] Bright Data Web MCP (무료 5k req)
- [ ] (선택) BigIdeasDB Reddit MCP

#### 1.4 인용 표준 템플릿 작성
- 모든 리서치 문서 머리에 "출처 표 (Tier별)" 섹션 의무화
- 답변 작성 시 Tier 표시 자동화

---

### Phase 2 — 중기 (Week 2~4)
**목표: 1차 데이터 수집 워크플로우 구축**

#### 2.1 인터뷰 SOP 문서화
- `.claude/templates/mom-test-interview-guide.md` 작성
- 5가지 핵심 질문 + 시그널 분류 체크리스트
- 인터뷰 노트 템플릿 (Dovetail/Notably 호환 형식)

#### 2.2 Fake Door 검증 키트
- LP 템플릿 (Carrd/Tally 기반) 3종
- 광고 카피 템플릿 (Meta/Google)
- 측정 대시보드 (Google Analytics + Tally + Stripe Test)
- 결제 시도 임계값 자동 알림

#### 2.3 자체 리서치 스크립트 (Python)
- `scripts/research/dart_filings.py` — DART 공시 자동 수집·요약
- `scripts/research/kipris_trends.py` — KIPRIS 출원 추이 분석
- `scripts/research/openalex_citations.py` — 학술 인용 그래프
- `scripts/research/naver_datalab.py` — 검색 트렌드 추출
- `scripts/research/kosis_sizing.py` — 시장 사이징 자동화

#### 2.4 자체 MCP 서버 구축 (선순위 3개)
1. **KOSIS MCP** — 시장 사이징 빈도 1위
2. **OpenDART MCP** — 경쟁사 분석 빈도 1위
3. **Naver DataLab MCP** — 트렌드 발견 빈도 1위

---

### Phase 3 — 시스템화 (Month 2~3)
**목표: 트라이앵귤레이션 자동화 + 5단 게이트 운영**

#### 3.1 트라이앵귤레이션 봇
- 입력: 시장 가설 (자연어)
- 자동 수행:
  - KOSIS + DART + KIPRIS + Naver DataLab + OpenAlex 병렬 조회
  - 각 출처에서 핵심 지표 추출
  - 일치/불일치 자동 표시
  - Tier 메타데이터 부여한 리포트 생성

#### 3.2 5단 게이트 자동화 대시보드
- 가설별 Gate 1~5 통과 현황 트래킹
- 각 Gate 임계값 미달 시 자동 알림
- 가설 폐기/진행 결정 기록

#### 3.3 Memory MCP 출처 메타데이터 강제
- 저장 시 `tier`, `source_url`, `retrieved_at` 필드 검증
- `independent_corroborations` 미충족 항목은 "verified_at" 부여 금지

#### 3.4 정기 검증 루틴
- 주 1회 `.learnings/` 리뷰 (기존 규칙)
- 월 1회 자체 리서치 출처 헬스체크 (API 변경, 가격 변경)
- 분기 1회 신규 데이터 소스/MCP 서버 스캔

---

## 10. 용도별 권장 워크플로우

### 10.1 트렌드 조사
```
1. [T3] Naver DataLab + Google Trends → 검색량 변화율
2. [T3] Glimpse / Exploding Topics → 12~24개월 예측
3. [T3] TikTok Creative Center → Z세대 선행 지표
4. [T3] 빅카인즈 → 언론 보도 추이
5. [T3] 썸트렌드 → SNS 감성·연관어
6. [T2] KIPRIS → 특허 출원 추이로 검증 (실체 vs 거품 구분)
7. [T2] DART/Crunchbase → 자본 흐름 확인
8. → 트라이앵귤레이션 리포트
```

### 10.2 정보 조사 (도메인 학습)
```
1. [T4] Tavily → 발견 (입문)
2. [T2] OpenAlex / Semantic Scholar → 학술 원전
3. [T2] 도메인 정부 통계 → 정량 베이스라인
4. [T1] 도메인 전문가 인터뷰 1~2명 → 암묵지 습득
5. → 도메인 노트 작성 (Tier 표시)
```

### 10.3 블루오션 조사·검증
```
[발견]
1. [T3] Exploding Topics → 6~24개월 선행 트렌드
2. [T3] TikTok Creative Center → 미메인스트림 시그널
3. [T3] BigIdeasDB Reddit MCP → 페인포인트 발굴

[가설 정제]
4. [T4] Tavily → 기존 솔루션 매핑
5. [T2] KIPRIS / Patentscope → 특허 공백 영역

[5단 게이트 진입]
6. Gate 1~5 순차 통과
```

### 10.4 사실 검증 (특정 주장 검증)
```
1. 주장의 출처 추적 → Tier 4 → Tier 2 → Tier 1로 거슬러 올라감
2. 원전 (논문/공시/통계 원자료) 직접 확인
3. 메커니즘이 다른 2개 독립 출처 추가 확인
4. 모순 발견 시 → 모순 자체를 기록
5. 최종 Tier + 신뢰도 판정
```

---

## 11. 한국 시장 도메인별 가이드 (부록)

### 11.1 B2C 일반
- KOSIS 가계동향 + Naver DataLab 쇼핑인사이트 + 썸트렌드

### 11.2 시니어/실버
- KOSIS 고령자통계 + 건강보험심사평가원 + 보건복지부 통계

### 11.3 식품/F&B
- AT FIS (식품산업통계) + 농촌진흥청 + 농수산식품유통공사

### 11.4 부동산/공간
- 국토교통부 실거래가 + 한국부동산원 + 통계청 건축통계

### 11.5 의료/헬스케어
- 건강보험공단 + 심평원 + 식약처 + KIPRIS (의료기기 특허)

### 11.6 제조/산업
- KOSIS 광공업 + 한국산업기술진흥원 + 중소벤처기업부

### 11.7 콘텐츠/미디어
- 한국콘텐츠진흥원 + 영진위 + KCC + 빅카인즈

### 11.8 핀테크
- DART + 한국은행 ECOS + 금융감독원 + 한국핀테크지원센터

### 11.9 교육/에듀테크
- 교육부 통계 + KEDI + 한국교육학술정보원

### 11.10 모빌리티
- 국토부 + 한국교통연구원 + 자동차산업협회

---

## 12. 안티패턴 (절대 하지 말 것)

| 안티패턴 | 이유 |
|---------|------|
| Tavily 결과만으로 "검증됨" 표시 | 같은 인덱스 재검색은 검증 아님 |
| Statista 인용 후 원전 미추적 | 2차 자료. 종종 추정값 |
| 인터뷰 5명 중 "좋아요" 5번 → 검증 | 칭찬은 무가치 |
| Google Trends 상승만으로 시장 확인 | 후행 + 절대값 없음 |
| 미래 가정형 인터뷰 질문 ("쓰실 거예요?") | Mom Test 위반 |
| 자기가 보고 싶은 결과만 검색 | 확증 편향. 반증 시도 의무 |
| 1년 전 통계로 현재 시장 주장 | 데이터 시의성 무시 |
| Crunchbase 자금 라운드 1건으로 트렌드 단정 | 단일 데이터점 |
| Reddit 인기 글 1건으로 페인 검증 | n=1 |
| "직관적으로 시장이 크다" | Tier 표시 없는 주장 |

---

## 13. 비용 구조 요약

### 13.1 무료 (적극 활용)
- 한국: KOSIS, OpenDART, KIPRIS Plus(월 1k), 한국은행 ECOS, Naver DataLab, 빅카인즈, 공공데이터포털
- 글로벌: SEC EDGAR, OpenAlex, Semantic Scholar, arXiv, World Bank, FRED, Google Trends, TikTok Creative Center
- 1차 도구: Tally, Google Forms, Carrd ($19/년)

### 13.2 저비용 ($50~$200/월)
- Glimpse $99
- Exploding Topics $39
- Brand24 $79
- Maze $99
- Typeform $25
- 한국 썸트렌드 STANDARD

### 13.3 중비용 ($200~$1,000/월)
- Crunchbase API
- Statista
- AlphaSense
- Dovetail
- UserTesting

### 13.4 엔터프라이즈 ($1,000+/월)
- Bloomberg, FactSet, PitchBook, CB Insights
- Brandwatch, Talkwalker, Meltwater
- Gartner, IDC, IBISWorld

### 13.5 권장 시작 예산
- **무료**: $0/월 (Tier 1 도구 일부 + Tier 2 한국 무료 API 전부)
- **최소**: $200/월 (Glimpse + Exploding Topics + Carrd + 광고 $50)
- **표준**: $500/월 (위 + Maze + Typeform + Brand24)
- **본격**: $1,500/월 (위 + Crunchbase API + Dovetail + 광고 예산 확대)

---

## 14. 핵심 원칙 (재확인)

1. **모든 사실 주장에는 Tier 표시**
2. **2차 자료(Tier 4)는 발견용, 1·2차는 결정용**
3. **메커니즘이 다른 3개 출처로 트라이앵귤레이션**
4. **블루오션은 검색이 아니라 5단 게이트 실험으로 검증**
5. **반증 가능성** — 가설을 깨뜨릴 데이터를 의도적으로 찾기
6. **Mom Test** — 미래 가정 금지, 과거 행동만 묻기
7. **약속(시간/평판/돈)이 없으면 칭찬으로 분류**
8. **Tavily는 망원경, 천체물리학 전체가 아님**

---

## 15. 다음 결정 항목 (사용자 합의 필요)

이 설계서를 실행하려면 다음을 정해야 함:

- **A. Phase 1 우선순위**: 6개 액션 중 무엇부터?
- **B. 도메인 특화**: 우리 주력 시장 (한국 B2C? B2B SaaS? 글로벌?)에 따른 Tier 2 우선순위
- **C. 1차 데이터 인프라**: User Interviews vs 오픈서베이 vs 자체 모집 중 선택
- **D. 자동화 깊이**: 트라이앵귤레이션 봇 직접 구축 vs 매번 수동 운영
- **E. 예산**: 권장 시작 예산 4단계 중 어느 수준?
- **F. 자체 MCP 구축 여부**: KOSIS/OpenDART/KIPRIS MCP 직접 빌드?

---

## 16. 참고 자료 (조사 출처)

### 출처 1: 시장 사이징 / TAM-SAM-SOM
- ideaproof.io — 15 Best Market Research Tools 2026
- forumvc.com — Market Sizing for Startups
- prospeo.io — TAM/SAM/SOM 가이드
- alexberman.com — What Is Market Sizing
- parallelhq.com — 어드레서블 마켓 결정법

### 출처 2: 트렌드 도구
- meetglimpse.com — Google Trends Alternatives 2026
- explodingtopics.com — Google Trends Alternatives 2026
- answersocrates.com — Trending Topic Tools 2025
- shortimize.com — Social Media Monitoring APIs

### 출처 3: 한국 도구
- thinkhubhee.tistory.com — 시장조사/통계 리서치 사이트 모음
- 다수 네이버 블로그 — 빅카인즈/썸트렌드/블랙키위 비교
- developers.naver.com — DataLab API 문서
- kosis.kr / opendart.fss.or.kr / plus.kipris.or.kr (공식)

### 출처 4: MCP 서버
- brightdata.com — Crunchbase MCP
- bigideasdb.com — Reddit MCP for market research
- patsnap.com — MCP for AI R&D
- medium.com/predict — Top 5 MCP Servers for Financial Data
- intuitionlabs.ai — AlphaSense Alternatives

### 출처 5: 학술 API
- intuitionlabs.ai — Research Paper APIs 2026
- intuitionlabs.ai — OpenAlex vs Semantic Scholar vs PubMed
- arxiv.org/html/2301.10140 — Semantic Scholar Open Data Platform

### 출처 6: 검증 방법론
- ricklindquist.com — Mom Test by Rob Fitzpatrick (요약)
- koji.so/docs/mom-test-methodology
- sachinrekhi.com — Talking to Customers (Mom Test)
- kromatic.com — Fake Door / Smoke Test
- learningloop.io — Fake Door Testing
- evelance.io — Fake Door Testing Complete Guide
- charisol.io — 7 Steps to Validate Before YC
- longform.asmartbear.com — Iterative-Hypothesis Customer Development

### 출처 7: 자본/공시
- news.crunchbase.com — Global Venture Funding 2025
- daloopa.com — SEC EDGAR API Guide
- about.crunchbase.com — Product Updates 2025
- opendart.fss.or.kr (공식)

### 출처 8: Reddit API 변화
- redditcommentscraper.com — Reddit API Pricing 2026
- reddscan.com — Reddit API Alternatives
- sellbery.com — Reddit API Cost 2025
- bigideasdb.com — PRAW Alternative

### 출처 9: 1차 데이터 도구
- userinterviews.com — UX Research Field Guide
- maze.co (공식)
- greatquestion.co — 10 User Research Tools 2026
- mouseflow.com — Landing Page Optimization Tools

### 출처 10: 블루오션 전략
- aktiasolutions.com — Blue Ocean + JTBD
- nikkei-r.co.jp — 4 Innovation Frameworks
- quantive.com — Blue Ocean Strategy
- strategyn.com — Jobs to Be Done (Tony Ulwick)

---

**문서 버전**: v1.0 (2026-04-25)
**다음 개정 예정**: Phase 1 완료 후 회고 시
