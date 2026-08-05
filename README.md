# Agent Model Optimizer

AI 코딩 에이전트를 위한 **작업별 모델 라우팅** 설정 스킬입니다.

**Cursor Agent Skill**로 동작하며, 사용 중인 도구에 맞는 설정 파일을 생성합니다. 서브에이전트와 위임 작업이 작업 성격에 맞는 모델 등급(tier)을 쓰도록 구성합니다. 탐색·셸은 빠른 모델, 구현·테스트는 균형 모델, 리뷰·디버깅은 사고형 모델, 보안·아키텍처는 최고 등급 모델로 위임합니다.

**지원 도구:** Cursor · Claude Code · Codex · Windsurf

## 하는 일

- **작업 유형**을 **능력 등급**(`fast` ~ `high-thinking`)으로 매핑 (단일 라우팅 매트릭스 기준)
- 등급을 도구별 실제 모델 ID로 변환 (Claude `haiku`/`sonnet`/`opus`, Cursor `composer-2.5-fast` 등)
- **사용 중인 도구의 파일만** 생성. 안 쓰는 도구 설정은 만들지 않음
- 기본 에이전트 제공: `explorer`, `reviewer`, `tester` (+ 선택: `security-auditor`, `architect`, `docs-writer`)
- 기존 설정 존중: **병합 / 덮어쓰기 / 건너뛰기 / 필드 병합**(`model:`만) 중 선택

## 보장하지 않는 것

라우팅 효과는 워크플로, 서브에이전트 호출 빈도, 작업 난이도에 따라 달라집니다. 이 스킬은 **작업 유형에 맞는 모델 능력을 매칭하도록 도울 뿐**, 특정 비용 절감이나 품질 결과를 보장하지 않습니다.

## 도구별 생성 파일

| 도구 | 생성물 |
|------|--------|
| **Cursor** | `.cursor/rules/model-routing.mdc`, `.cursor/agents/*.md` |
| **Claude Code** | `.claude/agents/*.md`, `CLAUDE.md` (라우팅 섹션) |
| **Codex** | `AGENTS.md` (에이전트 섹션) |
| **Windsurf** | `.windsurfrules` (라우팅 가이드) |

## 시작하기

1. 이 폴더를 `~/.cursor/skills/agent-model-optimizer/`에 복사합니다 (또는 리포를 클론).
2. Cursor에서 이렇게 요청합니다:
   > *"agent-model-optimizer 스킬로 이 프로젝트 모델 라우팅 설정해줘"*
3. 도구(가능하면 자동 감지), 스코프(프로젝트 vs 사용자), 프로파일을 확인합니다:
   - `budget`: 낮은 등급 선호
   - `balanced`: 기본값 (권장)
   - `quality`: 높은 등급 선호
4. 기존 설정이 있으면 충돌 정책을 선택합니다.
5. 생성된 라우팅 요약 표를 확인합니다.

## 기본 라우팅

| 에이전트 | 작업 | 등급 |
|----------|------|------|
| `explorer` | 코드베이스 탐색 | fast |
| `reviewer` | 코드 리뷰 | balanced-thinking |
| `tester` | 테스트 | balanced |
| `security-auditor` | 보안 감사 | high-thinking |
| `architect` | 아키텍처·마이그레이션 | high-thinking |
| `docs-writer` | 문서 작성 | fast |

내장 서브에이전트(Cursor의 `explore`, `shell`, `bugbot`)는 생성된 rule에 사용 시점이 정리됩니다. 모델은 제품 기본값을 따릅니다.

## 리포 구성

```
SKILL.md                    # 스킬 워크플로 (여기서 시작)
references/
  routing-matrix.md         # 작업 → 등급 (정책은 여기서 수정)
  model-catalog.md          # 등급 → 모델 ID (모델 바뀌면 여기서 수정)
  claude-code.md, cursor.md, codex.md, windsurf.md
templates/<도구>/           # {{TIER_*}} 자리표시자가 들어간 템플릿
DESIGN.md                   # 아키텍처·유지보수 가이드
```

## 커스터마이즈

| 목적 | 수정 파일 |
|------|-----------|
| 작업별 등급 변경 | `references/routing-matrix.md` |
| 공급자 신모델 반영 후 모델 ID 갱신 | `references/model-catalog.md` |
| 에이전트 프롬프트·구조 변경 | `templates/<도구>/` |

스킬 리포를 수정한 뒤 스킬을 다시 실행하면 프로젝트 설정을 재생성할 수 있습니다.

## 문서

- [DESIGN.md](./DESIGN.md): 아키텍처, 워크플로, 충돌 정책

## 라이선스

미정
