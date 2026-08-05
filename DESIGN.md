# Agent Model Optimizer: 설계 문서

> **상태:** v1 구현 완료
> **최종 수정:** 2026-06-24
> **언어 정책:** 리포와 생성물의 한글 설명·프롬프트는 한글. 기계값(모델 ID, frontmatter 키, tier 키, 경로, `{{TIER_*}}`)은 보존. 사용자에게는 사용자의 언어로 응답.

---

## 1. 개요

### 1.1 목적

Agent Model Optimizer는 **Cursor Agent Skill**(이자 배포용 템플릿 팩)로, AI 코딩 도구에서 **작업 성격에 맞는 모델 라우팅**을 설정하도록 돕는다. 도구별 설정 파일을 생성해 부모 에이전트와 서브에이전트가 각 작업에 맞는 모델 등급을 쓰게 한다. 모든 위임 작업을 가장 강력한(그리고 가장 비싼) 모델로 돌리는 흔한 기본값을 피하는 것이 핵심이다.

### 1.2 문제

대부분의 사용자는 둘 중 하나다:

- 모든 서브에이전트 작업을 하나의 프리미엄 모델로 돌리거나,
- 서브에이전트를 `inherit` / 기본값으로 두어 대개 부모 세션 모델로 해석되게 둔다.

두 패턴 모두 최대 추론 깊이가 필요 없는 작업(탐색, 셸 명령, 단순 리팩터)에 토큰을 낭비하는 한편, 사용자가 무턱대고 전부 낮추면 정말 어려운 작업(보안 감사, 복잡한 마이그레이션)에는 능력이 부족해진다.

### 1.3 해법

단일 **라우팅 매트릭스**(작업 유형 → 능력 등급)를 각 도구의 네이티브 설정 포맷으로 번역한다:

| 도구 | 주요 출력 |
|------|-----------|
| Claude Code | `.claude/agents/*.md`, `CLAUDE.md` 가이드 |
| Cursor | `.cursor/rules/model-routing.mdc`, `.cursor/agents/*.md` |
| Codex | `AGENTS.md` 또는 `instructions.md` |
| Windsurf | `.windsurfrules` |

### 1.4 포지셔닝 (메시징)

**쓸 표현:**

- "각 작업 유형을 적절한 모델 등급으로 라우팅한다."
- "모델 능력을 작업 난이도에 맞춘다."
- "가벼운 서브에이전트 작업의 불필요한 지출을 줄인다."
- "더 깊은 추론이 필요한 작업에 프리미엄 모델을 아껴 쓴다."

**피할 표현:**

- 절감 배수 보장 ("5배 저렴", "80% 절약").
- 품질 보장 ("품질 손실 없음").
- 카탈로그 계층 없이 시효성 있는 모델 조언을 템플릿에 박아 넣는 것.

절감과 품질 트레이드오프는 **워크플로, 코드베이스 규모, 서브에이전트 호출 빈도에 따라 달라진다.** 스킬은 라우팅을 권장할 뿐 결과를 약속하지 않는다.

---

## 2. 설계 원칙

1. **단일 진실 원천**: 작업 → 등급 매핑은 한 파일에 산다. 플랫폼 파일은 그 투영이다.
2. **점진적 공개**: `SKILL.md`는 짧게 유지하고, 세부는 `references/`에 둔다.
3. **한 번에 도구 하나**: 사용자가 안 쓰는 도구의 설정은 만들지 않는다.
4. **묻기 전에 추론**: 워크스페이스에서 도구와 기존 설정을 감지하고, 애매할 때만 묻는다.
5. **등급과 모델 ID 분리**: 등급은 안정적이고, 모델 슬러그는 독립적으로 갱신할 수 있는 카탈로그에 둔다.
6. **기존 설정 존중**: 병합 / 덮어쓰기 / 건너뛰기 정책. 사용자 커스터마이즈를 말없이 파괴하지 않는다.
7. **안정적 기계값, 현지화된 UX**: tier 키·모델 ID·경로는 보존하고, 설명·프롬프트·요약은 사용자의 언어로.

---

## 3. 리포 구조

