# P1-A. Claude Code 하네스(Harness) 엔지니어링 — 전체 능력 레퍼런스 (2025+)

> **대상**: "트렌드 리서치 → 블루오션 분석 → MVP 빌드 → 세일즈 → 런칭 → 데이터 기반 iterate-or-kill" 파이프라인을 자율(Autonomous)로 돌리는 **Micro-SaaS 공장형 하네스** 엔지니어링.
> **범위**: Claude Code CLI / Claude Agent SDK / MCP 서버 / Skills / Hooks / Routines 등 2025년 이후 공개된 **모든 프리미티브**.
> **구성 원칙**: 각 프리미티브마다 (1) 무엇인지 (2) 구체 예시 (3) 하네스 매핑(자율/게이팅/병렬/상태 영속/의사결정 루프)을 제공한다.
> **인용**: 본문 하단 및 각 섹션 말미에 URL 병기.

---

## 0. 요약 — "Micro-SaaS Factory" 하네스에 필요한 Claude Code의 구성 요소 지도

```
┌──────────────────────────────────────────────────────────────────────────────┐
│                       PORTFOLIO ORCHESTRATOR (Agent SDK)                     │
│   - headless `claude -p` + cron / Routines                                   │
│   - 상태 DB: SQLite (idea_id, phase, metrics)                                │
├──────────────────────────────────────────────────────────────────────────────┤
│  Phase 파이프라인 (각 단계 = Task tool + Sub-agent + Skill + MCP)            │
│    1) trend-researcher   (tavily, reddit-mcp, github-repo-search)            │
│    2) blue-ocean-analyst (memory MCP + sequential-thinking)                  │
│    3) mvp-builder        (git-mcp worktree + playwright + figma)             │
│    4) sales-strategist   (tavily, notion, gmail)                             │
│    5) launcher           (playwright, gmail, chrome-devtools)                │
│    6) kpi-watcher        (OTEL + cron + analytics MCP)                       │
│    7) decider            (iterate-or-kill, 상태 DB 업데이트)                 │
├──────────────────────────────────────────────────────────────────────────────┤
│  Gating / Observability                                                      │
│   - Hooks: Stop(exit2) = Ralph Wiggum 루프; PreToolUse = 권한 게이트;        │
│     SessionStart = 컨텍스트 주입; SubagentStop = 결과 수집;                  │
│     PostToolUse = 검증 + KPI 로깅                                            │
│   - OpenTelemetry: 비용/토큰/툴 호출 트레이싱                                │
├──────────────────────────────────────────────────────────────────────────────┤
│  Memory: CLAUDE.md 계층 + .claude/rules/* + Memory MCP (영속 지식 그래프)    │
└──────────────────────────────────────────────────────────────────────────────┘
```

핵심 테제:

1. **자율성**은 "`Stop` 훅에서 exit 2 + 재주입" 또는 "Routines(클라우드 cron)" 또는 "외부 cron + `claude -p` 헤드리스"의 3가지 축으로 달성한다.
2. **게이팅**은 `PreToolUse` 훅 + `permission_mode=plan` + 훅 JSON `{"decision":"deny|ask|allow"}` 조합으로 딱딱한 안전망을 친다.
3. **병렬성**은 단일 assistant 턴에서 `Task` 툴을 N개 동시에 호출(자연스러운 동시성) + Routines 병렬 스케줄로 얻는다.
4. **상태 영속**은 CLAUDE.md + `.learnings/*` + Memory MCP + 파일시스템 파이프(`/tmp`, SQLite) + git 커밋으로 다층 저장한다.
5. **의사결정 루프**는 `SubagentStop` 또는 파일 기반 "signal file" + KPI 파싱 → `decider` 서브에이전트 호출로 구현한다.

---

## 1. Sub-agents (`.claude/agents/*.md`)

### 1.1 정의

- **Sub-agent**는 별도의 컨텍스트 윈도우를 가진 격리된 워커. 메인 대화를 오염시키지 않고 긴 탐색/긴 로그/전용 도메인 작업을 위임한다.
- 저장 위치: 프로젝트 `./.claude/agents/<name>.md` (팀 공유) 또는 개인 `~/.claude/agents/<name>.md` (모든 프로젝트 공통).
- 메인 에이전트는 **Task 툴**(구 이름 "Agent tool", 두 이름 모두 유효)을 사용해 서브에이전트를 호출하고, 서브에이전트는 자기 컨텍스트에서 작업 후 최종 요약만 부모에게 반환한다.

### 1.2 파일 포맷 (YAML frontmatter + Markdown 시스템 프롬프트)

```markdown
---
name: trend-researcher
description: 신규 Micro-SaaS 아이디어를 위해 Reddit/HN/Twitter/Google Trends를 스캔하고 주간 트렌드 리포트를 생성한다. 트렌드 리서치 요청 시 자동 위임.
tools: Read, Write, Bash, WebFetch, mcp__tavily__tavily_search, mcp__memory__search_nodes, mcp__memory__create_entities
model: sonnet
color: green
---

당신은 주간 트렌드 리서치 전문가다.
절차:
1. Memory MCP에서 지난주 수집 키워드 확인 (중복 제거)
2. tavily_search로 "indie hackers 2025", "new saas launches", Product Hunt 상위 20 수집
3. Reddit r/SaaS, r/indiehackers 최신 50개 상위글 수집 (MCP 필요 시)
4. 각 아이디어에 대해 (시장규모 추정, 경쟁 밀도, 빌드 난이도 1-5) 평가
5. `research/trends/YYYY-WW.md`에 JSON Front matter + Markdown으로 저장
6. 상위 10개를 Memory MCP `create_entities`로 영속화

절대 원칙: 모든 수치에는 URL 출처를 반드시 병기한다.
```

### 1.3 frontmatter 필드

| 필드 | 타입 | 설명 |
|------|------|------|
| `name` | string | 호출 이름 (Task 툴의 `subagent_type`에 매칭) |
| `description` | string | 메인 에이전트의 자동 위임 판단에 사용. "when to invoke" 명시 필수 |
| `tools` | csv | 허용 툴 제한. 생략 시 부모의 모든 툴 상속. MCP 툴은 `mcp__<server>__<tool>` 형태 |
| `model` | enum | `haiku` / `sonnet` / `opus` / `sonnet[1m]`. 2025년 v2.0.28부터 **동적 모델 선택** 가능 |
| `color` | color | UI 표시용 |

(참고: Claude Code v2.0.28 (2025-10-27)에서 Plan Mode, sub-agent resumption, dynamic model selection이 추가됨 — digitalapplied.com 2025-10)

### 1.4 Task 툴 호출 (병렬 디스패치)

서브에이전트는 **Task 툴**로 호출된다. 메인이 하나의 assistant 턴에 여러 Task 호출을 내보내면 **자동으로 병렬 실행**된다.

```
Task(subagent_type="trend-researcher", prompt="이번주 AI 생산성 툴 트렌드 수집")
Task(subagent_type="blue-ocean-analyst", prompt="지난주 트렌드 리포트 기반 블루오션 3건 선정")
Task(subagent_type="competitor-scanner", prompt="상위 10개 아이디어 각각의 직접 경쟁사 3개 조사")
```

→ 3개가 **동시에** 돌고 각자 독립 컨텍스트에서 최종 요약만 반환.

### 1.5 하네스 매핑

| 하네스 요구 | 매핑 방법 |
|------------|----------|
| **자율성** | 메인 오케스트레이터 프롬프트에 "단계별 서브에이전트를 자동 위임" 규칙 삽입 |
| **병렬성** | 단일 턴에서 N Task 호출 (독립적 아이디어별로 `mvp-builder` N개 병렬) |
| **격리** | 하나의 실패가 다른 MVP 파이프라인을 오염시키지 않음 (각 서브에이전트 별도 컨텍스트) |
| **도구 최소권한** | `tools:` 필드로 각 역할별 최소 권한 (예: `kpi-watcher`는 Read + MCP 분석 도구만) |
| **결과 집계** | 서브에이전트가 `data/<idea_id>/result.json` 파일로 결과 저장 → 메인이 읽어 집계 |

출처: https://medium.com/@sathishkraju/claude-code-subagents-the-complete-guide-to-ai-agent-delegation-d0a9aba419d0, https://subagents.app/, https://github.com/lst97/claude-code-sub-agents, https://www.ksred.com/claude-code-agents-and-subagents-what-they-actually-unlock/

