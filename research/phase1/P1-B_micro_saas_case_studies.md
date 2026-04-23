# P1-B. 포트폴리오 창업가 / 마이크로 SaaS 파운더 심층 케이스 스터디

> **작성 목적**: 솔로 오퍼레이터가 Claude Code + AI 에이전트로 운영하는 "마이크로 SaaS 리서치 랩" 설계를 위한, 실제 포트폴리오 창업가들의 운영 방식·경제구조·의사결정 패턴을 정리.
> **작성일**: 2026-04-24
> **데이터 출처**: Tavily 웹 검색 (Indie Hackers, Lex Fridman Podcast, Creator Economy, 메일리 조쉬 뉴스레터, LinkedIn, X 포스트, 각 창업가 뉴스레터)

---

## 0. 핵심 요약 (TL;DR)

- **포트폴리오 창업가(Portfolio Entrepreneur)** 는 하나의 큰 스타트업 대신, **여러 개의 작은 독립 제품**을 병렬 운영하는 창업가. 2024~2025 AI 전환기에 솔로 운영 경제가 결정적으로 유리해졌다.
- **상위권 벤치마크(2025 말 기준)**:
  - Pieter Levels: 포트폴리오 합계 **~$250K/월 (약 $3M/년 ARR)**, 0명 고용. Photo AI $132-138K/월, Interior AI $38-45K/월, Nomad List $38K/월, Remote OK $35-41K/월.
  - Marc Lou: **$90K/월 (2025년 11월)**, 포트폴리오 14개 제품. 상위 4개(CodeFast $29.8K, ShipFast $21.1K, TrustMRR $17.5K, DataFast $16.7K)가 **25/25/25/25** 균형 구조로 수렴.
  - Danny Postma: **$300K/월 (HeadshotPro 단일)**, 20여개 AI 제품 포트폴리오 "Postcrafts".
  - Tony Dinh: **$130-160K/월 (TypingMind)** + DevUtils + Xnapper.
  - Damon Chen: **$1.3M ARR** (Testimonial.to $1M ARR + PDF.ai $500K~$800K ARR).
- **공통 패턴**:
  1. **Scratch Your Own Itch**: 자기 문제를 푼 제품이 성공한다.
  2. **Ship Fast, Kill Fast**: 4주 이내 MVP 출시, 시장 반응 없으면 빠르게 손절.
  3. **Distribution = Audience**: 실력보다 청중(트위터 팔로워, 뉴스레터)이 선행 조건.
  4. **Stack은 단순할수록 좋다**: Levels는 PHP+jQuery+SQLite로 $3M/년. 스택 복잡도와 매출은 무관.
  5. **One-time Pricing > Subscription** (인디 세그먼트에서): Marc Lou / Damon Chen 모두 lifetime 딜을 적극 활용.
- **실패율**: 성공한 창업가조차 **7~30개 중 1~2개만 성공**. Levels는 Nomad List 이전 6개 실패, Jon Yongfook 12개 실패 후 Bannerbear, Marc Lou 27개 시도 후 ShipFast.

---

## 1. Pieter Levels (@levelsio) — 솔로 $3M/년 ARR의 원형

### 1-1. 현재 포트폴리오 (2025년 11월 기준)

| 제품 | MRR | 비고 |
|-----|-----|-----|
| **Photo AI** | $132~138K | AI 셀프 프로 사진 생성, 70% 총매출 비중 |
| **Interior AI** | $38~45K | AI 인테리어 리디자인, PhotoAI "mutual clone" |
| **Nomad List (Nomads.com)** | $38K | 디지털 노마드 커뮤니티 (2014~) |
| **Remote OK** | $35~41K | 원격직 잡보드, 누적 $3.4M+ |
| **합계** | **~$250K/월** | 연 ARR ~$3M |

- **운영 인력**: 0명 (Photo AI 초기 AI 모델 세팅 컨설턴트 1명 단기 고용 후 전부 솔로)
- **프로필 이미지**: 67만 팔로워 (X/Twitter), 10년간 12만 5천 트윗 (하루 ~40트윗)

### 1-2. 기술 스택 (모든 프로젝트 동일)

- **프론트엔드**: Vanilla HTML + jQuery + 순수 CSS (React, Next.js, Tailwind **전부 안 씀**)
- **백엔드**: PHP (프레임워크 없음), Node.js는 AI 관련 마이크로서비스용
- **DB**: SQLite (단일 파일), 일부 MySQL
- **인프라**: DigitalOcean VPS 1~2대 (큰 앱도 VPS 단일)
- **결제**: Stripe
- **AI/GPU**: Replicate + RunPod + 자체 H100 GPU 서버 (Photo AI용), OpenAI/Anthropic API
- **AI 코딩 도구**: Cursor (2024부터 본격 사용), Claude/GPT