```
agent-model-optimizer/
├── SKILL.md                         # 스킬 진입점 (워크플로만, 500줄 미만)
├── README.md                        # GitHub 개요 (한글)
├── DESIGN.md                        # 이 문서
│
├── references/
│   ├── routing-matrix.md            # 작업 유형 → 능력 등급 (정본)
│   ├── model-catalog.md             # 등급 → 도구별 모델 ID
│   ├── claude-code.md               # Claude Code에서 등급 표현법
│   ├── cursor.md                    # Cursor에서 등급 표현법
│   ├── codex.md                     # Codex에서 등급 표현법
│   └── windsurf.md                  # Windsurf에서 등급 표현법
│
└── templates/
    ├── claude-code/
    │   ├── agents/
    │   │   ├── explorer.md
    │   │   ├── reviewer.md
    │   │   └── tester.md
    │   └── CLAUDE.md.partial          # CLAUDE.md에 병합할 스니펫
    ├── cursor/
    │   ├── rules/
    │   │   └── model-routing.mdc
    │   └── agents/
    │       ├── explorer.md
    │       ├── reviewer.md
    │       └── tester.md
    ├── codex/
    │   └── AGENTS.md.partial
    └── windsurf/
        └── windsurfrules.partial
```

### 3.1 파일별 책임

| 파일 | 역할 | 갱신 시점 |
|------|------|-----------|
| `SKILL.md` | 오케스트레이션 워크플로 | 워크플로 변경 시 |
| `routing-matrix.md` | 작업 분류·등급 규칙 | 새 작업 유형·등급 정책 변경 시 |
| `model-catalog.md` | 플랫폼별 구체 모델 슬러그 | 공급자 신모델 출시 시 |
| `references/<도구>.md` | 플랫폼 매핑 노트 | 도구 설정 포맷 변경 시 |
| `templates/<도구>/` | 자리표시자 기반 출력 골격 | 템플릿 구조 변경 시 |

---

## 4. 핵심 구성요소

### 4.1 라우팅 매트릭스 (`references/routing-matrix.md`)

**작업 유형** → **능력 등급**의 정본 매핑. 플랫폼 무관.

#### 능력 등급

| 등급 | 의도 | 대표 작업 |
|------|------|-----------|
| `fast` | 저지연·저비용, 기계적이거나 읽기 위주 | 파일 검색, glob/grep 탐색, 셸/CI 실행, 단순 편집 |
| `balanced` | 대부분 코딩 작업의 기본 | 구현, 리팩터링, 코드 리뷰, 테스트 작성 |
| `balanced-thinking` | 코딩 + 중간 정도 추론 | PR 리뷰, 까다로운 버그 디버깅, API 설계 |
| `high-thinking` | 깊은 추론, 높은 비용이 정당함 | 보안 감사, 아키텍처 결정, 복잡한 마이그레이션 |
| `inherit` | 부모 세션 모델에 맞춤 | 메인 대화 맥락에 강하게 묶인 작업 |

#### 기본 작업 → 등급 매핑

| 작업 유형 | 등급 | 근거 |
|-----------|------|------|
| 코드베이스 탐색 | `fast` | 읽기/검색이 지배적, 프리미엄 추론 거의 불필요 |
| 셸 / CI / 스크립트 작업 | `fast` | 결정적 단계, 실패가 출력에 드러남 |
| 일상 구현 | `balanced` | 표준 코딩, 품질 중요하나 깊이는 대체로 중간 |
| 테스트 작성·수정 | `balanced` | 패턴 따라가기, 가끔 엣지 케이스 |
| 코드 리뷰 | `balanced-thinking` | 판단 필요, 완전 프리미엄은 과함 |
| 디버깅 | `balanced-thinking` | 가설 기반, 깊이는 버그 난이도에 비례 |
| 보안 리뷰 | `high-thinking` | 놓친 취약점(false negative) 비용이 큼 |
| 아키텍처 / 마이그레이션 계획 | `high-thinking` | 다중 파일 추론, 긴 호흡 |
| 문서 / 주석 (비핵심) | `fast` 또는 `balanced` | 사용자 프로파일이 선택 |

