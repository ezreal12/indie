# indie

Claude Code 기반 에이전트 개발 하네스(Harness v2)와 Micro-SaaS·글로벌 리서치 자료를 함께 관리하는 개인 작업 저장소입니다.

Last updated: 2026-12-20

## 주요 기능/용도

- **Harness v2 에이전트 루프** — `/plan` → `/generate` → `/qa` → `/audit` 슬래시 커맨드와 `planner`, `generator`, `evaluator-*`, `harness-auditor` 서브에이전트 정의 (`.claude/commands/README.md`, `.claude/agents/`).
- **규칙·스킬·훅** — 작업 규칙(`.claude/rules/always-loaded/`, `.claude/rules/conditional/`), 스킬 모음(`.claude/skills/`), bash/python 훅 스크립트(`.claude/hooks/`), 프로젝트 설정(`.claude/settings.json`).
- **파일 기반 상태 공유** — `.claude/state/` 에 `progress.json`, `shared-todos.json`, 스키마, 세션 기록을 두고 규약은 `.claude/state/README.md` 에 정리.
- **자가 개선 채널** — 에이전트 실수/학습 기록(`.learnings/`)과 `CLAUDE.md`·규칙 개선 제안(`proposals/`). `harness-auditor` 는 `proposals/` 에만 작성하고 규칙 파일은 직접 수정하지 않는다.
- **리서치 자료** — 글로벌 리서치 스택 설계(`research/research-stack-design.md`), Phase 1 조사 노트(`research/phase1/`), API 키 발급 가이드(`research/auth-setup.md`).
- **MCP 서버 설정** — `.mcp.json` 에 `sequential-thinking`, `context7`, `git-mcp`, `memory`, `chrome-devtools`, `playwright` 서버를 정의.

## 사용법

이 디렉터리를 Claude Code 로 열면 `CLAUDE.md` 가 `.claude/rules/` 규칙과 `.learnings/` 기록 절차를 안내합니다.

슬래시 커맨드 선택 기준은 `.claude/commands/README.md` 의 결정 트리를 따릅니다.

- `/plan` — Planner 에이전트로 Sprint Contract 협상
- `/generate` — Generator 에이전트로 계약 구현
- `/qa` — Evaluator-aggregator 로 QA 통합 실행
- `/audit` — `harness-audit.sh` 로 harness 규칙 준수 감사
- 그 외 `/wake`, `/observe`, `/propose-rule`, `/speckit-*`, `/amplifier:*` 커맨드 정의가 `.claude/commands/` 에 있음

초기 상태 확인 스크립트는 `init.sh` 입니다.

```bash
bash init.sh
```

`init.sh` 는 `.claude/` 하위 디렉터리와 `CLAUDE.md`, `.claude/settings.json`, `.claude/state/progress.json` 존재를 검사하고, `progress.json` 의 `current_sprint` 가 `null` 이면 `bootstrap` 으로 채웁니다. bash 와 `jq` 가 필요합니다.

## 저장소 구조

```text
.
├── CLAUDE.md                 # 프로젝트 규칙 요약 (규칙 파일 참조)
├── init.sh                   # .claude/ 구조 확인 및 progress.json 초기화
├── .mcp.json                 # MCP 서버 설정
├── .claude/
│   ├── agents/               # planner, generator, evaluator-*, harness-auditor
│   ├── commands/             # 슬래시 커맨드 및 결정 트리 README
│   ├── docs/                 # Agent Teams 참조 문서
│   ├── hooks/                # PreToolUse/PostToolUse/Stop 등 훅 스크립트
│   ├── mapping/              # 개념·원칙·실패 패턴 매핑 표
│   ├── rules/                # always-loaded / conditional 규칙
│   ├── scripts/              # harness 감사·토큰 측정 등 보조 스크립트
│   ├── skills/               # SKILL.md 기반 스킬 모음
│   ├── state/                # progress.json, shared-todos.json, schemas, sessions
│   └── settings.json         # 권한(permissions)과 훅(hooks) 설정
├── .learnings/               # ERRORS, LEARNINGS, FEATURE_REQUESTS, done-tasks
├── .memory/memory.jsonl      # Memory MCP 저장 데이터
├── proposals/                # 규칙 개선 제안 위치
└── research/                 # 리서치 설계서, Phase 1 조사 노트, API 설정 가이드
```

## 요구사항/주의사항

- Claude Code 프로젝트 설정 구조입니다. 훅은 bash 스크립트이며 `$CLAUDE_PROJECT_DIR` 기준 경로로 호출됩니다.
- `.mcp.json` 의 서버들은 `npx` 로 실행되며, `memory` 서버의 `MEMORY_FILE_PATH` 는 `/home/heesu/indie/.memory/memory.jsonl` 로 고정되어 있어 다른 환경에서는 경로를 수정해야 합니다.
- `.claude/settings.json` 은 `src/**`, `lib/**`, `app/**`, `.env*`, `secrets/**` 읽기와 `.env*`, `secrets/**` 쓰기, `CLAUDE.md`·`.claude/rules/**` 편집을 차단합니다.
- `.env` 등 민감 파일은 `.gitignore` 대상입니다. `research/auth-setup.md` 는 API 키를 프로젝트 루트 `.env` 에 두는 절차를 안내하므로 키를 커밋하지 마세요.
- `init.sh` 가 안내하는 `setup-claude-env.sh` 는 이 저장소에 포함되어 있지 않습니다. 또한 git 은 빈 디렉터리를 추적하지 않으므로 클론 직후에는 `init.sh` 가 검사하는 일부 `state/` 하위 디렉터리가 없을 수 있습니다.
- `research/research-stack-design.ko-biased.bak.md` 는 구버전(v1.0) 보관 파일입니다.
