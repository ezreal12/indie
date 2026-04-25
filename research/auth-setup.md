# Research Stack — 인증 셋업 가이드

`trustworthy-research` 스킬에서 호출하는 자료원의 API 키 / OAuth / GCP 셋업 절차와 무료 가능 여부 검증.

## TL;DR

**1~8순위 전부 신용카드 없이 100% 무료로 가능합니다.**

- 즉시 발급(이메일 가입 즉시 키): 1, 2, 4, 5, 8 → 합쳐서 30분 안에 모두 받기 가능
- 약간 시간 걸림: 3 (BigQuery 셋업 30~60분), 6 (EPO OPS 1~2 영업일 승인 대기)
- 살짝 복잡함: 7 (Reddit OAuth)

## 우선순위 권장 셋업 순서

| 순위 | 항목 | 소요 시간 | 효과 |
|---|---|---|---|
| 1 | GitHub PAT | 5분 | 트렌드 워크플로우 OSS 메커니즘 안정화 |
| 2 | FRED | 5분 | 사이징 워크플로우의 미국 거시 지표 활성화 |
| 3 | BigQuery (GCP 서비스 계정 또는 샌드박스) | 30~60분 | 특허 메커니즘 활성화 |
| 4 | BLS + Census + BEA | 각 5분 | 미국 사이징 본격 활용 |
| 5 | UK Companies House | 5분 | 영국 시장 깊이 |
| 6 | EPO OPS OAuth | 1-2 영업일 (승인 대기) | BigQuery 폴백 |
| 7 | Reddit OAuth | 10분 | 블루오션 G1 인텐트 신호 보강 |
| 8 | UN Comtrade, Product Hunt | 각 5-10분 | 무역/제품 신호 |

---

## 1순위: GitHub PAT (Personal Access Token)

> "PAT"는 비밀번호 대신 쓰는 긴 문자열. GitHub 계정에서 발급.

- **어디서**: github.com 로그인 → 우상단 프로필 → Settings → Developer settings → Personal access tokens → "Tokens (classic)" → Generate new token (classic)
- **절차**: 토큰 이름 입력 → 만료일 선택(권장: 90일) → 권한(scope) 체크박스에서 `public_repo` 하나만 선택 → Generate → **나타나는 긴 문자열을 복사** (페이지 닫으면 다시 못 봄)
- **저장**: 프로젝트 루트 `.env`에 `GH_TOKEN=ghp_xxxxxxxxxx`
- **무료**: ✅ 100%. 카드 X. 5,000 req/h.

## 2순위: FRED (미국 경제 지표)

- **어디서**: https://fred.stlouisfed.org/docs/api/api_key.html
- **절차**: 이메일 + 비밀번호 회원가입 → 로그인 → "My Account" → "API Keys" → Request API Key → 사용 목적(연구) 한 줄 → 즉시 32자 키 발급
- **저장**: `.env`에 `FRED_API_KEY=xxxxxxxx`
- **무료**: ✅ 100%. 카드 X. 발표된 rate limit 없음.

## 3순위: BigQuery (특허 공개 데이터)

> 가장 복잡하지만 1TB/월 무료는 어떤 옵션이든 동일. 두 가지 경로 중 선택.

### 옵션 A: 샌드박스 모드 (카드 없이, 권장)

- **어디서**: https://console.cloud.google.com (구글 계정으로 로그인)
- **절차**:
  1. 구글 계정으로 로그인 → 프로젝트 자동 생성
  2. BigQuery API 활성화 (검색창 "BigQuery" → Enable)
  3. 좌측 메뉴 → IAM & Admin → Service Accounts → Create
  4. 이름 입력 → 역할 "BigQuery User" + "BigQuery Data Viewer" → Done
  5. 생성된 서비스 계정 클릭 → "Keys" 탭 → Add Key → JSON → 다운로드 (**한 번만 받을 수 있음**)