#### 사용자 프로파일 (등급 편향)

프로파일은 매트릭스 안에서 등급 선택을 조정할 뿐, 대체하지 않는다.

| 프로파일 | 동작 |
|----------|------|
| `budget` | 두 등급이 다 합당할 때 한 등급 낮춤 (예: 리뷰 → `balanced-thinking` 대신 `balanced`) |
| `balanced` | 기본 매트릭스 그대로 |
| `quality` | 트레이드오프가 애매할 때 한 등급 높임 |

### 4.2 모델 카탈로그 (`references/model-catalog.md`)

각 등급을 **플랫폼별 모델 식별자**로 매핑한다. 템플릿은 자리표시자를 쓰고, 스킬이 생성 시점에 값을 치환한다.

#### 자리표시자 규약

```
{{TIER_FAST}}
{{TIER_BALANCED}}
{{TIER_BALANCED_THINKING}}
{{TIER_HIGH_THINKING}}
```

#### 카탈로그 형태 예시 (예시일 뿐, 공급자 신모델에 맞춰 갱신)

| 등급 | Claude Code | Cursor (Task / agents) | Codex | Windsurf |
|------|-------------|------------------------|-------|----------|
| `fast` | `haiku` | `composer-2.5-fast` | `gpt-5.5-medium` | *(도구별)* |
| `balanced` | `sonnet` | `claude-4.6-sonnet-medium-thinking` | `gpt-5.5-medium` | *(도구별)* |
| `balanced-thinking` | `sonnet` | `claude-4.6-sonnet-medium-thinking` | `gpt-5.3-codex` | *(도구별)* |
| `high-thinking` | `opus` | `claude-opus-4-8-thinking-high` | `gpt-5.3-codex` | *(도구별)* |

> **유지보수 규칙:** 모델이 폐기되면 `model-catalog.md`**만** 갱신하고, 템플릿이 여전히 유효한 ID로 렌더되는지 확인한다.

### 4.3 기본 에이전트 카탈로그

모든 도구 템플릿 세트에 3개의 시작 서브에이전트가 들어간다. 사용자는 스킬 실행 중 더 추가할 수 있다.

| 에이전트 | 작업 유형 | 기본 등급 | 도구 강조점 |
|----------|-----------|-----------|-------------|
| `explorer` | 코드베이스 탐색 | `fast` | 읽기 전용 / 검색 |
| `reviewer` | 코드 리뷰 | `balanced-thinking` | 읽기, diff 인지 |
| `tester` | 테스트 작성·수정 | `balanced` | 읽기, 테스트 작성 |

선택 확장 (워크플로 중 제안, 기본 생성 아님):

- `security-auditor` → `high-thinking`
- `architect` → `high-thinking`
- `docs-writer` → `fast` 또는 `balanced`

---

## 5. 스킬 워크플로 (`SKILL.md`)

`disable-model-invocation: true`: 이 스킬은 상시 실행이 아니라 사용자의 명시적 요청으로만 실행된다.

### 5.1 워크플로 단계

```
┌─────────────────────────────────────────────────────────────┐
│ 1. 감지                                                     │
│    - 도구: .cursor/, CLAUDE.md, .windsurfrules, codex        │
│      설정에서 추론. 애매하면 확인                            │
│    - 스코프: 프로젝트 vs 사용자 경로                          │
│    - 기존 설정: 충돌 파일 나열                               │
└──────────────────────────┬──────────────────────────────────┘
                           ▼
┌─────────────────────────────────────────────────────────────┐
│ 2. 프로파일 (모를 때만 질문)                                │
│    - budget | balanced | quality                             │
│    - 선택: 기본 3개 외 추가 에이전트                          │
└──────────────────────────┬──────────────────────────────────┘
                           ▼
┌─────────────────────────────────────────────────────────────┐
│ 3. 해석                                                     │
│    - routing-matrix.md 읽고 프로파일 편향 적용              │
│    - 선택 도구에 대해 model-catalog.md 읽기                 │
│    - references/<도구>.md에서 포맷 규칙 읽기                │
└──────────────────────────┬──────────────────────────────────┘
                           ▼
┌─────────────────────────────────────────────────────────────┐
│ 4. 충돌 정책 (충돌 있으면 질문)                             │
│    - 파일별 또는 전체로 merge | overwrite | skip            │
└──────────────────────────┬──────────────────────────────────┘
                           ▼
┌─────────────────────────────────────────────────────────────┐
│ 5. 생성                                                     │
│    - templates/<도구>/의 자리표시자 치환                   │
│    - 선택 도구의 파일 세트만 작성                            │
│    - .partial 파일: 기존 대상에 병합                        │
└──────────────────────────┬──────────────────────────────────┘
                           ▼
┌─────────────────────────────────────────────────────────────┐
│ 6. 요약 (사용자의 언어)                                     │
│    - 라우팅 표: 에이전트/작업 → 등급 → 모델 ID             │
│    - 작성된 파일과 병합 동작                                 │
│    - 이후 조정법 (매트릭스 vs 카탈로그 수정)               │
└─────────────────────────────────────────────────────────────┘
```