---

## 2. Hooks — 자율 루프 / 게이팅 / 관측성의 핵심

### 2.1 정의

- **Hook**은 Claude Code 라이프사이클의 특정 이벤트에서 **결정적(deterministic)** 으로 실행되는 쉘 명령.
- LLM의 확률적 행동에 **하드 가드레일**을 덧씌우는 메커니즘. "Prompts ask. Hooks enforce."
- 설정 위치: `~/.claude/settings.json`, `.claude/settings.json`, `.claude/settings.local.json`, 엔터프라이즈 정책. 또는 `/hooks` 대화형 에디터.

### 2.2 이벤트 전체 카탈로그 (2025+ / v2.1.64 기준)

공식 hooks 문서의 라이프사이클 다이어그램은 다음 순서를 기술한다 (code.claude.com/docs/id/hooks):

```
SessionStart
  └─ (per-turn loop)
     UserPromptSubmit
     UserPromptExpansion            (슬래시 커맨드 확장)
     ├─ (agentic nested loop)
     │   PreToolUse
     │   PermissionRequest ──▶ PermissionDenied (자동모드 거부 시 사이드 가지)
     │   PostToolUse
     │   PostToolUseFailure
     │   SubagentStart / SubagentStop
     │   TaskCreated / TaskCompleted
     │   └─ (MCP tool 내부)
     │       Elicitation / ElicitationResult
     └─ Stop / StopFailure
  └─ TeammateIdle
  └─ PreCompact / PostCompact
  └─ SessionEnd
(비동기 독립 이벤트들)
  Notification, ConfigChange, InstructionsLoaded,
  CwdChanged, FileChanged, WorktreeCreate, WorktreeRemove
```

### 2.3 하네스에 핵심적인 8개 이벤트

| 이벤트 | 발생 시점 | 하네스 활용 |
|--------|----------|------------|
| `SessionStart` | 세션 시작/이어하기/`/clear` 후 | **프로젝트 상태 주입** (현재 진행 중 MVP 리스트, 지난 KPI, 오늘 우선순위) |
| `UserPromptSubmit` | 사용자가 프롬프트 제출 직후 | 프롬프트 가공/검열/추가 컨텍스트 덧붙이기 |
| `PreToolUse` | 툴 실행 직전 | **권한 게이트** (exit 2로 차단, JSON `{"decision":"ask"}`로 사용자 확인) |
| `PostToolUse` | 툴 실행 성공 후 | 포매터 실행, 테스트 실행, KPI 로깅, Memory MCP 저장 |
| `SubagentStop` | 서브에이전트 완료 시 | **결과 후처리** — 리포트를 상태 DB로 기록, 다음 단계 트리거 |
| `Stop` | Claude가 응답을 끝내려 할 때 | **exit 2 또는 `{"decision":"block"}` → 자율 루프 강제 지속** (Ralph Wiggum) |
| `PreCompact` | 컨텍스트 압축 직전 | 핵심 상태를 파일로 스냅샷 (context 유실 방지) |
| `Notification` | 사용자 입력 대기 등 | Telegram/Slack 알림, macOS `terminal-notifier` |

### 2.4 입출력 스키마

- **stdin**: JSON (예: `{"session_id":"...","tool_name":"Bash","tool_input":{"command":"rm -rf /"}}`)
- **stdout**: 일반 텍스트는 컨텍스트로 주입됨. JSON이면 **구조화된 제어** 가능.
- **exit code**:
  - `0` = 성공, stdout을 모델/사용자에게 표시
  - `2` = **차단** (PreToolUse에서는 deny, Stop에서는 계속 작업 강제)
  - 기타 = 일반 에러

### 2.5 settings.json 예시 — 자율 하네스용

```json
{
  "hooks": {
    "SessionStart": [{
      "hooks": [{
        "type": "command",
        "command": "bash ~/.claude/scripts/inject-portfolio-status.sh"
      }]
    }],
    "PreToolUse": [{
      "matcher": "Bash",
      "hooks": [{
        "type": "command",
        "command": "python3 ~/.claude/scripts/bash-guard.py"
      }]
    }, {
      "matcher": "Write|Edit",
      "hooks": [{
        "type": "command",
        "command": "python3 -c \"import json,sys; p=json.load(sys.stdin)['tool_input'].get('file_path',''); sys.exit(2 if any(b in p for b in ['.env','/secrets/','id_rsa']) else 0)\""
      }]
    }],
    "PostToolUse": [{
      "matcher": "Write|Edit",
      "hooks": [{
        "type": "command",
        "command": "ruff check --fix \"$CLAUDE_TOOL_INPUT_file_path\" 2>&1 || true"
      }]
    }],
    "SubagentStop": [{
      "hooks": [{
        "type": "command",
        "command": "python3 ~/.claude/scripts/record-subagent-result.py"
      }]
    }],
    "Stop": [{
      "hooks": [{
        "type": "command",
        "command": "python3 ~/.claude/scripts/ralph-loop.py"
      }]
    }],
    "Notification": [{
      "hooks": [{
        "type": "command",
        "command": "terminal-notifier -message 'Claude needs input' -title 'Harness'"
      }]
    }]
  }
}
```

### 2.6 "Ralph Wiggum" 자율 루프 패턴

Anthropic 공식 플러그인 `ralph-wiggum`(2025)이 정립한 패턴. Claude Code 플러그인 마켓플레이스에 포함.

```
# Stop 훅 스크립트 (ralph-loop.py 예시)
import json, sys, os, pathlib

state = pathlib.Path(".claude/state/loop.json")
s = json.loads(state.read_text()) if state.exists() else {"iter": 0, "goal": "", "max": 50}

if s["iter"] >= s["max"] or pathlib.Path(".claude/state/DONE").exists():
    sys.exit(0)   # 루프 종료

s["iter"] += 1
state.write_text(json.dumps(s))

# JSON decision control로 계속 작업 유도
print(json.dumps({
  "decision": "block",
  "reason": f"[Ralph loop {s['iter']}/{s['max']}] 목표: {s['goal']}. 진행상황 점검 후 다음 작업 수행. 완료되면 .claude/state/DONE 파일을 만들어라."
}))
sys.exit(0)
```

이 패턴으로 `claude -p "Micro-SaaS 파이프라인을 돌려라"` 단일 명령에서 **수 시간 자율 실행**이 가능하다 (YouTube "How to Run Claude Code For Hours Autonomously").

### 2.7 하네스 매핑

| 하네스 요구 | 매핑 |
|------------|------|
| **자율성** | `Stop` 훅 exit 2 / `{"decision":"block","reason":...}` 재주입 |
| **게이팅** | `PreToolUse` 훅으로 위험 명령/민감 파일 차단, exit 2 또는 `{"decision":"deny"}` |
| **관측성** | `PostToolUse` 훅에서 SQLite/OTEL로 툴호출·토큰·비용 로깅 |
| **상태 영속** | `SessionStart`에서 상태 주입, `PreCompact`에서 스냅샷 저장 |
| **통지** | `Notification`/`Stop` 훅에서 Telegram·Slack·이메일 전송 |

출처: https://claude.com/blog/how-to-configure-hooks, https://code.claude.com/docs/id/hooks, https://www.gend.co/blog/configure-claude-code-hooks-automation, https://www.morphllm.com/claude-code-hooks, https://www.ksred.com/claude-code-hooks-a-complete-guide-to-automating-your-ai-coding-workflow/, https://paddo.dev/blog/ralph-wiggum-autonomous-loops/

---

## 3. Skills (`.claude/skills/<name>/SKILL.md`) — Progressive Disclosure

### 3.1 정의

- **Skill**은 Claude가 **자율적으로 "load"**하는 지식·절차 모듈. 슬래시 커맨드처럼 호출하지 않고, 모델이 `description`을 보고 관련 시 스스로 불러온다.
- Anthropic 공식 공개: 2025-10 "mad Skills" (The Register).
- 저장: `~/.claude/skills/<name>/` (개인) 또는 `.claude/skills/<name>/` (프로젝트).
- Claude.ai(Pro/Max) + Claude Code + API 모두 지원. API에서는 `container.skills` 파라미터로 참조.

### 3.2 Progressive Disclosure (3계층)