- **저장**: 다운로드 JSON을 `~/.gcp/key.json`에 두고, `.env`에 `GOOGLE_APPLICATION_CREDENTIALS=/home/<user>/.gcp/key.json`
- **추가**: `gcloud` SDK 설치 — `curl -sSL https://sdk.cloud.google.com | bash` 후 `gcloud auth activate-service-account --key-file=$GOOGLE_APPLICATION_CREDENTIALS`
- **샌드박스 제약**: 직접 만든 데이터는 60일 후 자동 삭제. **`patents-public-data` 같은 공개 데이터셋만 읽기 때문에 영향 없음.**

### 옵션 B: 정식 빌링 (카드 등록, 무료 한도 동일)

- 옵션 A와 동일하되, "Billing" 메뉴에서 빌링 계정 활성화 + 신용카드 등록
- 1TB/월 무료는 동일. 신규 가입 시 $300 / 90일 크레딧 추가 지급
- **카드 청구 위험 차단법**: IAM → Quotas → "Query usage per day" 검색 → 33 GB/day로 하향 (= 월 1TB 한도 강제). 또는 Billing → Budgets → $1 알림.

- **무료**: ✅ 100% 가능. **샌드박스 모드를 쓰면 카드도 필요 없음.** 트렌드 조사 1회가 ~0.5GB → 1TB로 월 2,000회 가능.

## 4순위: BLS + Census + BEA (미국 통계 3종)

- **BLS (노동통계)**: https://data.bls.gov/registrationEngine → 이메일 등록 → 즉시 키 발급
- **US Census**: https://api.census.gov/data/key_signup.html → 이름+이메일+조직명 → 즉시 키 발급
- **BEA (경제분석국)**: https://apps.bea.gov/API/signup/ → 이메일 → 즉시 키 발급
- **저장**: `.env`에 `BLS_API_KEY=`, `CENSUS_API_KEY=`, `BEA_API_KEY=`
- **무료**: ✅ 셋 다 100%. 카드 X.
- **한도**: BLS 500 쿼리/일 (50 series/쿼리), 나머지는 사실상 무제한.

## 5순위: UK Companies House

- **어디서**: https://developer.company-information.service.gov.uk
- **절차**: 무료 회원가입 → "Manage applications" → Register an application → 이름 입력, type=Live → 생성 후 "Add a new key" → REST API 선택 → 키 자동 생성
- **저장**: `.env`에 `COMPANIES_HOUSE_KEY=`
- **무료**: ✅ 100%. 카드 X. 600 req / 5분.

## 6순위: EPO OPS (유럽 특허청, BigQuery 폴백)

- **어디서**: https://www.epo.org → MyEPO Portfolio → "Web Services" 신청
- **절차**:
  1. 무료 EPO 계정 생성
  2. "OPS" 신청서 작성 (사용 목적 자유 기술)
  3. **1~2 영업일 후 이메일로 Consumer Key + Consumer Secret 발급**
  4. OAuth2 client_credentials grant로 토큰 받기:
     ```bash
     curl -sS -X POST -u "$KEY:$SECRET" \
       -d 'grant_type=client_credentials' \
       https://ops.epo.org/3.2/auth/accesstoken
     ```
  5. access_token을 `Authorization: Bearer <token>` 헤더에 사용 (20분 유효, 만료 시 재발급)
- **저장**: `.env`에 `EPO_CLIENT_ID=`, `EPO_CLIENT_SECRET=`
- **무료**: ✅ 100%. 카드 X. **주당 4 GB** 응답 데이터 한도.

## 7순위: Reddit OAuth

- **어디서**: https://www.reddit.com/prefs/apps → "create another app..."
- **절차**:
  1. Reddit 계정 로그인 → "create another app..." 클릭
  2. 폼 입력: name=자유, type=**script** 선택, description=연구용, redirect uri=`http://localhost:8080`
  3. Create app → **Client ID** (앱 이름 아래 14자)와 **Client Secret** 표시
  4. 토큰 발급:
     ```bash
     curl -sS -X POST -u "$CID:$CSECRET" \
       -d 'grant_type=password&username=YOUR_REDDIT_ID&password=YOUR_REDDIT_PW' \
       -A 'research-bot/1.0' \
       https://www.reddit.com/api/v1/access_token
     ```