### 5.2 감지 신호

| 신호 | 유력 도구 |
|------|-----------|
| `.cursor/` 존재 | Cursor |
| `CLAUDE.md` 또는 `.claude/` | Claude Code |
| 에이전트 frontmatter가 있는 `AGENTS.md`, Codex CLI 맥락 | Codex |
| `.windsurfrules` | Windsurf |
| 없음 / 여럿 | 사용자에게 질문 |

### 5.3 충돌 정책

| 정책 | 쓸 때 |
|------|-------|
| `merge` | `.partial` 스니펫과 존재하지 않는 새 에이전트 파일의 기본값 |
| `overwrite` | 사용자가 명시적으로 초기화를 원함. 백업 권장 |
| `skip` | 파일이 있고 사용자 커스터마이즈를 보존해야 함 |
| `field-merge` | 기존 에이전트 정의에서 `model:`(또는 동등 필드)만 갱신 |

감지 + 사용자 선택(또는 명시적 "전부 덮어써" 지시) 없이 **말없이** 덮어쓰지 않는다.

### 5.4 현지화 지시 (SKILL.md 내)

```markdown
사용자의 언어로 응답한다. 사용자가 한글로 쓰면 요약·설명은 한글로 한다.
생성 파일의 설명·프롬프트도 한글로 쓰되, 모델 ID·frontmatter 키·tier 키·
경로 같은 기계값은 보존한다.
```

---

## 6. 플랫폼별 설계

### 6.1 Claude Code

**출력:**

- `.claude/agents/<이름>.md`: `model:` frontmatter가 있는 서브에이전트 파일
- `CLAUDE.md`: `CLAUDE.md.partial` 병합으로 선택 섹션 추가

**등급 표현:**

```yaml
---
name: explorer
description: 빠른 코드베이스 탐색. 읽기·검색만.
model: {{TIER_FAST}}
tools: Read, Glob, Grep
---
```

**참고:**

- 내장 `Explore` 에이전트는 이미 빠른 모델을 쓴다. 커스텀 `explorer`는 팀별 탐색 동작을 보완하거나 대체한다.
- 서브에이전트가 부모 세션에 맞아야 할 때 `inherit`이 유효하다.

**레퍼런스:** `references/claude-code.md`

---

### 6.2 Cursor

**출력:**

- `.cursor/rules/model-routing.mdc`: 부모 에이전트 동작 (언제 위임할지, 어떤 내장/커스텀 서브에이전트를, 등급 가이드)
- `.cursor/agents/<이름>.md`: 팀 공유 라우팅용 커스텀 서브에이전트

**두 계층 (`references/cursor.md`에 명확히 문서화):**

| 계층 | 사용자 설정 가능? | 역할 |
|------|-------------------|------|
| 내장 서브에이전트 (`explore`, `shell`, `bugbot`, `generalPurpose`, …) | 제한적, 모델이 제품에 고정된 경우 많음 | 부모 rule이 *언제* 각각을 쓸지 지시 |
| 커스텀 `.cursor/agents/*.md` | 완전, frontmatter + 프롬프트 | 명시적 등급을 가진 팀 정의 에이전트 |