| Level | 내용 | 로드 시점 | 크기 상한 | 토큰 예산 |
|-------|------|----------|----------|----------|
| **L1 메타데이터** | YAML frontmatter의 `name`+`description` | **항상 로드** | `description` ≤ 1024자 | ~30 tokens/skill |
| **L2 본문** | SKILL.md 마크다운 본문 | 스킬 트리거 시 | **500 lines** / 5000 words 룰 | ~680 tokens |
| **L3 리소스** | `references/*.md`, `scripts/*.py`, `assets/*` | 본문이 참조할 때만 | 무제한 | 필요시만 |

→ 100개 스킬 설치해도 항상 로드되는 비용은 ~3000 토큰에 불과. 필요한 1-3개 스킬만 전체 본문 로드.

### 3.3 SKILL.md 포맷

```markdown
---
name: mvp-scaffolder
description: 새 Micro-SaaS MVP를 scaffold한다. Next.js 14 + Supabase + Stripe + Tailwind 템플릿을 사용해서 idea.md 파일이 있으면 자동 생성한다. MVP 빌드, 신규 프로젝트 부트스트랩, "Supabase 템플릿 만들어줘" 같은 요청에 반응.
allowed-tools: Read, Write, Edit, Bash, mcp__git-mcp__git_init
---

# MVP Scaffolder

## When to use
- `idea.md` 파일이 프로젝트 루트에 존재할 때
- 사용자가 "새 MVP 만들어" / "새 SaaS 부트스트랩" 요청 시

## Steps
1. `idea.md`에서 product_name, features, pricing_model 추출
2. `scripts/bootstrap.sh <product_name>` 실행 (L3 리소스)
3. `references/supabase-schema.md`의 표준 스키마 적용 (L3 참조)
4. Stripe product 생성 (MCP 또는 API)
5. Vercel 배포 설정

## Gotchas
- `scripts/bootstrap.sh`는 반드시 프로젝트 루트에서 실행.
- Node 20+ 필요. `nvm use 20` 먼저.

자세한 템플릿 구조 → references/template-structure.md
```

### 3.4 Skill vs Sub-agent vs Slash Command

| 비교축 | Skill | Sub-agent | Slash Command |
|--------|-------|-----------|--------------|
| 호출 방식 | 모델이 **자율 판단** | 명시적 Task 툴 호출 | 사용자가 `/cmd` 입력 |
| 컨텍스트 | 메인 에이전트 컨텍스트에 주입 | **별도 격리 컨텍스트** |  메인 컨텍스트 |
| 용도 | "어떻게 하는지" (절차·지식) | "누가 하는지" (역할·격리) | "뭘 하는지" (트리거) |
| 토큰 비용 | L1만 상주, 나머지 lazy | 부모 토큰 소비 없음 | 호출 시만 |

### 3.5 플러그인 마켓플레이스

```
/plugin marketplace add anthropics/skills
/plugin install pdf-editor@anthropics
```

공식 `anthropics/skills` 리포지토리에 `pdf`, `xlsx`, `docx`, `pptx`, `slack-gif` 등.

### 3.6 하네스 매핑

| 하네스 요구 | 매핑 |
|------------|------|
| **지식 재사용** | `.claude/skills/blue-ocean-analysis`, `/skills/kpi-scoring` 등 도메인 스킬 |
| **토큰 효율** | L1만 항상 로드 → 100개 SaaS 분석 스킬 상주 가능 |
| **상태 영속** | L3 `references/learnings/*.md`에 과거 실패 사례 DB |
| **서브 에이전트와 합성** | 서브에이전트가 자기 스킬 탐색 (using-superpowers 스킬 패턴) |

출처: https://deepwiki.com/anthropics/claude-cookbooks/4.1-core-concepts-and-progressive-disclosure, https://www.theregister.com/2025/10/16/anthropic_mad_skills_claude, https://rywalker.com/research/anthropic-skills, https://claudecn.com/en/blog/claude-skills-architecture, https://deepwiki.com/spences10/claude-skills-cli/2.1-progressive-disclosure-architecture

---

## 4. Slash Commands (`.claude/commands/*.md`)

### 4.1 정의

- Markdown 파일이 곧 재사용 가능한 프롬프트 템플릿.
- 파일명 = 커맨드 이름 (`.claude/commands/deploy.md` → `/deploy`).
- `$ARGUMENTS`로 인자 치환.
- 네임스페이스: 서브디렉터리 (`.claude/commands/saas/kill.md` → `/saas:kill`).

### 4.2 포맷 & frontmatter

```markdown
---
description: 특정 MVP의 KPI를 점검하고 iterate/kill 결정 카드를 작성한다
argument-hint: <idea_id>
allowed-tools: Read, Bash, mcp__tavily__tavily_search
model: opus
---

# /saas:decide $ARGUMENTS

당신은 포트폴리오 의사결정자다.
1. `data/$ARGUMENTS/kpi.json` 읽기
2. 지난 30일 신규 가입, 활성, 매출, CAC, churn 추출
3. 아래 룰로 판정:
   - MRR < $100 & 90일 경과 → KILL
   - 주간 활성 유저 < 10 & 60일 경과 → ITERATE(pivot)
   - 위 외 → CONTINUE
4. `data/$ARGUMENTS/decision-YYYYMMDD.md` 작성
5. Memory MCP에 `decision:$ARGUMENTS` 엔티티 생성
```

호출: `/saas:decide idea_042`

### 4.3 Bash / 파일 임베딩

```markdown
!git diff HEAD~1     # 즉시 실행 후 출력 삽입
@data/kpi.json       # 파일 내용 인라인
```

### 4.4 하네스 매핑

| 하네스 요구 | 매핑 |
|------------|------|
| **재현 가능한 단계** | `/saas:research`, `/saas:build`, `/saas:launch`, `/saas:decide` |
| **인자화** | `$ARGUMENTS`로 `idea_id` 넘김 |
| **도구 제약** | `allowed-tools` frontmatter로 각 단계 툴 최소화 |
| **자동 파이프** | headless `claude -p "/saas:research && /saas:decide idea_042"` 패턴 가능 |

출처: https://alchemiststudios.ai/articles/claude-code-slash-commands-guide.html, https://codewithmukesh.com/blog/anatomy-of-the-claude-folder/, https://blog.delanoe-pirard.com/skills-hooks-and-commands-automating-claude-code-2025-c2b1dccf76d4

---

## 5. MCP Servers (Model Context Protocol)

### 5.1 정의 & 전송(transport) 종류

- **MCP**는 Anthropic이 2024년 말 공개한 오픈 프로토콜. "LLM 툴의 USB-C".
- Claude Code는 MCP 클라이언트. 전송: **stdio** (로컬 프로세스), **HTTP/SSE** (원격).
- 설정: `settings.json`의 `mcpServers` 또는 `claude mcp add/list/remove` CLI.

### 5.2 설정 예시

```json
{
  "mcpServers": {
    "tavily":  { "command": "npx", "args": ["-y", "tavily-mcp@latest"], "env": {"TAVILY_API_KEY": "tvly-..."} },
    "memory":  { "command": "npx", "args": ["-y", "@modelcontextprotocol/server-memory"] },
    "playwright": { "command": "npx", "args": ["-y", "@playwright/mcp@latest"] },
    "chrome-devtools": { "command": "npx", "args": ["chrome-devtools-mcp@latest"] },
    "git":     { "command": "uvx", "args": ["mcp-server-git"] },
    "filesystem": { "command": "npx", "args": ["-y", "@modelcontextprotocol/server-filesystem", "/workspace"] },
    "github":  { "url": "https://api.githubcopilot.com/mcp/", "type": "http",
                 "headers": {"Authorization": "Bearer ${GH_TOKEN}"} },
    "notion":  { "command": "npx", "args": ["-y", "@notionhq/notion-mcp-server"],
                 "env": {"NOTION_API_KEY": "secret_..."} },
    "context7": { "command": "npx", "args": ["-y", "@upstash/context7-mcp@latest"] },
    "sequential-thinking": { "command": "npx", "args": ["-y", "@modelcontextprotocol/server-sequential-thinking"] }
  }
}
```

### 5.3 Micro-SaaS 공장을 위한 핵심 MCP 서버 목록 (2025+)