- **저장**: `.env`에 `REDDIT_CLIENT_ID=`, `REDDIT_CLIENT_SECRET=`, `REDDIT_USERNAME=`, `REDDIT_PASSWORD=`
- **무료**: ✅ 100% (단, **비상업/연구/개인 프로젝트** 한정). 카드 X. 100 req/min. 상업 제품에 데이터 사용 시 ToS 위반이며 $12,000/년부터.

## 8순위: UN Comtrade + Product Hunt

### UN Comtrade (국제 무역 통계)
- **어디서**: https://comtradeplus.un.org/AdminUser → 가입 → 로그인 후 Profile → API Key
- **저장**: `.env`에 `COMTRADE_API_KEY=`
- **무료**: ✅ 100% Basic 티어. 카드 X. **250 calls/day**. (프리미엄은 유료)

### Product Hunt v2
- **어디서**: https://api.producthunt.com/v2/oauth/applications → "Add an application"
- **절차**: 이름+redirect URI 입력 → 생성 → **Developer Token** 복사 (만료 없음)
- **저장**: `.env`에 `PH_DEV_TOKEN=`
- **무료**: ✅ 100%. 카드 X. 만료 없음.

---

## 전체 무료 검증 요약

| 순위 | 항목 | 카드 필요? | 진짜 무료? | 한도 |
|---|---|---|---|---|
| 1 | GitHub PAT | ❌ | ✅ 영구 | 5,000 req/h |
| 2 | FRED | ❌ | ✅ 영구 | 사실상 무제한 |
| 3 | BigQuery (샌드박스) | ❌ | ✅ 영구 | 1TB 쿼리/월 |
| 3' | BigQuery (정식) | ⚠️ 등록만 | ✅ 한도 내 | 1TB 쿼리/월 + $300/90일 |
| 4a | BLS | ❌ | ✅ 영구 | 500 쿼리/일 |
| 4b | US Census | ❌ | ✅ 영구 | 사실상 무제한 |
| 4c | BEA | ❌ | ✅ 영구 | 사실상 무제한 |
| 5 | UK Companies House | ❌ | ✅ 영구 | 600 req / 5분 |
| 6 | EPO OPS | ❌ | ✅ 영구 | 4 GB / 주 |
| 7 | Reddit | ❌ | ✅ 비상업만 | 100 req/min |
| 8a | UN Comtrade | ❌ | ✅ 영구 | 250 calls/일 |
| 8b | Product Hunt | ❌ | ✅ 영구 | 관대 |

## 보안

받은 모든 키는 `.env`에 모아 저장하고, `.gitignore`에 `.env`, `*.json` (BigQuery 키), `~/.gcp/`가 포함되어 있는지 반드시 확인. always-loaded/security.md 규칙에서 이런 파일은 절대 git에 올리면 안 됨.

## 환경변수 매핑 (워크플로우에서 참조)

워크플로우 파일들은 아래 명명 규약을 따르므로, `.env`에 동일 이름으로 저장:

```bash
# .env 예시
GH_TOKEN=ghp_xxxxxxxxxx
FRED_API_KEY=xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
GOOGLE_APPLICATION_CREDENTIALS=/home/<user>/.gcp/key.json
BLS_API_KEY=xxxxxxxx
CENSUS_API_KEY=xxxxxxxx
BEA_API_KEY=xxxxxxxx
COMPANIES_HOUSE_KEY=xxxxxxxx
EPO_CLIENT_ID=xxxxxxxx
EPO_CLIENT_SECRET=xxxxxxxx
REDDIT_CLIENT_ID=xxxxxxxx
REDDIT_CLIENT_SECRET=xxxxxxxx
REDDIT_USERNAME=your_reddit_id
REDDIT_PASSWORD=your_reddit_pw
COMTRADE_API_KEY=xxxxxxxx
PH_DEV_TOKEN=xxxxxxxx
```

## 검증 출처

- BigQuery 샌드박스 무료 + 1TB/월: blog.lordpatil.com (2025), checkthat.ai/brands/bigquery/pricing (2026)
- Reddit 무료 티어 비상업 한정: bbntimes.com (2026), redditcommentscraper.com (2026)
- 그 외 항목: 각 공식 문서 페이지 (위 링크 참조)
- 검증일: 2026-04-25