**`model-routing.mdc` 목적:**

- 부모 에이전트가 검색엔 `explore`, 명령엔 `shell`, 리뷰엔 커스텀 `reviewer` 등을 고르도록 지시.
- grep 작업에 `generalPurpose`를 띄우지 않도록 등급 의도를 문서화.

**레퍼런스:** `references/cursor.md`

---

### 6.3 Codex

**출력:**

- `AGENTS.md` (도구 간 공통 포맷 선호) 또는 도구별 `instructions.md`

**등급 표현:** AGENTS.md 관례에 따라 에이전트 섹션에 `model:` 필드.

**레퍼런스:** `references/codex.md`

---

### 6.4 Windsurf

**출력:**

- `windsurfrules.partial` 병합으로 `.windsurfrules`

**제약:** 서브에이전트 모델 라우팅이 Claude Code / Cursor보다 덜 세밀할 수 있다. `references/windsurf.md`가 설정 가능/불가능을 문서화하고, 스킬은 정직한 기대치를 세운다.

**레퍼런스:** `references/windsurf.md`

---

## 7. 템플릿 시스템

### 7.1 자리표시자 치환

템플릿에는 `{{PLACEHOLDER}}` 토큰이 있다. 생성 시점에 스킬은:

1. 라우팅 매트릭스 + 사용자 프로파일로 등급을 해석.
2. 선택 도구에 대해 카탈로그에서 모델 ID 조회.
3. 템플릿 파일의 자리표시자 치환.
4. 도구 관례에 따라 대상 경로에 작성.

### 7.2 부분(partial) 파일

`*.partial` 이름의 파일은 그대로 쓰이지 **않고** 병합된다:

| 대상 | 병합 전략 |
|------|-----------|
| `CLAUDE.md` | 없으면 `## 모델 라우팅` 섹션 추가. 있으면 건너뜀(덮어쓰기 아닐 때) |
| `AGENTS.md` | `## Agents` 블록 삽입 또는 에이전트별 병합 |
| `.windsurfrules` | 명확한 구분자 주석과 함께 라우팅 섹션 추가 |

구분자 예시:

```markdown
<!-- agent-model-optimizer:start -->
... 생성된 내용 ...
<!-- agent-model-optimizer:end -->
```

멱등한 재실행과 정밀 갱신을 가능하게 한다.

---

## 8. SKILL.md 개요 (구현 목표)

```markdown
---
name: agent-model-optimizer
description: >
  AI 코딩 도구(Cursor, Claude Code, Codex, Windsurf)를 위한 작업별 모델 라우팅
  설정을 생성한다. 서브에이전트/작업 유형을 모델 등급에 매핑하고 도구별 설정
  파일을 작성한다. 사용자가 모델 최적화, 서브에이전트 설정, 모델 라우팅, 토큰
  효율, 작업별 에이전트 구성을 언급하면 사용한다.
disable-model-invocation: true
---

# Agent Model Optimizer

## 언제 쓰나
## 1단계: 도구·스코프·기존 설정 감지
## 2단계: 프로파일 (budget | balanced | quality)
## 3단계: 라우팅 해석 (routing-matrix, model-catalog, references 읽기)
## 4단계: 충돌 정책
## 5단계: 템플릿으로 생성
## 6단계: 라우팅 표 요약 (사용자의 언어)

## 추가 자료
- [routing-matrix.md](references/routing-matrix.md)
- [model-catalog.md](references/model-catalog.md)
- 플랫폼 가이드: claude-code, cursor, codex, windsurf
```

---

## 9. 구현 단계

권장 작성 순서와 일치한다:

| 단계 | 산출물 | 완료 기준 |
|------|--------|-----------|
| **0** | `DESIGN.md`(이 문서), `README.md` | 메시징·구조 합의 |
| **1** | `references/routing-matrix.md`, `references/model-catalog.md` | 완료 |
| **2** | `references/*.md` (플랫폼 가이드 4개) | 완료 |
| **3** | 4개 도구 `templates/` | 완료 |
| **4** | `SKILL.md` | 완료 |
| **5** | 한글 README | 완료 |
| **6** | 실제 프로젝트 도그푸딩 | 진행 중 |