| 목적 | MCP 서버 | 비고 |
|------|---------|------|
| **웹 검색** | `tavily-mcp` | search/extract/crawl/map. 본 하네스 규칙상 유일 허용 |
| **영속 기억** | `@modelcontextprotocol/server-memory` | 엔티티·관계 그래프 |
| **라이브러리 문서** | `@upstash/context7-mcp` | 최신 SDK docs 실시간 조회 |
| **브라우저 자동화** | `@playwright/mcp`, `chrome-devtools-mcp` | 런칭 검증, E2E 테스트 |
| **GitHub** | `api.githubcopilot.com/mcp/` (HTTP) | PR, Issue, repo 관리 |
| **Notion / Docs** | `@notionhq/notion-mcp-server` | 운영 노트, 아이디어 백로그 |
| **Google Workspace** | `workspace-mcp` (DXT) | Gmail, Calendar, Drive, Sheets (런칭 이메일, 세일즈) |
| **DB** | `postgres-mcp`, `supabase-mcp` | MVP 백엔드 직결 |
| **파일시스템** | `@modelcontextprotocol/server-filesystem` | 샌드박스화된 읽기/쓰기 |
| **Sequential Thinking** | `server-sequential-thinking` | 복잡한 분석 체인 |
| **Git** | `mcp-server-git` (Python) | 로컬 repo 조작 |
| **Stripe** | `stripe-mcp` | 결제 생성/환불/대시보드 |
| **Analytics** | `posthog-mcp`, `mixpanel-mcp` | KPI 수집 |

### 5.4 하네스 매핑

| 하네스 요구 | 매핑 |
|------------|------|
| **외부 연결성** | MCP가 "access" 레이어, Skills가 "how" 레이어 (상보) |
| **리트렌치 자유도** | stdio MCP는 버전 업그레이드가 npm/pypi 한 줄 |
| **원격 협업** | HTTP MCP로 팀 공용 서버 (예: 회사 DB) |
| **안전** | `allowed-tools`에 `mcp__<server>__<tool>` 형태로 최소권한 |

출처: https://github.com/modelcontextprotocol/servers, https://mcp.directory/best-mcp-servers, https://blog.n8n.io/best-mcp-servers/

---

## 6. settings.json — 전체 설정 표면

### 6.1 파일 계층 (우선순위 낮음 → 높음)

1. Enterprise policy (`/etc/claude-code/managed-settings.json` 등)
2. `~/.claude/settings.json` (사용자 전역)
3. `.claude/settings.json` (프로젝트, git 커밋 O)
4. `.claude/settings.local.json` (개인 오버라이드, gitignore)

### 6.2 전체 스키마 예시

```json
{
  "model": "claude-sonnet-4-5",
  "permissionMode": "default",

  "permissions": {
    "allow": [
      "Read(**)", "Edit(**)", "Write(**)",
      "Bash(npm run *)", "Bash(pytest *)", "Bash(git *)",
      "mcp__tavily__*", "mcp__memory__*",
      "WebFetch(domain:docs.anthropic.com)"
    ],
    "deny": [
      "Read(.env*)", "Read(**/id_rsa)", "Read(**/*.pem)",
      "Bash(rm -rf *)", "Bash(sudo *)"
    ],
    "ask": [
      "Bash(git push *)", "Bash(gh pr create *)"
    ]
  },

  "env": {
    "CLAUDE_CODE_ENABLE_TELEMETRY": "1",
    "OTEL_EXPORTER_OTLP_ENDPOINT": "http://localhost:4318",
    "OTEL_SERVICE_NAME": "claude-harness",
    "DEBUG": "false"
  },

  "mcpServers": { "...": "§5.2 참조" },
  "hooks":      { "...": "§2.5 참조" },

  "statusLine": {
    "type": "command",
    "command": "bash ~/.claude/scripts/statusline.sh"
  },

  "outputStyle": "Default",

  "includeCoAuthoredBy": true,
  "enableAllProjectMcpServers": false
}
```

### 6.3 permissionMode 4종 (Shift+Tab으로 순환)

| 모드 | 설명 | 하네스 용도 |
|------|------|------------|
| `default` | 민감 도구마다 확인 | 개발 세션 |
| `acceptEdits` | 파일 수정 자동 승인 | 빌드 단계 |
| `plan` | **읽기 전용 계획 모드** | `blue-ocean-analyst`의 초기 조사 단계 |
| `bypassPermissions` | 전부 자동 (위험) | 샌드박스 내 헤드리스 실행 전용 |

### 6.4 statusLine — 실시간 하네스 상태 표시

```bash
#!/usr/bin/env bash
# ~/.claude/scripts/statusline.sh
idea=$(cat .claude/state/current_idea 2>/dev/null || echo "idle")
phase=$(cat .claude/state/phase 2>/dev/null || echo "-")
iter=$(jq -r .iter .claude/state/loop.json 2>/dev/null || echo "0")
cost=$(claude --session-info 2>/dev/null | jq -r .total_cost_usd)
echo "[$idea|$phase|loop#$iter|\$${cost:-0}]"
```

### 6.5 outputStyles

Aug 2025 도입. `/config` → "Preferred output style":
- **Default** — 간결
- **Explanatory** — 설계 근거 설명 포함
- **Learning** — 페어 프로그래밍, `TODO(human)` 블록 삽입

### 6.6 하네스 매핑

permissions은 **deny > ask > allow** 순으로 매치. 하네스는:
- 자율 모드: `bypassPermissions` + `deny`로 안전망
- 인간 검토 모드: `default` + 핵심만 `ask`

출처: https://github.com/FlorianBruniaux/claude-code-ultimate-guide/blob/main/guide/cheatsheet.md, https://tianpan.co/blog/2025-08-21-claude-code-tips, https://introl.com/blog/claude-code-cli-comprehensive-guide-2025, https://dev.to/holasoymalva/the-ultimate-claude-code-guide-every-hidden-trick-hack-and-power-feature-you-need-to-know-2l45

---

## 7. Claude Agent SDK (Python / TypeScript) — 프로그래매틱 오케스트레이션

### 7.1 정체성

- **기존 이름**: Claude Code SDK → **v0.1.0 (2025)부터 Claude Agent SDK**로 리네이밍.
- 설치: `pip install claude-agent-sdk` (Python 3.10+) / `npm install @anthropic-ai/claude-agent-sdk`.
- 내부적으로 Claude Code CLI ≥ 2.0.0을 번들. 프로토콜은 MCP + SDK Control Protocol.

### 7.2 두 가지 API

| API | 상태 | 용도 |
|-----|------|------|
| `query(prompt, options)` | **무상태**, 일회성 | cron, CI, 헤드리스 배치 |
| `ClaudeSDKClient` | **상태 유지**, 다중 턴 | 대화형 봇, Telegram/Discord 인터페이스 |

### 7.3 최소 예제

```python
import anyio
from claude_agent_sdk import query, ClaudeAgentOptions

async def main():
    opts = ClaudeAgentOptions(
        system_prompt={"type": "preset", "preset": "claude_code"},
        allowed_tools=["Read","Write","Bash","mcp__tavily__tavily_search"],
        permission_mode="bypassPermissions",
        max_turns=50,
        model="claude-sonnet-4-5",
        cwd="/workspace/saas-factory",
        mcp_servers={
            "tavily": {"command":"npx","args":["-y","tavily-mcp@latest"],
                       "env":{"TAVILY_API_KEY":"tvly-..."}}
        }
    )
    async for msg in query(prompt="/saas:research && /saas:decide idea_042", options=opts):
        print(msg)

anyio.run(main)
```

> **주의 (breaking change v0.1.0)**: SDK는 기본적으로 Claude Code 시스템 프롬프트를 로드하지 않는다. `system_prompt={"type":"preset","preset":"claude_code"}`로 opt-in 해야 기존 behavior.

### 7.4 핵심 옵션

| 필드 | 의미 |
|------|------|
| `allowed_tools` / `disallowed_tools` | 툴 화이트/블랙리스트 |
| `permission_mode` | default / acceptEdits / plan / bypassPermissions |
| `max_turns` | 루프 상한 (하네스 safety) |
| `hooks` | `{"PreToolUse":[HookMatcher(matcher="Bash",hooks=[callback])]}` |
| `can_use_tool` | 커스텀 권한 콜백 (Python 함수) |
| `mcp_servers` | dict 형태 |
| `agents` | `{"researcher": AgentDefinition(...)}` — 프로그램 내 서브에이전트 |
| `include_partial_messages` | 스트리밍 토큰 |