**직접 인용 (Lex Fridman Podcast #440, 2024)**:
> "I think it's accidental, 'cause that's the thing I knew, like I knew PHP, I knew HTML, CSS... when my startups started taking off, I didn't have time to... I remember putting on my to-do list like learn Node.js, 'cause it's important to switch."

> "I'm seeing a revival now. People are getting sick of frameworks. All the JavaScript frameworks are so wieldy. PHP just stays the same and works."

출처: https://lexfridman.com/pieter-levels-transcript/

### 1-3. 수익 마일스톤 (Photo AI)

- 2023-02-10: 런칭 ($0)
- 2023-02-17: 1주차 $5.4K MRR
- 2023-04: 2개월차 $28.7K MRR
- 2023-07: 5개월차 $61.8K MRR (1,872명 고객)
- 2024-09: 19개월차 **$100K 돌파**
- 2025-11: 33개월차 **$132~138K MRR, 87% 영업이익률**

출처: IndieHackers 케이스 스터디 / softwareseni.com / fast-saas.com

### 1-4. 운영 경제 (Photo AI 단일)

- 매출 $132K/월
- 비용 ~$13K/월 (대부분 GPU)
- **순이익 ~$119K/월 (이익률 87~90%)**
- 직원 0명

### 1-5. 워크플로우 & AI 활용

- **오전**: 트위터 → Stripe 확인 → 버그 픽스
- **코딩**: 소파/카페에서 노트북 하나. 에디터는 **Sublime Text**, AI 코딩은 **Cursor**.
- **배포**: `scp` / `rsync`로 VPS에 직접 파일 업로드. CI/CD 없음.
- **고객 지원**: 직접 이메일 응답 (일일 수백 통), AI로 분류/초안 생성.
- **AI 활용**: Photo AI는 자체 fine-tuned FLUX/Stable Diffusion + Replicate, 3D 아바타 생성(FLUX+RunPod).
- **철학**: "Most startups don't need to scale. They need to be profitable."

### 1-6. 10년 빌드인퍼블릭의 복리

- 2013 빌드인퍼블릭 시작 → 2014 Nomad List ($500/월) → 2019 $1M ARR → 2023 Photo AI → 2025 $3.1M ARR + 60만 팔로워.
- **런치 1주차 $5.4K** 가 가능한 이유 = 기존 청중. 무청중이었다면 $500~$2K (3~10배 효과).

---

## 2. Marc Lou — "포트폴리오 밸런싱" 의 교과서

### 2-1. 2025년 11월 매출 내역 (LinkedIn 공개)

| 제품 | 매출 | 비고 |
|-----|-----|-----|
| CodeFast | $29.8K | Next.js/ShipFast 유료 코스 |
| ShipFast | $21.1K | Next.js SaaS 보일러플레이트 (one-time) |
| TrustMRR | $17.5K | MRR 스크린샷 위조 방지, 매출 검증 SaaS |
| DataFast | $16.7K | 인디해커용 분석 SaaS |
| Twitter | $2K | 광고/스폰서 |
| Indie Page | $1.1K | 인디해커 포트폴리오 페이지 |
| 나머지 8개 (Zenvoice, ByeDispute, YouTube, LaunchViral, HabitsGarden, BioAge, WorkbookPDF, PoopUp) | ~$1.5K 합계 | |
| **합계** | **$90,148** | 14개 제품 |

출처: https://www.linkedin.com/posts/marclouvion_i-made-90148-in-november-2025-codefast-activity-7400881373948887040

### 2-2. 포트폴리오 진화

- **2021-11**: 태국/발리 이주 (저축 $20K), 3년간 21개 제품 실패. Mood2Movie, HabitsGarden(10K 유저)
- **2023-09-01**: ShipFast 런칭 → **1개월 내 $40K**, 2024-04 러닝레이트 **$133K/월**
- **2024~2025**: CodeFast (코스), DataFast, TrustMRR 순차 런칭. 초기에는 ShipFast/CodeFast가 **90%**. 2025-11 **25/25/25/25 균형** 달성.

### 2-3. 의사결정 규칙 (인용)

**직접 인용**:
> "Perfection is the ultimate form of procrastination. If you're not embarrassed by the first version of your product, you've launched too late."

> "I killed 3 startups because of recurring payments. Then I switched to one-time pricing and made $40k in a month."

> "Don't build a product. Build a network of solutions that feed each other." (ShipFast→CodeFast→DataFast→TrustMRR 간 연계)

출처: startupstash.com, IndieAI directory

### 2-4. Kill/Pivot 규칙 (2026 분석)

- **Launch → 몇 주 내 결제 검증 안 되면 pivot** (ShipFast는 한 달 내 $40K라 지속).
- 분기별 **product hierarchy review**: 성과에 따라 focus 재할당.
- "Do not launch multiple projects without kill criteria" (공식 playbook).

### 2-5. 스택

- Next.js 기반 SaaS 보일러플레이트 (ShipFast 자체가 템플릿)
- Supabase / Mongo, Stripe, Mailgun, Next Auth
- Vercel 호스팅
- **One-time pricing** 과 Gumroad 소형 제품 판매

### 2-6. 리스크 사례 (2024-10)

- **ShipFast 보안 이슈**: 커뮤니티가 버그 보고 → 공개 사과. "Shipping fast does not mean shipping irresponsibly."
- **시사점**: 보일러플레이트/템플릿을 파는 사업은 스케일되면 "보안 부채"가 급속히 가시화된다.

---

## 3. Daniel Vassallo — "Small Bets" 철학의 창시자

### 3-1. 커리어 궤적

- 전 AWS 엔지니어 ($500K/년 연봉) → 2019 퇴사 → Small Bets 포트폴리오 구축.
- **초기 포트폴리오 평균 $23K/월 순이익** (다수의 디지털 제품: AWS 책 $50K+, Twitter 코스 $300K+ in 3일 만, 스프레드시트 템플릿).
- 2021-11 **Small Bets 커뮤니티** 런칭.
- 2021-11~2023-10: 총매출 **$824,409**, 비용 $222,514, **순이익 $600K+**.
- 2024 순이익 ~**$500K**.
- **2025-04**: Gumroad에 **$3.2M에 매각** ($1.6M 현금 + $1.6M 주식 옵션, 5년 베스팅, 본인은 연 $69.5K 최저임금만 수령).

출처: community.inc/article/small-bets, quasa.io, pathlesspath.com

### 3-2. Small Bets 정의 (본인 정의)

> "한 달 이내 만들 수 있고, 기존 지식/스킬에 기반하며, 런칭 후 자동으로 돈이 도는 제품."

**3가지 기준**:
1. **작은 투자** (Small investment): 시간/돈 최소, 1개월 이내.
2. **독립적 업사이드**: 실패해도 다른 베팅에 영향 없음.
3. **비대칭 보상**: 하방 제한 · 상방 무제한.

### 3-3. 핵심 원리

- "비즈니스 성공은 예측 불가능 → 통제 가능한 변수는 **시간 투입**뿐 → 한 프로젝트당 **<1개월** 타임박스 → 베팅 횟수를 늘려야 대수의 법칙이 작동."
- "나는 내 성공의 모든 것을 **quitting the wrong things** 에 돌린다."
- 대형 VC 트랙(1/1000 성공률) → 북스트랩 단일 제품(1/100) → **Portfolio of activities**(복수의 독립 베팅 합성으로 생존율↑).

### 3-4. 가격 철학 (반구독)

- Small Bets 커뮤니티 = **lifetime 멤버십** (처음 $375 → 인상). 이유: "멤버십 커뮤니티의 churn은 너무 높다. 평생가치(LTV)를 선불로 받는다."

---

## 4. Tony Dinh (@tdinh_me) — 베트남 출신 인디해커

### 4-1. 현재 포트폴리오 (2025-10 기준)

| 제품 | 매출 | 유형 |
|-----|-----|-----|
| **TypingMind** | **$130~160K MRR** | ChatGPT 프론트엔드, one-time + subscription 혼합 |
| DevUtils | (비공개, ~$10K+/월 추정) | macOS 개발자 유틸, one-time |
| Xnapper | (비공개) | 스크린샷 앱, one-time |
| **합계** | **$1M+/년** | 연 run-rate 기준 |

### 4-2. 타임라인

- **2020**: 풀타임 개발자, DevUtils 주말 프로젝트 (Hacker News 런칭)
- **2021-08**: Black Magic(트위터 성장 툴) $300 MRR + DevUtils $200 MRR = **$500 MRR**
- **2021-09-20**: 풀타임 인디로 전환
- **2022-09**: Black Magic $13K MRR
- **2023-03-02~10**: **TypingMind 탄생** — 주말 프로젝트 → 6일 만에 **$10K**, Product Hunt #1 → **$22K in 7 days**
- **2023-05**: Twitter API 가격 인상 ($42K/월) 로 Black Magic $128K에 **강제 매각** (사전 $500K 오퍼 거절했던 제품)
- **2024-02**: TypingMind 누적 **$500K**, 구독만 $15K MRR
- **2025-10**: TypingMind **$130~160K MRR**, B2B Team 버전이 **50%+ 비중**

### 4-3. 핵심 교훈

- **Niche를 일찍 먹어라**: "Being early to the niche is a huge advantage" — GPT-4 출시 직후 3월 2일 도메인 구매, 4일 뒤 MVP.
- **Word-of-mouth**: "Most of my sales are from word-of-mouth. I've been attempting other marketing channels from time to time, but so far, nothing has worked for me."
- **복수 제품의 리스크 분산**: Black Magic이 외부 API 정책 변경으로 **extinction event** → 다른 제품(DevUtils, TypingMind)이 생존을 받쳐줌.

**인용**:
> "For me, $5k MRR is when I started enjoy the freedom. When I have $1M saved and invested I started to feel like I'm really done done."

> "The market is so big that I think if you just take any idea and SERIOUSLY build + market it, you'll have a chance to get $5k/month on almost any idea."

### 4-4. 스택

- Next.js + React + Tailwind + Supabase (TypingMind)
- Electron (DevUtils — native macOS)
- Stripe, Lemon Squeezy (EU VAT)

---

## 5. Jon Yongfook (@yongfook) — Bannerbear

### 5-1. 개요

- **위치**: 도쿄
- **제품**: Bannerbear — 이미지/동영상 자동 생성 API (소셜 그래픽, 이커머스 배너)
- **2024 매출**: **$991K (ARR ~$1M)**, 2025 early **$630K ARR** (다른 소스, 정체/감소 의심)
- **고객**: 596+ paying customers
- **시작**: 2020 (이전 프로젝트 PreviewMojo에서 pivot → rebrand → Product Hunt 재런칭)

### 5-2. 배경

- "12 startups in 12 months" 챌린지 시도 → **7개 런칭, $0 수익**
- 이후 focus 전략: 관심 있는 하나(이미지 생성)에 집중 → PreviewMojo → Bannerbear.

### 5-3. 핵심 교훈 ("50/50 Rule")

- **시간 50% 코딩 / 50% 마케팅** — 개발자 인디의 대표적 함정(100% 코딩)을 명시적으로 깬다.
- **타겟 확장**: 초기 너무 좁은 니치 → 가격 재조정 후 확장 → 500명 고객으로 $50K MRR.
- **문서/튜토리얼 중심 SEO**: 긴 테크 가이드가 전환 견인.
- **무브먼트 편승**: Zapier, Make(Integromat) 통합으로 노코드 시장에 무료 유통.
- **오픈 스타트업 (transparency)**: 매출 그래프 공개.

### 5-4. 스택

- Ruby on Rails
- Redis
- ImageMagick
- AWS + Heroku
- 결제: Stripe

---

## 6. Damon Chen (@damengchen) — $1.3M ARR 인디해커

### 6-1. 포트폴리오 (2025 기준, 연 환산)

| 제품 | 매출 |
|-----|------|
| **Testimonial.to** | $1M+ ARR (4년차 달성, 2024) |
| **PDF.ai** | $500~$800K ARR (2023 인수 후 2~3개월 만에 $50K MRR 돌파) |
| SiteGPT (연관) | $500K 누적 |
| StreetInterview.ai (v0로 제작, 실험) | - |
| **합계** | **~$1.3M ARR** |

### 6-2. 타임라인

- **2020**: Cisco 엔지니어, 6개월 무급휴가 신청. 4개 프로젝트 모두 **$0**.
- **2021**: Testimonial.to 런칭 → **4개월 만에 $2K MRR** → 퇴사.
- **2023-05**: PDF.ai 도메인 + 기존 제품(looseleaf.ai) 인수 후 리브랜드. **$99 lifetime deal** 300+개 판매로 런웨이 확보 → 풀타임 엔지니어 고용 → 3개월 만에 $200K 런레이트.
- **2023-09**: 포트폴리오 합계 **$130K/월**.
- **2024**: 상하이 이주. 미국 달러 매출 × 중국 위안 비용 구조. Testimonial.to **$2M 누적 매출** 돌파.
- **2025**: "I just turned 40. It took me 4 years to hit $1M a year. It's not a flex, but it's honest."

### 6-3. 성장 전술

- **어필리에이트 프로그램**: 30% commission (매월 반복) + 추천받은 고객 첫해 15%. **전체 매출의 10~15% 기여**. 한 달 최고 $4,394를 18명에게 지급.
- **도메인 매수 = 마케팅**: testimonial.io 도메인 $35K에 매수 → 2년간 **$200K 매출** 기여. PDF.ai 도메인 인수.
- **Lifetime Deal로 cash-up 후 subscription으로 전환**: LTD로 조기 런웨이 확보.

### 6-4. AI 네이티브 실험

- StreetInterview.ai: **Vercel v0로만 제작** (Supabase, Stripe, Veo 3 연동 포함, 에디터 한 번도 안 염). → 2025 AI 네이티브 솔로프러너 패턴의 극단.

출처: creatoreconomy.so, indiehackers.com, supabird.io/articles/from-corporate-dreams-to-1-3m-arr, startupseries.io

---

## 7. 한국 인디해커 / 솔로프러너 (필수 조사 섹션)

한국 시장은 영미권 대비 공개 정보가 희박. 메일리 "조쉬의 뉴스레터" 와 2024-12 "솔로프리너 컨퍼런스"를 중심으로 파악.

### 7-1. 프로그래밍좀비 (@gimhyeo02389130, 블로그 soulduse.tistory.com)

- **정체**: 전직 안드로이드 개발자. 2024-06 퇴사 후 전업 인디.
- **전략**: "각 앱당 하루 $1~$5 광고 수익" → 한 앱에 6개월 매달리지 않고 **수백 개를 찍어낸다**.
- **누적**: 2017~2024 **약 350~400개 안드로이드 앱** 제작.
- **매출**: 광고 수익이 **직장 월급의 4~5배** (구체 숫자 비공개, 추정 월 수천만 원).
- **핵심 인용**: "하루 1달러씩 100개면 월 $3K, 300개면 월 $9K. 치킨값은 넘는다."
- **목표**: 3,000개 앱까지 확장 ("진정한 파이어").
- **교훈**: Levels/Marc Lou와 정반대 전략 — **청중 무시, 완전 quantity-first, 광고 유통 (Google AdMob)**. 개별 앱 마케팅 포기. 유사한 앱을 템플릿화해 대량 생산.

출처: https://maily.so/josh/posts/wdr9vvy7zlx

### 7-2. 김재호 ("커피한잔" 소개팅 앱)

- **정체**: 전 카카오/네이버 근무. 솔로 개발자.
- **제품**: 커피한잔 (직장인 소개팅 앱, 안드로이드/iOS)
- **라이프스타일**: 하루 **4시간만 코딩**, 가족 중심 라이프. "국가대표 인디해커".
- **매출 규모**: 정확한 수치 비공개. 솔로프리너 컨퍼런스 연사.

### 7-3. 빈센트 (마인드터치 엑싯 → 인디랩스)

- **정체**: 마음치유 앱 마인드터치를 엑싯 후, 양양에서 **"하이노마드"** 디지털 노마드 커뮤니티 운영.
- **현재**: "인디랩스"로 매일 새 앱 제작. 포트폴리오형.

### 7-4. 클래스비누 (민상기) — 인디펍

- **정체**: 14년차 초등교사 → 의원면직 → 창업가.
- **제품**: 인디펍 — **한국 인디 출판 플랫폼 독점**. 소규모 독립서점 대부분이 이용.
- **매출**: **연 매출 수억 원** (공개 수치 없음).
- **팀**: 본인 + 동생 2인.
- **커뮤니티**: 3,000명 규모 IT 커뮤니티 "HOCO" 운영.

출처: https://kr.linkedin.com/posts/uxjosh_혼자서-인디-출판-플랫폼을-독점하여-연매출-수억원을-만들고-3000명-규모의-activity-7356247579904393217-bcsn, https://classbinu.isbest.bio

### 7-5. 17세 칼로리 측정 AI 앱 창업가 (조쉬 뉴스레터 인용)

- "칼로리 측정 AI앱으로 **월 14억**을 버는 17살 창업가" — 조쉬 뉴스레터 2025 기사 언급. 이름 비공개.

### 7-6. 한국 솔로프리너 생태계 특징

- **컨퍼런스**: 2024-12-11 "솔로프리너 컨퍼런스: 1인 개발자, 인디해커의 삶" (마곡 NSP홀, 130→400명 확대). 조쉬(솔로프리너 커뮤니티 대표)가 주도.
- **매출 공개 문화 부재**: Marc Lou/Levels처럼 Stripe 스크린샷 공개 문화 없음. 조쉬 뉴스레터/maily가 거의 유일한 공개 채널.
- **앱스토어 광고 모델이 주류**: 프로그래밍좀비처럼 안드로이드 AdMob 기반 portfolio-of-apps 모델이 한국 토양에 맞음 (서구의 SaaS subscription 대비).
- **시사점**: Micro SaaS Research Lab을 한국 맥락에서 운영 시 → (a) 영어권 글로벌 시장을 타겟하거나, (b) B2B SaaS가 아닌 B2C 앱 + 광고 모델을 혼합 고려.

---

## 8. AI-Native Solopreneur (2025 이후 신흥) — "연 10+ 제품" 패턴

### 8-1. 핵심 현상

- Andrej Karpathy의 **"Vibe Coding"** (2025 초 명명): 자연어로 원하는 것을 기술 → AI가 코드 생성 → 배포. 아이디어→배포 시간이 **몇 달 → 몇 시간**.
- Y Combinator W2025 배치: **75%가 AI 포커스**, **솔로 파운더 비중 15~20%** (과거 5~10%).
  - Jared Friedman (YC Partner): *"The minimum viable team is shrinking. What used to take 5 engineers now takes 1 engineer with AI tools."*

### 8-2. AI 스택 경제

| 항목 | 전통 팀 (10명) | 솔로 + AI |
|-----|---|---|
| 월 비용 | $80K~$120K (풀로디드) | $300~$500 |
| 연 비용 | $1.2~1.4M | $3K~$12K |
| 영업이익률 | 10~20% | **60~80%** |

출처: Taskade "One-Person Companies: The Future of Work With AI (2026)"

### 8-3. 대표 사례

#### (a) Maor Shlomo — Base44

- **제품**: AI 앱 빌더 (노코드/자연어 → 앱)
- **타임라인**: 6개월 솔로 개발 → **25만 유저, 수익성 달성** → 2025-06 **Wix에 $80M 인수**.
- **ARR**: $3.5M (인수 직전).
- **시사점**: AI 네이티브 제품은 단일 창업가도 **유니콘 근처까지 9개월 내** 도달 가능.

#### (b) Danny Postma (네덜란드, 발리 거주)

- **스튜디오**: Postcrafts — **약 20개 AI 제품** 포트폴리오.
- **플래그십 HeadshotPro**: 2023-03 런칭 → **12개월 내 $300K MRR**, ARR **$3.6M**, 월 웹 트래픽 ~385K.
- **가격 구조**: $29(40장) / $39(100장) / $59(200장) — **구독 아님, 완전 one-time**.
- **이전 제품**: Headlime을 **$1M에 매각** ($20K MRR 상태).
- **성장 채널**: TikTok 쇼츠 + SEO (낮은 난이도 키워드 탐색 → 제품 빌드).
- **키워드 전략** (본인 공개): KD <20, 볼륨 >500/월, long-tail 파생 多 → 1~2일 리서치 → 제품 빌드 → 메인 키워드 사이트 전체 최적화.
- SEO는 **3개월** 트래픽 반응, **6개월+** 유의미.

#### (c) Damon Chen의 v0 실험 (재언급)

- StreetInterview.ai: **코드 에디터 없이 v0+Supabase+Stripe+Veo 3만으로** 제작 → 출시.

### 8-4. AI 에이전트 스택 (솔로프리너용)

- **사고/콘텐츠**: Claude Pro ($20) + ChatGPT Plus ($20) + Gemini Advanced ($20) — 콘텐츠 제작 시간 **70% 감소** (Danny Postma 증언).
- **디자인**: Midjourney ($30), Runway Gen-3 ($15), Canva Pro ($13).
- **빌드**: Cursor / v0 / Bolt.new / Replit Agent / Taskade Genesis / Lovable.
- **자동화**: Lindy(이메일/워크플로우), Gumloop, Relay.app, n8n.
- **고객 지원**: Fin (Intercom), Crisp + GPT-4 자동 응답.
- **분석**: PostHog, Plausible, DataFast (Marc Lou).

---

## 9. Kill / Pivot 의사결정 패턴 (통합 분석)

### 9-1. 명시적 Kill Criteria

| 창업가 | Kill 기준 |
|-------|----------|
| Daniel Vassallo | **1개월 내 완성되지 않거나, 기존 스킬로 안 되면 안 한다.** (애초에 베팅 크기 제한) |
| Marc Lou | 분기별 portfolio hierarchy review. **kill criteria 없이 런칭 금지** (본인 playbook). |
| Pieter Levels | "When you're beaten by well-funded competitor in the same niche, **pivot to adjacent market**" (Avatar AI → Lensa에 밀리자 Photo AI로 피벗). |
| Tony Dinh | 외부 의존성 충격(Twitter API $42K/월) 발생 시 **강제 매각** 선택 (Black Magic $128K). |
| Jon Yongfook | 12개 연속 실패 후 **"한 도메인 집중"** 으로 전환. |

### 9-2. 공통된 심리학 (Indie Hackers 커뮤니티 분석)

- **"Death of enthusiasm"** 이 런웨이보다 먼저 온다 (Matthew Gordon, IH 투고).
- 창업가 대부분 "**언젠가 돌아올 것**" 이라는 환상 때문에 kill을 미룸.
- 명시적 체크리스트:
  1. **6개월 내** 어떤 revenue milestone에 도달하지 못했는가?
  2. 내 **시간 드레인이 수익 > 대안 프로젝트** 보다 큰가?
  3. 유저가 없어 **Dogfooding도 못 하는가?**
  4. Enthusiasm이 **borrow/reboot 가능한가?**

### 9-3. Pivot의 고전 사례

- Nomad List = Levels의 **7번째** 시도.
- Photo AI = Avatar AI pivot (Lensa에 밀린 후 "avatar → professional headshot" 인접 시장 이동).
- Bannerbear = PreviewMojo rebrand (너무 좁은 타겟 → 확장).
- PDF.ai = looseleaf.ai 인수 + 리브랜드 + 프리미엄 도메인 전략.

---

## 10. Revenue Distribution — 몇 개가 성공하는가?

### 10-1. 실패율 (공개 데이터)

| 창업가 | 시도 | 성공 |
|-------|------|------|
| Pieter Levels | **70+ 프로젝트** | 4개 수익 (Nomad List, Remote OK, Photo AI, Interior AI) — **성공률 ~5~6%** |
| Marc Lou | 27개 이전 → ShipFast | 현재 14개 런칭, 상위 4개가 95% 매출 — **"winner takes 80%+"** |
| Jon Yongfook | 12개 사이드 프로젝트 + PreviewMojo | 1개 (Bannerbear) — **성공률 ~7%** |
| Damon Chen | 4개 실패 → Testimonial.to | 2~3개 (Testimonial.to, PDF.ai, SiteGPT) — 퇴사 결정 유의미 |
| Daniel Vassallo | 다수 | AWS 책, Twitter 코스, Small Bets 커뮤니티 = **3개 홈런** |
| 프로그래밍좀비 (KR) | 350~400개 앱 | 대다수 $1~$5/일, **Long Tail** 형태 합산 월급 × 4~5 |

### 10-2. 매출 분포 형태 (Power Law)

- **전형적 분포**: 상위 1~2개가 **70~90%**, 나머지는 long tail.
- Marc Lou는 **의도적으로 balance** 를 추구 (리스크 분산) → 25/25/25/25.
- Levels는 단일 제품 집중형 (Photo AI 70%).
- 프로그래밍좀비는 극단적 long-tail (개별 앱 1%씩, 수백개 합산).

### 10-3. 수익 마일스톤 통계

- **첫 $1K MRR**: 평균 2~6개월 (초점 잡힌 경우).
- **첫 $10K MRR**: 평균 6~18개월 (청중 있으면 1~2개월도 가능).
- **$100K MRR**: 평균 2~5년 (Photo AI 19개월이 이례적 — 기존 청중 덕).
- **$1M ARR**: 평균 **3~4년** (Damon Chen 4년, Bannerbear 5년, Marc Lou 1.5년 = 청중의 힘).

---

## 11. 공통 스택 / 자동화 / CI-CD / 고객지원

### 11-1. 기술 스택 스펙트럼

| 축 | 미니멀리스트 | 모더니스트 |
|----|-------------|-----------|
| 대표 | Levels | Marc Lou, Damon Chen |
| 프론트 | Vanilla HTML+jQuery | Next.js + Tailwind + shadcn/ui |
| 백엔드 | PHP | Next.js API Routes / Node / Supabase |
| DB | SQLite / MySQL | PostgreSQL (Supabase), MongoDB |
| 호스팅 | DigitalOcean VPS | Vercel + Supabase + Railway |
| 배포 | scp/rsync | Git push → Vercel auto |
| AI 코딩 | Cursor (최근 도입) | Cursor + v0 + Claude Code |

**결론**: 스택은 창업가의 기존 스킬 함수. **생산성 > "최선의 기술"**.

### 11-2. 결제 / 청구

- **Stripe**: 모두가 사용 (Levels도 2014년 네덜란드 Stripe 런칭 이후 모든 제품).
- **Lemon Squeezy**: EU VAT 처리 회피용 (Tony Dinh, Damon Chen 일부).
- **Gumroad**: Marc Lou 소형 제품, Daniel Vassallo (매각), Danny Postma lifetime deal 초기.
- **One-time vs Subscription**: 인디 소비자(개발자/메이커) → one-time 선호. B2B/프로 → subscription.

### 11-3. 고객 지원 자동화

- **Levels**: 개인 이메일, 일일 수백 통. AI로 초안 생성 (Claude/GPT), 본인이 최종 응답.
- **Damon Chen**: Intercom + GPT 자동 응답. 어필리에이트 시스템으로 추천 고객 지원은 파트너에게 위임.
- **Marc Lou**: Discord 커뮤니티 (ShipFast 고객) + 전용 Help Scout. "고객 지원은 제품의 일부" 철학.
- **2025 네이티브**: Fin AI Agent, Lindy agents로 **Tier 1 자동화**. 솔로 운영 시 일 ~30분 내 처리 가능.

### 11-4. CI/CD & 배포 철학

- **Levels**: CI/CD **없음**. FTP 스타일 직접 업로드. "Break production, fix in 5 min" 철학.
- **Marc Lou**: Vercel auto-deploy. 모든 ShipFast 고객이 동일 패턴 상속.
- **Tony Dinh**: GitHub Actions + Vercel / Cloudflare.
- **2025 AI 네이티브**: v0 / Bolt.new / Lovable은 빌드와 배포가 **원자 연산**.

### 11-5. 분석 / 그로스

- Plausible, PostHog, DataFast (Marc Lou 제품).
- Levels: 자체 제작 분석 스크립트, Umami.
- **Open Startup 공개**: Bannerbear, Marc Lou, Damon Chen — 매출을 라이브 대시보드로 공개 = 마케팅.

---

## 12. 포트폴리오 창업(Portfolio Entrepreneurship) — 학술/비즈니스 개념

### 12-1. 학술 정의

- **Portfolio Entrepreneur**: 동시에 **2개 이상의 독립 비즈니스를 소유/운영** 하는 창업가 (vs Serial Entrepreneur = 하나씩 순차적).
- Westhead & Wright (1998) 이래 학계 정의. 전통적으로 오프라인 가족 비즈니스(식당+부동산+소매) 맥락에서 연구.

### 12-2. 현대 디지털 변형

- **Daniel Vassallo의 "Small Bets"** 프레임이 2020년대 대중화. "포트폴리오 = 수명 기반 현금흐름 자산군".
- **Taleb의 "Antifragile"** 영향: 작고 많은 독립 베팅 → 시스템은 흑조(Black Swan)에 강해짐.
- 2024~2025 AI 툴링으로 **비용 구조 급락** → **"관리 가능한 포트폴리오 크기"** 가 1~2개에서 **10~20개**로 확장.

### 12-3. 현재 실천 양식 (2025)

| 스쿨 | 대표 | 핵심 원칙 |
|------|-----|----------|
| **Empire-builder** | Levels | 큰 제품 1~2개가 70%+, 인접 영역 클론 |
| **Balanced Portfolio** | Marc Lou | 25/25/25/25 의식적 밸런싱, 생태계 연결 |
| **Small Bets (독립)** | Daniel Vassallo | 독립 베팅, lifetime 가격, 1개월 타임박스 |
| **Quantity-first / Long-tail** | 프로그래밍좀비, Danny Postma (20개 AI 제품) | 대량 제작, 개별 수익 작아도 합산 |
| **Acquire + Improve** | Damon Chen | 도메인/제품 인수 → 리브랜드 → 수익 극대화 |

### 12-4. "마이크로 SaaS 리서치 랩" 에 주는 시사점

**추천 하이브리드**:
1. **Vassallo 타임박스** (1 아이디어 ≤ 1개월).
2. **Marc Lou 킬 기준** (런칭 후 N주 내 결제 검증).
3. **Levels 스택 철학** (아는 기술, 단순, 단일 VPS 또는 Vercel).
4. **Danny Postma 키워드 프로세스** (SEO 난이도 기반 타겟팅).
5. **Damon Chen 어필리에이트 30%** (유통 레버리지).
6. **프로그래밍좀비 long-tail 일부 수용** (B2C 앱스토어 광고 모델 병행 옵션).

---

## 13. Claude Code + 에이전트 기반 "리서치 랩" 설계 제안

기존 벤치마크로부터의 도출 요건:

### 13-1. 주간 케이던스 (가설)

| 요일 | 활동 | 사용 에이전트 |
|------|------|---------------|
| 월 | 아이디어 5개 생성 + 키워드/TAM 리서치 | Tavily search agent, Claude |
| 화 | Top 1 선택 + Spec + Plan (writing-plans) | deepplan, brainstorming |
| 수-목 | 빌드 (Cursor + Claude Code, v0 프로토 병행) | subagent-driven-development |
| 금 | 런칭 (PH, X, IH, 메일리) + 결제 세팅 | devtools-mcp-testing |
| 토 | 마케팅 콘텐츠 5개 (블로그, 트윗) + SEO 페이지 | content-research-writer |
| 일 | Kill/Continue 결정 (대시보드 기반) | verification-before-completion |

### 13-2. 명시적 Kill Rule (추천)

- **Week 1**: 런칭 후 $0 → 콘텐츠 마케팅만 유지, 개발 중단.
- **Week 4**: < $100 총수익 → **Archive** (호스팅 유지, 기능 동결).
- **Week 12**: < $500 MRR → **Sunset** (호스팅 종료 or 매각 시도 via Acquire.com / MicroAcquire).
- **Week 24**: $1K~$5K MRR → **Maintenance Mode** (월 2일 할당).
- **Week 24**: >$5K MRR → **Focus Tier** (주당 2~3일 할당).

### 13-3. 포트폴리오 밸런스 목표 (Marc Lou 모델)

- 연간 **10~15개 런칭**, **3~4개를 $5K+ MRR 티어**로 승격, 상위 1~2개가 60% 매출, 2~3개가 20%씩 균형.
- 연 **1회 재조정** (프로덕트 계층 리뷰).

### 13-4. 한국 토양 특수 고려

- **글로벌 타겟이 기본**. 한국어 런칭은 선택.
- 한국 솔로프리너 커뮤니티 (조쉬 뉴스레터, HOCO, Solopreneur Conference) 활용한 초기 유통.
- 앱스토어 광고 수익 모델은 B2C 영역에서 병행 옵션 (프로그래밍좀비 식).

---

## 14. 부록 — 주요 출처

### Pieter Levels
- Lex Fridman Podcast #440 Transcript: https://lexfridman.com/pieter-levels-transcript/
- Photo AI case study: https://www.indiehackers.com/post/photo-ai-by-pieter-levels-complete-deep-dive-case-study-0-to-132k-mrr-in-18-months-3a9a2b1579
- SoftwareSeni 10년 분석: https://www.softwareseni.com/building-in-public-the-10-year-distribution-strategy-behind-solo-founder-revenue/
- fast-saas.com: https://www.fast-saas.com/blog/pieter-levels-success-story/
- Nomads.com: https://nomads.com/digital-nomad-statistics

### Marc Lou
- LinkedIn 11월 공개: https://www.linkedin.com/posts/marclouvion_i-made-90148-in-november-2025-codefast-activity-7400881373948887040-Zpvt
- IndieAI playbook: https://indieai.directory/blog/marc-lou-81683-february-2026-income-breakdown
- BuilderKit 스토리: https://www.builderkit.ai/blog/marc-lous-shipfast-story
- 보안 이슈: https://www.indiehackers.com/post/tech/marc-lou-issues-an-apology-for-shipfast-bugs-yOAhRHuVG7pUApsywGDW
- TrustMRR 분석: https://startupseries.io/how-indie-hacker-marc-lou-monetised-mrr-bragging

### Daniel Vassallo
- Community Inc Small Bets: https://community.inc/article/small-bets
- Pathless Path 인터뷰: https://pathlesspath.com/vassallo-small-bets/
- $3.2M 매각: https://quasa.io/media/gumroad-acquires-small-bets-community-for-3-2m
- John Nicholas 분석: https://www.johnnicholas.org/p/building-a-portfolio-of-small-bets

### Tony Dinh
- $500K 회고: https://news.tonydinh.com/p/500k-milestone-my-reflections-after
- $22K in 7 days: https://news.tonydinh.com/p/making-22k-in-7-days-the-story
- Black Magic 매각: https://news.tonydinh.com/p/may-2023-i-sold-my-2-years-old-business
- OneMillionGoal 프로필: https://www.onemilliongoal.com/p/tony-dinh-the-vietnamese-developer
- SupaBird 분석: https://supabird.io/articles/tony-dinh-from-a-105k-developer-to-a-1-million-indie-hacking-marvel

### Jon Yongfook
- Top 10 solo founders: https://startuups.com/blog/top-10-solo-founder-saas-success-stories-lessons-2025
- Startupgenic case study: https://thestartupgenic.com/bannerbear-case-study-50k-month-saas/
- Founder Stories: https://startupfounderstories.com/stories/jon-yongfook-bannerbear-10k-mrr-api

### Damon Chen
- CreatorEconomy 인터뷰: https://creatoreconomy.so/p/damon-chen-engineer-to-one-million
- SupaBird 1.3M ARR 스토리: https://supabird.io/articles/from-corporate-dreams-to-1-3m-arr-as-an-entrepreneur
- IndieHackers Testimonial.to: https://www.indiehackers.com/post/in-just-four-years-this-video-testimonial-platform-reached-1m-in-annual-revenue-totally-bootstrapped-5e7135b643
- PDF.ai founder interview: https://saasstarterstack.com/interviews/pdfai
- Startup Series PDF.ai: https://startupseries.io/how-damon-chen-accidentally-made-80000-a-month-talking-to-pdfs/

### 한국 인디해커
- 프로그래밍좀비 인터뷰: https://maily.so/josh/posts/wdr9vvy7zlx
- 솔로프리너 컨퍼런스 2024-12: https://solpcon.framer.website/
- 클래스비누 LinkedIn: https://kr.linkedin.com/posts/uxjosh_혼자서-인디-출판-플랫폼을-독점하여-연매출-수억원을-만들고-3000명-규모의-activity-7356247579904393217-bcsn
- 인디해커 본업 연결 기사: https://maily.so/josh/posts/2nznlw0kop5

### AI-native Solopreneur
- Taskade One-Person Companies: https://www.taskade.com/blog/one-person-companies
- Superframeworks 솔로 스택: https://superframeworks.com/articles/solopreneur-ai-stack-2026
- Grey Journal $500K one-person: https://greyjournal.net/hustle/grow/how-to-build-one-person-business-ai-tools/
- Danny Postma HeadshotPro: https://supabird.io/articles/danny-postma-how-a-solo-hacker-built-an-ai-empire-from-bali
- Epirus VC 2026 분석: https://www.epirus.vc/blog/the-rise-of-the-solopreneur-why-one-person-businesses-are-the-defining-entrepreneurship-story-of-2026

### Kill/Pivot 패턴
- IH "Throw in the towel": https://www.indiehackers.com/post/when-and-how-to-throw-in-the-towel-073f1ebc69
- IH "Time kills enthusiasm": https://www.indiehackers.com/post/time-kills-enthusiasm-heres-how-i-avoid-starting-projects-i-won-t-finish-b5288d42a6
- IH "Call it quits": https://www.indiehackers.com/post/knowing-the-right-time-to-call-it-quits-29fa19faab
- IH Multiple products: https://www.indiehackers.com/post/building-multiple-products-how-and-when-to-do-it-b043f65b8c

---

**문서 끝**. 후속 리서치 제안:
- Phase 2에서 각 창업가 최신 X 타임라인 크롤링 (2026-Q1~Q2) 으로 수치 재확인.
- 한국 시장: 프로그래밍좀비/클래스비누/김재호 직접 인터뷰 요청 or 조쉬 뉴스레터 아카이브 전수조사.
- AI-native 2025년 Q4 배치 (Base44 유사, Lovable 기반) 추가 사례 수집.