---

## 10. 배포

### 10.1 설치 경로

| 대상 | 위치 |
|------|------|
| 개인 스킬 | `~/.cursor/skills/agent-model-optimizer/` |
| 프로젝트 스킬 | `.cursor/skills/agent-model-optimizer/` (리포를 복사한 경우) |
| GitHub 클론 | 리포 클론 후 스킬 폴더 복사 또는 심링크 |

### 10.2 버전 관리

- `model-catalog.md`가 바뀌면 릴리스에 태그 (예: `v1.0.0`, `v1.1.0-catalog`).
- 체인지로그 항목: 어떤 등급/플랫폼이 영향받았는지.

---

## 11. 유지보수 플레이북

| 사건 | 조치 |
|------|------|
| 신모델 출시 | `model-catalog.md`만 갱신 |
| 새 작업 유형 (예: "i18n 리뷰어") | `routing-matrix.md`에 행 추가, 선택적으로 템플릿 에이전트 추가 |
| 도구 설정 포맷 변경 | `references/<도구>.md` + 영향받는 템플릿 갱신 |
| 사용자가 나쁜 라우팅 보고 | 플랫폼 파일이 아니라 매트릭스의 등급 조정 |

---

## 12. 성공 기준

다음일 때 설계가 성공한 것이다:

1. 사용자가 스킬을 한 번 실행해 일관된 도구별 설정 세트를 받는다.
2. 작업의 등급 변경이 4개 플랫폼 파일이 아니라 `routing-matrix.md`의 **한 행** 수정으로 끝난다.
3. 폐기된 모델 갱신이 모든 템플릿이 아니라 **하나의 카탈로그** 수정으로 끝난다.
4. 기존 사용자 설정이 감지되고 명시적 정책으로 처리된다.
5. 절감 보장 같은 마케팅성 주장이 스킬이나 생성 설정에 나타나지 않는다.

---

## 13. 미결 질문

| # | 질문 | 결정 전 기본값 |
|---|------|----------------|
| 1 | npm/curl 설치기로 배포 vs 스킬 폴더만? | 스킬 폴더 + GitHub |
| 2 | 검증 스크립트(`scripts/validate-catalog.sh`) 포함? | 2단계 이후 선택 |
| 3 | Windsurf 등급 매핑 완전성 | 한계를 정직하게 문서화 |
| 4 | 사용자의 현재 모델 선택에서 프로파일 자동 감지? | v1은 수동 프로파일 |

---

## 부록 A: 생성 후 요약 예시

```
Cursor 모델 라우팅 설정 완료 (프로젝트 스코프, balanced 프로파일).

| 에이전트 / 작업   | 등급               | 모델                               |
|-------------------|--------------------|------------------------------------|
| explorer          | fast               | composer-2.5-fast                  |
| reviewer          | balanced-thinking  | claude-4.6-sonnet-medium-thinking  |
| tester            | balanced           | claude-4.6-sonnet-medium-thinking  |
| 내장 explore      | (제품 기본값)      | 빠른 탐색에 사용                   |
| 내장 shell        | (제품 기본값)      | 터미널 작업에 사용                 |

작성된 파일:
  .cursor/rules/model-routing.mdc
  .cursor/agents/explorer.md
  .cursor/agents/reviewer.md
  .cursor/agents/tester.md

조정: references/routing-matrix.md의 등급, 또는 model-catalog.md의 ID를 수정한 뒤 스킬 재실행.
```

---

## 부록 B: README 포지셔닝 카피

**제목:** Agent Model Optimizer

**부제:** AI 코딩 에이전트를 위한 작업별 모델 라우팅.

**본문:**

> 서브에이전트와 위임 작업이 각 작업에 맞는 모델 등급을 쓰도록 설정한다. 탐색·기계적 작업은 빠른 모델, 리뷰·디버깅은 유능한 모델, 보안·아키텍처는 프리미엄 모델. Cursor, Claude Code, Codex, Windsurf에서 동작한다.