### 7.5 커스텀 인프로세스 툴

```python
from claude_agent_sdk import tool, create_sdk_mcp_server, ClaudeAgentOptions, query

@tool("compute_kpi", "Compute MRR/CAC/Churn for an idea", {"idea_id": str})
async def compute_kpi(args):
    idea_id = args["idea_id"]
    # DB 쿼리 등 비즈니스 로직
    return {"content":[{"type":"text","text":f"MRR=$1234 CAC=$30 Churn=5%"}]}

server = create_sdk_mcp_server(name="harness-tools", tools=[compute_kpi])
opts = ClaudeAgentOptions(mcp_servers={"harness": server}, allowed_tools=["mcp__harness__compute_kpi"])
```

### 7.6 헤드리스 CLI 모드 (`claude -p`)

SDK 없이 셸만으로:

```bash
# 단일 프롬프트, JSON 출력
claude -p "주간 트렌드 리포트 생성" --output-format json --allowedTools "Read,Write,mcp__tavily__*"

# 스트리밍
claude -p "파이프라인 실행" --output-format stream-json --verbose --include-partial-messages

# 세션 이어가기
sid=$(claude -p "Start research" --output-format json | jq -r .session_id)
claude -p "Focus on idea_042" --resume "$sid"
claude -p "Summarize" --continue

# --bare: system prompt 제외, 원시 모델
claude --bare -p "요약" --allowedTools "Read"

# stdin 파이프
gh pr diff 123 | claude -p "이 PR을 리뷰해" --allowedTools "Read"
```

### 7.7 cron / scheduler 패턴 (자체 구성)

**패턴 A: 외부 cron + headless**

```cron
# crontab -e — 매시간 KPI 수집 & 결정
0 * * * * cd /workspace/saas-factory && /usr/bin/claude -p "/saas:kpi-sweep && /saas:decide-all" --output-format json --permission-mode bypassPermissions >> /var/log/harness.log 2>&1
# 매일 9시 주간 트렌드 리서치 (일 단위 누적, 주간에만 집계)
0 9 * * * cd /workspace/saas-factory && /usr/bin/claude -p "/saas:research" --output-format json >> /var/log/research.log 2>&1
```

**패턴 B: systemd timer**

```ini
# /etc/systemd/system/harness.timer
[Timer]
OnCalendar=hourly
Persistent=true
[Install]
WantedBy=timers.target
```

**패턴 C: Anthropic Routines (2025+ 공식)** — §12 참조.

**패턴 D: Python 스케줄러 + SDK**

```python
from apscheduler.schedulers.asyncio import AsyncIOScheduler
from claude_agent_sdk import query, ClaudeAgentOptions

async def trend_job():
    async for _ in query(prompt="/saas:research", options=OPTS):
        pass

sched = AsyncIOScheduler()
sched.add_job(trend_job, "cron", hour=9)
sched.add_job(kpi_job,  "cron", minute=0)
sched.start()
```

### 7.8 하네스 매핑

| 하네스 요구 | 매핑 |
|------------|------|
| **프로그래매틱 자율성** | SDK + cron/스케줄러 |
| **타입 안전** | `AssistantMessage` / `ToolUseMessage` isinstance 체크 |
| **커스텀 비즈니스 툴** | `@tool` + `create_sdk_mcp_server` (인프로세스) |
| **세션 체크포인트** | `--resume <sid>` 패턴 → 단계별 연속 실행 |
| **비용 관측** | `ResultMessage.total_cost_usd`, `usage.input_tokens/output_tokens` |

출처: https://code.claude.com/docs/en/headless, https://www.mintlify.com/anthropics/claude-agent-sdk-python, https://lobehub.com/nl/skills/waltersumbon-claude-agent-sdk-skill-claude-agent-sdk-python, https://redreamality.com/blog/claude-agent-sdk-python-, https://platform.claude.com/cookbook/claude-agent-sdk-01-the-chief-of-staff-agent

---

## 8. Background Tasks & Long-Running Processes

### 8.1 Bash 툴 `run_in_background`

Anthropic 2025년 도입. Bash 툴에 `run_in_background: true` 파라미터.

```
Bash(command="npm run dev", run_in_background=true)   → task_id 반환
```

조회: 별도 `TaskOutput` 툴 또는 Monitor 툴로 stdout 실시간 스트림.

### 8.2 사용 시나리오

- Dev 서버 기동 후 다른 작업 병행
- 장시간 빌드/테스트 돌리면서 다음 단계 준비
- 실시간 로그 감시 (Claude가 에러 감지 시 자동 수정)

### 8.3 **한계 (v2.1.x 기준, 2026년 초)**

- GitHub issue #25188: **세션 종료/compact 시 background task가 SIGTERM**. 즉 Claude 안에서 시작한 프로덕션 데몬은 죽는다.
- 대안: `nohup`은 불안정. **외부 프로세스 관리자(systemd, pm2, tmux)** 사용 권장.
- issue #27352: task ID 리스팅 툴 부재 (대화 히스토리에서만 참조 가능).

### 8.4 하네스 매핑

| 하네스 요구 | 매핑 |
|------------|------|
| **MVP dev 서버** | `run_in_background` + 짧은 검증 |
| **장시간 프로덕션 데몬** | Claude 외부에서 systemd로 관리, Claude는 상태만 조회 |
| **빌드 & 로그 감시** | background + TaskOutput 폴링 |

출처: https://github.com/anthropics/claude-code/issues/25188, https://github.com/anthropics/claude-code/issues/27352, https://www.threads.com/@boris_cherny/post/DNGzVZCziB1

---

## 9. Memory — CLAUDE.md 계층 / @imports / `/memory`

### 9.1 4계층 메모리 (우선순위 낮 → 높)

1. **Enterprise policy** (조직 관리)
2. `~/.claude/CLAUDE.md` (사용자 전역 선호도)
3. `./CLAUDE.md` (프로젝트 메모리, 팀 공유)
4. `./subdir/CLAUDE.md` (특정 서브디렉터리 컨텍스트)

+ `./.claude/rules/*.md` (모듈형 규칙, CLAUDE.md에서 @import).

### 9.2 Import 문법

CLAUDE.md 내에 `@경로` 형태로 다른 파일을 재귀 포함 (최대 깊이 5).

```markdown
# Micro-SaaS Factory

## 규칙
@.claude/rules/core-workflow.md
@.claude/rules/skills-workflow.md
@.claude/rules/self-improvement.md

## 조건부
@.claude/rules/frontend.md
@.claude/rules/backend-python.md

## 프로젝트 학습
@.learnings/LEARNINGS.md
@.learnings/ERRORS.md
```

### 9.3 실행 중 추가

- `# 이 SaaS는 수익화 우선` 입력 → Claude가 어느 CLAUDE.md에 추가할지 물어보고 저장.
- `/memory` 커맨드 → 에디터로 메모리 파일 열림.
- `/clear` → 세션 컨텍스트 초기화 (CLAUDE.md는 재로드됨).
- `/compact <지시>` → 요약 압축.

### 9.4 하네스 상태 저장 기법 (본 하네스 패턴)

```
.learnings/
├── ERRORS.md          # ERR-YYYYMMDD-NNN
├── LEARNINGS.md       # LRN-YYYYMMDD-NNN
├── FEATURE_REQUESTS.md
└── done-tasks.md
```

+ 승격 규칙(3회 반복 → `.claude/rules/`, 프로젝트 전반 영향 → `CLAUDE.md`, 스킬 특화 → 스킬 Gotchas).

### 9.5 하네스 매핑

| 하네스 요구 | 매핑 |
|------------|------|
| **전역 원칙** | `~/.claude/CLAUDE.md` (예: 한국어 응답, 톤) |
| **프로젝트 아키** | `./CLAUDE.md` (SaaS Factory 규칙) |
| **아이디어별 상태** | `./ideas/<id>/CLAUDE.md` (해당 하위 디렉터리 작업 시 자동 로드) |
| **실수 축적 루프** | `.learnings/` + 승격 워크플로우 (self-improvement.md 참조) |
| **세션 간 지속** | Memory MCP 엔티티와 CLAUDE.md를 이중 저장 |

출처: https://medium.com/@luongnv89/claude-code-memory-teaching-claude-your-projects-dna-45c4beca6121, https://angelo-lima.fr/en/claude-code-context-memory-management/, https://joseparreogarcia.substack.com/p/claude-code-memory-explained

---

## 10. Plan Mode / Output Styles / Extended Thinking

### 10.1 Plan Mode

- **Shift+Tab**으로 permission mode 순환, plan 모드 진입 시 **읽기 전용 분석**만 수행 → 설계안을 사용자에게 제시 → 승인 후 실행 단계로.
- 2025-10 v2.0.28부터 서브에이전트도 Plan Mode 지원.
- SDK: `permission_mode="plan"`.

### 10.2 Output Styles (Aug 2025+)

`/config` → Preferred output style:
- `Default`: 간결
- `Explanatory`: 설계 근거/대안 설명 추가
- `Learning`: pair programming + `TODO(human)` 블록

설정: `settings.json` `outputStyle` 필드.

### 10.3 Extended Thinking

- Claude 3.7 / 4 / 4.5+에서 지원. **Tab** 키로 토글.
- 모델이 내부에서 "thinking" 블록으로 추론.
- API: `thinking: {type:"enabled", budget_tokens: 16000}`.
- Interleaved thinking: 툴 호출 사이에도 thinking 블록 끼어들기 (4.x+).

### 10.4 하네스 매핑

| 모드 | 단계 매핑 |
|------|----------|
| Plan | Phase 2 블루오션 분석 (읽기·추론 집중) |
| Default output + Extended Thinking | Phase 3 MVP 설계 |
| Explanatory | Phase 6 KPI 리포트 작성 (의사결정 근거 명시) |
| `bypassPermissions` + Default | Phase 5 런칭 자동화 |

출처: https://medium.com/towardsdev/mastering-plan-mode-in-claude-code-the-ai-workflow-every-developer-should-use-879a12998865, https://www.anthropic.com/news/visible-extended-thinking, https://platform.claude.com/docs/en/build-with-claude/extended-thinking

---

## 11. Parallel Dispatch & Coordination

### 11.1 세 가지 병렬 패턴

**A. In-turn multi-Task (가장 단순)**
하나의 assistant 턴에 N개 Task 툴 호출을 내보내면 동시 실행. 결과는 각 서브에이전트의 최종 메시지로 돌아옴.

```
# 프롬프트 안에서 (문법이 아니라 호출 의도)
Task(subagent_type="mvp-builder", prompt="idea_041 빌드") 
Task(subagent_type="mvp-builder", prompt="idea_042 빌드")
Task(subagent_type="mvp-builder", prompt="idea_043 빌드")
```

**B. git worktree 병렬 (`using-git-worktrees` 스킬)**
각 서브에이전트가 서로 다른 worktree에서 작업 → 파일 충돌 제거.

```bash
git worktree add ../ideas/idea_041 -b feat/idea_041
# 서브에이전트마다 cwd 다르게 지정
```

**C. Routines 병렬 (클라우드 §12)**
Anthropic 인프라에서 N개 routine 동시 실행. 노트북 꺼져 있어도 OK.

### 11.2 공유 상태 / 메시지 패싱

서브에이전트는 **부모와 텍스트만 교환**. 상태를 여러 서브에이전트가 공유하려면:

| 방법 | 장단 |
|------|------|
| **파일** (`data/<id>/*.json`) | 가장 단순, 버전 관리 가능, 경합시 file lock 필요 |
| **SQLite** (`state.db`) | 트랜잭션 / 조회 강력, 다중 writer 괜찮음 |
| **Memory MCP** | 엔티티·관계. 의미 단위 저장에 적합 |
| **Signal files** (`.claude/state/DONE`) | Stop 훅이 감지해 루프 종료 트리거 |
| **Named pipes / Redis** | 고급, 외부 인프라 |

### 11.3 코디네이션 패턴

```
Orchestrator
├── parallel fan-out: Task × N (독립 MVP)
├── barrier: 모든 SubagentStop 훅이 .done/<id> 생성
├── gather: Orchestrator가 .done/ 파일 N개 확인 후 aggregator 호출
└── SubagentStop 훅 / Stop 훅으로 루프 제어
```

### 11.4 Skills 스킬 맵

- `dispatching-parallel-agents`: 독립 작업 병렬
- `subagent-driven-development`: 의존성 있는 순차 + 코드 리뷰 게이트
- `using-git-worktrees`: 파일 충돌 없이 병렬 개발

출처: https://claudefa.st/blog/guide/agents/sub-agent-best-practices, https://zachwills.net/how-to-use-claude-code-subagents-to-parallelize-development/, https://github.com/obra/superpowers/issues/469

---

## 12. Scheduling — Routines / cron / 외부 스케줄러

### 12.1 Anthropic Routines (공식, 2025+)

Tessl 보도 및 MindStudio, Kanaries 리뷰 (2025-후반):

- **Routines**는 Claude Code 내장 기능으로, 태스크를 cron 또는 GitHub 이벤트 트리거로 **Anthropic 클라우드에서 실행**.
- $20/월 플랜부터. 로컬 노트북 불필요.
- 대시보드 UI: Task prompt + Trigger(cron 또는 이벤트) + attached systems(connectors).
- 실행 결과는 지정된 출력(예: PR 코멘트, Slack, 이메일)으로.
- 권한: Claude Code settings 기반.

**하네스 활용**:
- 매일 9:00 → `/saas:research`
- 매시간 → `/saas:kpi-sweep`
- GitHub push 이벤트 → `/saas:review`

### 12.2 GitHub issue #30649: 로컬 cron 피처 리퀘스트

"There is no native way to schedule a Claude Code session locally". 해결책:
- 외부 cron + `claude -p` (§7.6 패턴 A)
- systemd timer (패턴 B)
- `/loop` 스킬 (인터벌 프롬프트 반복 — 같은 세션 내)
- `/schedule` 스킬 (Routines 관리 UI/CLI)

### 12.3 `/loop` 스킬 (세션 내 반복)

```
/loop 5m /saas:kpi-sweep          # 5분마다 반복
/loop /saas:babysit               # 모델 self-paced
```

세션 종료하면 멈춤. 24/7은 Routines 또는 외부 cron 필요.

### 12.4 하네스 매핑

| 스케줄 요구 | 권장 |
|------------|------|
| 클라우드, 로컬 머신 불필요, 개인용 | **Routines** |
| 기업 인프라 통합, 사내 DB 접근 | **systemd + headless SDK** |
| 동일 세션 내 주기 폴링 | **/loop 스킬** |
| GitHub push 반응 | Routines 또는 GitHub Actions + `claude -p` |

출처: https://tessl.io/blog/anthropic-adds-routines-to-claude-code-for-scheduled-agent-tasks/, https://www.mindstudio.ai/blog/claude-code-routines-scheduled-agents-2/, https://docs.kanaries.net/topics/AICoding/claude-code-routines, https://github.com/anthropics/claude-code/issues/30649

---

## 13. Observability — OpenTelemetry / Logging / Cost

### 13.1 내장 OTEL 지원

Claude Code는 OpenTelemetry traces/metrics/logs를 export한다. 환경변수 기반 설정.

```bash
export CLAUDE_CODE_ENABLE_TELEMETRY=1
export OTEL_EXPORTER_OTLP_PROTOCOL=http/protobuf
export OTEL_EXPORTER_OTLP_ENDPOINT=http://localhost:4318
export OTEL_SERVICE_NAME=claude-harness
export OTEL_RESOURCE_ATTRIBUTES="deployment.environment=prod,idea.id=$IDEA_ID"
# 메트릭만 / 로그만 선택적으로
export OTEL_METRICS_EXPORTER=otlp
export OTEL_LOGS_EXPORTER=otlp
```

수집 항목 (추정):
- 세션 시작/종료
- 각 툴 호출 카운트/레이턴시
- 입력/출력/캐시 토큰
- 비용(USD)
- 서브에이전트 spawn
- 훅 실행 시간

LGTM 스택(Loki/Grafana/Tempo/Mimir) 또는 Datadog, Honeycomb, Jaeger 연동.

### 13.2 스킬: `claude-code-telemetry-enable`, `opentelemetry-observability`

자동 설정 스킬들이 커뮤니티에 존재.

### 13.3 커스텀 관측 — PostToolUse 훅

```python
# ~/.claude/scripts/post-tool-log.py
import json, sys, sqlite3, time
data = json.load(sys.stdin)
conn = sqlite3.connect(".claude/telemetry.db")
conn.execute("""CREATE TABLE IF NOT EXISTS tool_calls
  (ts REAL, session TEXT, tool TEXT, input TEXT, output TEXT, duration_ms REAL)""")
conn.execute("INSERT INTO tool_calls VALUES (?,?,?,?,?,?)",
  (time.time(), data["session_id"], data["tool_name"],
   json.dumps(data["tool_input"])[:4000], json.dumps(data.get("tool_response"))[:4000],
   data.get("duration_ms", 0)))
conn.commit()
```

### 13.4 세션 정보

- `/cost` — 세션 비용
- `/status` — 현재 상태
- SDK: `ResultMessage.total_cost_usd`, `usage`
- `--output-format json`으로 파싱 자동화

### 13.5 하네스 매핑

| 관측 요구 | 매핑 |
|----------|------|
| **비용 캡** | OTEL 메트릭 + Grafana alert → 임계치 초과 시 Routines 자동 중단 |
| **단계별 레이턴시** | span attribute `idea.id`, `phase`, `subagent` |
| **실패율** | `PostToolUseFailure` 훅 카운트 |
| **의사결정 감사** | 모든 Stop·SubagentStop 훅에서 요약 로그 |

출처: https://mcpmarket.com/tools/skills/claude-code-telemetry-enabler-1, https://mcpmarket.com/tools/skills/opentelemetry-observability-2

---

## 14. 플러그인 & 마켓플레이스

### 14.1 Claude Plugin

```
my-plugin/
├── .claude-plugin/
│   └── plugin.json        # 매니페스트
├── agents/*.md            # 서브에이전트
├── skills/*/SKILL.md      # 스킬
├── commands/*.md          # 슬래시 커맨드
└── hooks.json             # 훅
```

설치: `/plugin marketplace add <owner>/<repo>` 후 `/plugin install <name>@<marketplace>`.

### 14.2 유용한 플러그인 / 하네스 참고

- `ralph-wiggum` (공식) — 자율 루프
- `pickle-rick` — PRD-driven 자율 에이전트
- `claude-code-harness` (Chachamaru127) — 25x 빠른 훅
- `superpowers` (obra) — 스킬 오케스트레이션
- `autosearch` — 32채널 딥 리서치
- `awesome-claude-code-toolkit` (rohitg00) — 큐레이션 리스트

### 14.3 하네스 매핑

본 프로젝트의 `.claude/skills/` + `.claude/rules/` + `.claude/agents/` + `.claude/commands/`를 하나의 **내부 플러그인**으로 묶어 `.claude-plugin/plugin.json`을 추가하면 재배포 가능.

출처: https://github.com/Chachamaru127/claude-code-harness, https://github.com/gregorydickson/pickle-rick-claude, https://simonwillison.net/2025/Oct/10/superpowers/, https://github.com/rohitg00/awesome-claude-code-toolkit, https://chris-ayers.com/posts/agent-skills-plugins-marketplace/

---

## 15. 통합 하네스 청사진 — Micro-SaaS Factory

### 15.1 디렉터리 구조

```
saas-factory/
├── CLAUDE.md                  # 최상위 원칙 (한국어, 포트폴리오 전략)
├── .claude/
│   ├── settings.json          # permissions, hooks, mcpServers, OTEL env
│   ├── settings.local.json    # API 키 (gitignore)
│   ├── rules/
│   │   ├── always-loaded/*.md
│   │   └── conditional/*.md
│   ├── agents/
│   │   ├── trend-researcher.md
│   │   ├── blue-ocean-analyst.md
│   │   ├── mvp-builder.md
│   │   ├── sales-strategist.md
│   │   ├── launcher.md
│   │   ├── kpi-watcher.md
│   │   └── decider.md
│   ├── skills/
│   │   ├── blue-ocean-scoring/SKILL.md
│   │   ├── nextjs-supabase-scaffold/SKILL.md
│   │   ├── product-hunt-launch/SKILL.md
│   │   └── iterate-or-kill-matrix/SKILL.md
│   ├── commands/
│   │   ├── saas/research.md
│   │   ├── saas/decide.md
│   │   ├── saas/build.md
│   │   ├── saas/launch.md
│   │   ├── saas/kpi-sweep.md
│   │   └── saas/portfolio-status.md
│   ├── scripts/
│   │   ├── inject-portfolio-status.sh     # SessionStart 훅
│   │   ├── bash-guard.py                  # PreToolUse 훅
│   │   ├── record-subagent-result.py      # SubagentStop 훅
│   │   ├── ralph-loop.py                  # Stop 훅 자율 루프
│   │   ├── post-tool-log.py               # PostToolUse 훅 OTEL
│   │   └── statusline.sh
│   └── state/
│       ├── loop.json
│       ├── current_idea
│       └── phase
├── ideas/
│   └── idea_042/
│       ├── CLAUDE.md          # 아이디어별 컨텍스트
│       ├── kpi.json
│       ├── decisions/
│       └── mvp/               # git worktree
├── research/
│   ├── trends/YYYY-WW.md
│   └── blue-ocean/<id>.md
├── .learnings/
│   ├── ERRORS.md
│   ├── LEARNINGS.md
│   ├── FEATURE_REQUESTS.md
│   └── done-tasks.md
└── telemetry.db               # PostToolUse 로그
```

### 15.2 실행 레이어

**일일 cron (crontab 또는 systemd timer):**
```cron
0 9 * * *  cd /saas-factory && claude -p "/saas:research"                  --permission-mode bypassPermissions >> logs/research.log 2>&1
0 * * * *  cd /saas-factory && claude -p "/saas:kpi-sweep"                 --permission-mode bypassPermissions >> logs/kpi.log 2>&1
0 10 * * 1 cd /saas-factory && claude -p "/saas:portfolio-status"          --permission-mode bypassPermissions >> logs/portfolio.log 2>&1
0 3 * * *  cd /saas-factory && claude -p "/saas:decide-all"                --permission-mode default >> logs/decide.log 2>&1
```

**오케스트레이터 (SDK, 아이디어 발견 시 즉시 병렬 빌드):**
```python
async def orchestrate_new_ideas():
    new_ideas = load_new_ideas_from_memory_mcp()
    tasks = []
    for idea in new_ideas[:3]:   # 동시 3개까지
        tasks.append(query(
            prompt=f"/saas:build {idea['id']}",
            options=ClaudeAgentOptions(
                permission_mode="bypassPermissions",
                cwd=f"ideas/{idea['id']}/mvp",
                max_turns=80,
                model="claude-sonnet-4-5",
                agents={...},
                mcp_servers=MCP,
                hooks={"Stop":[HookMatcher(hooks=[ralph_loop])]},
            )))
    await anyio.gather(*tasks)
```

### 15.3 단계 ↔ 프리미티브 매핑

| Phase | Sub-agent | Skill | Command | MCP | Hook |
|-------|-----------|-------|---------|-----|------|
| 1. 트렌드 리서치 | `trend-researcher` | `blue-ocean-scoring` | `/saas:research` | tavily, memory, reddit | SessionStart 주입 |
| 2. 블루오션 분석 | `blue-ocean-analyst` | `blue-ocean-scoring` | — | memory, sequential-thinking | Plan mode 강제 |
| 3. MVP 빌드 | `mvp-builder` | `nextjs-supabase-scaffold` | `/saas:build` | git, playwright, filesystem | PostToolUse 테스트 |
| 4. 세일즈 전략 | `sales-strategist` | — | — | tavily, notion, gmail | — |
| 5. 런칭 | `launcher` | `product-hunt-launch` | `/saas:launch` | playwright, gmail, github | Notification |
| 6. KPI 수집 | `kpi-watcher` | — | `/saas:kpi-sweep` | posthog, stripe, supabase | PostToolUse OTEL |
| 7. Iterate/Kill | `decider` | `iterate-or-kill-matrix` | `/saas:decide` | memory | SubagentStop 상태 업데이트 |

### 15.4 자율 루프 조합 예

```
[cron 9:00] claude -p "/saas:research"
   └─ SessionStart 훅: 포트폴리오 상태 주입
   └─ trend-researcher 서브에이전트 (Task)
        └─ tavily_search × N
        └─ create_entities (memory MCP)
   └─ blue-ocean-analyst 서브에이전트 (Task, plan mode)
        └─ score + 상위 3개 선정
   └─ new-ideas.json 생성
   └─ Stop 훅: 새 아이디어 있으면 SDK 오케스트레이터 호출 (외부 프로세스)
[즉시] orchestrator.py → query × 3 (병렬 MVP 빌드)
   └─ mvp-builder × 3 (각 git worktree)
        └─ PreToolUse 훅: .env 접근 차단
        └─ run_in_background으로 dev 서버
        └─ playwright MCP로 smoke test
        └─ SubagentStop 훅: ideas/<id>/build.json 업데이트
   └─ 성공한 것만 /saas:launch 트리거
[cron 매시] claude -p "/saas:kpi-sweep"
   └─ kpi-watcher → stripe + posthog MCP → telemetry.db
[cron 매일 03:00] claude -p "/saas:decide-all"
   └─ decider → iterate-or-kill-matrix 스킬
   └─ 결정에 따라 KILL 아이디어는 git archive, ITERATE는 새 스프린트 생성
```

---

## 16. 보안 / 안전 체크리스트

1. `permissions.deny`에 민감 파일 (`.env*`, `*.pem`, `id_rsa`, `credentials.json`, `firebase-adminsdk-*.json`) 반드시 등록.
2. `PreToolUse` 훅에서 `rm -rf /`, `sudo`, `curl | bash` 등 차단.
3. `--no-verify`, `--force`, `git push --force main` 금지 (훅 + 규칙 이중 방어).
4. MCP 서버는 최소권한 토큰 발급, read-only 스코프 우선.
5. Routines의 connectors 범위 주의 (organization-wide Gmail 등 위험).
6. `bypassPermissions`는 샌드박스 환경(Docker, worktree)에서만.
7. OTEL로 비용 cap 모니터 → 임계 초과 시 외부 프로세스가 Routines disable.
8. 스킬/플러그인 설치 시 scripts/ 내 코드 리뷰 필수 (Skill도 supply chain 리스크).

---

## 17. 2025+ 최신 이슈·트렌드 요약

- **v2.0.28 (2025-10-27)**: Plan Mode, sub-agent resumption, dynamic model selection.
- **v2.1.64**: 3개 미공개 훅 발견 (커뮤니티 리포트) — 진화 속도가 빠르므로 훅 카탈로그는 매 분기 재확인 필요.
- **Routines**: 클라우드 스케줄 에이전트 정식 출시.
- **Skills 정식**: 2025-10 "Mad Skills" 공개, API `container.skills` 파라미터 + CLI 지원.
- **Memory**: `/memory` 커맨드 UI 개선, `@import` 최대 깊이 5 명시.
- **Plugin marketplace**: `/plugin marketplace add` 공식화, anthropics/skills 마켓.
- **SDK 리네임**: claude-code-sdk → claude-agent-sdk v0.1.0 (breaking: system prompt opt-in).
- **Background tasks 이슈**: 세션 종료 시 SIGTERM, 프로덕션 데몬은 외부 관리.
- **연구 논문**: arXiv "Dive into Claude Code: The Design Space of Today's and Future AI Agent Systems" — 아키텍처 레퍼런스.

---

## 18. 참고 문헌 (전체)

### 공식
- https://code.claude.com/docs/id/hooks
- https://code.claude.com/docs/en/headless
- https://claude.com/blog/how-to-configure-hooks
- https://www.anthropic.com/news/visible-extended-thinking
- https://platform.claude.com/docs/en/build-with-claude/extended-thinking
- https://platform.claude.com/cookbook/claude-agent-sdk-01-the-chief-of-staff-agent
- https://www.mintlify.com/anthropics/claude-agent-sdk-python
- https://www.mintlify.com/anthropics/claude-agent-sdk-python/api/query
- https://github.com/modelcontextprotocol/servers
- https://github.com/anthropics/claude-code (issues #25188, #27352, #30649, #1045, #10808)
- https://arxiv.org/html/2604.14228v1

### 커뮤니티 심화
- https://medium.com/@sathishkraju/claude-code-subagents-the-complete-guide-to-ai-agent-delegation-d0a9aba419d0
- https://www.ksred.com/claude-code-agents-and-subagents-what-they-actually-unlock/
- https://www.ksred.com/claude-code-hooks-a-complete-guide-to-automating-your-ai-coding-workflow/
- https://www.gend.co/blog/configure-claude-code-hooks-automation
- https://www.morphllm.com/claude-code-hooks
- https://paddo.dev/blog/ralph-wiggum-autonomous-loops/
- https://deepwiki.com/anthropics/claude-cookbooks/4.1-core-concepts-and-progressive-disclosure
- https://deepwiki.com/spences10/claude-skills-cli/2.1-progressive-disclosure-architecture
- https://claudecn.com/en/blog/claude-skills-architecture
- https://rywalker.com/research/anthropic-skills
- https://www.theregister.com/2025/10/16/anthropic_mad_skills_claude
- https://medium.com/@quanap5/claude-code-progressive-disclosure-insights-from-my-learning-5244bc9864aa
- https://levelup.gitconnected.com/a-mental-model-for-claude-code-skills-subagents-and-plugins-3dea9924bf05
- https://codewithmukesh.com/blog/anatomy-of-the-claude-folder/
- https://alchemiststudios.ai/articles/claude-code-slash-commands-guide.html
- https://introl.com/blog/claude-code-cli-comprehensive-guide-2025
- https://dev.to/holasoymalva/the-ultimate-claude-code-guide-every-hidden-trick-hack-and-power-feature-you-need-to-know-2l45
- https://tianpan.co/blog/2025-08-21-claude-code-tips
- https://tessl.io/blog/anthropic-adds-routines-to-claude-code-for-scheduled-agent-tasks/
- https://www.mindstudio.ai/blog/claude-code-routines-scheduled-agents-2/
- https://docs.kanaries.net/topics/AICoding/claude-code-routines
- https://www.mindstudio.ai/blog/claude-code-agentic-workflow-patterns-3/
- https://medium.com/@luongnv89/claude-code-memory-teaching-claude-your-projects-dna-45c4beca6121
- https://angelo-lima.fr/en/claude-code-context-memory-management/
- https://joseparreogarcia.substack.com/p/claude-code-memory-explained
- https://hackernoon.com/the-complete-guide-to-ai-agent-memory-files-claudemd-agentsmd-and-beyond
- https://amitray.com/claude-md-vs-agents-md-memory-md-skills-md-context-md-guide-2026/
- https://simonwillison.net/2025/Oct/10/superpowers/
- https://claudefa.st/blog/guide/agents/sub-agent-best-practices
- https://zachwills.net/how-to-use-claude-code-subagents-to-parallelize-development/
- https://lobehub.com/nl/skills/waltersumbon-claude-agent-sdk-skill-claude-agent-sdk-python
- https://redreamality.com/blog/claude-agent-sdk-python-
- https://mcpmarket.com/tools/skills/claude-code-telemetry-enabler-1
- https://mcpmarket.com/tools/skills/opentelemetry-observability-2
- https://chris-ayers.com/posts/agent-skills-plugins-marketplace/
- https://www.digitalapplied.com/blog/claude-code-subagents-digital-marketing-guide
- https://www.threads.com/@boris_cherny/post/DNGzVZCziB1
- https://github.com/VILA-Lab/Dive-into-Claude-Code
- https://github.com/Chachamaru127/claude-code-harness
- https://github.com/gregorydickson/pickle-rick-claude
- https://github.com/rohitg00/awesome-claude-code-toolkit
- https://github.com/ComposioHQ/awesome-claude-plugins
- https://github.com/obra/superpowers
- https://github.com/iamrajiv/claude-code-hook-templates
- https://blog.n8n.io/best-mcp-servers/
- https://mcp.directory/best-mcp-servers
- https://agenticengineer.com/the-only-claude-code-competitor

---

**문서 버전**: 2026-04-24 기준. Claude Code 진화 속도를 고려해 **분기 1회** (Routines/훅/스킬 변동 체크) 업데이트 권장.
