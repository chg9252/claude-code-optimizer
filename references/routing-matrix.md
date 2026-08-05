# 라우팅 매트릭스

작업 유형 → 능력 등급의 정본 매핑. 플랫폼 무관.
설정 생성 시, 모델 ID를 [model-catalog.md](model-catalog.md)에서 찾기 전에 사용자 **프로파일** 편향(아래 참고)을 먼저 적용한다.

## 능력 등급

| 등급 | 의도 | 대표 작업 |
|------|------|-----------|
| `fast` | 저지연·저비용, 기계적이거나 읽기 위주 | 파일 검색, glob/grep, 셸/CI, 단순 편집 |
| `balanced` | 대부분 코딩 작업의 기본 | 구현, 리팩터링, 테스트 작성 |
| `balanced-thinking` | 코딩 + 중간 정도 추론 | PR 리뷰, 까다로운 디버깅, API 설계 |
| `high-thinking` | 깊은 추론, 높은 비용이 정당함 | 보안 감사, 아키텍처, 복잡한 마이그레이션 |
| `inherit` | 부모 세션 모델에 맞춤 | 메인 대화에 강하게 묶인 작업 |

등급 순서 (낮음 → 높음): `fast` < `balanced` < `balanced-thinking` < `high-thinking`

## 기본 에이전트

| 에이전트 | 작업 유형 | 기본 등급 | 비고 |
|----------|-----------|-----------|------|
| `explorer` | 코드베이스 탐색 | `fast` | 읽기/검색만 |
| `reviewer` | 코드 리뷰 | `balanced-thinking` | 속도보다 판단 |
| `tester` | 테스트 작성·수정 | `balanced` | 패턴 따라가기 작업 |

## 선택 에이전트

사용자가 요청할 때만 생성한다.

| 에이전트 | 작업 유형 | 기본 등급 | 프로파일 주의 |
|----------|-----------|-----------|---------------|
| `security-auditor` | 보안 리뷰 | `high-thinking` | `budget`에서도 `balanced-thinking` 아래로 낮추지 않음 |
| `architect` | 아키텍처 / 마이그레이션 계획 | `high-thinking` | 보안과 같은 하한 |
| `docs-writer` | 문서 / 주석 (비핵심) | `fast` | `quality` → `balanced` |

## 작업 유형 레퍼런스

| 작업 유형 | 기본 등급 | 근거 |
|-----------|-----------|------|
| 코드베이스 탐색 | `fast` | 읽기/검색이 지배적 |
| 셸 / CI / 스크립트 작업 | `fast` | 결정적, 실패가 출력에 드러남 |
| 일상 구현 | `balanced` | 표준 코딩 |
| 테스트 작성·수정 | `balanced` | 대부분 패턴 따라가기 |
| 코드 리뷰 | `balanced-thinking` | 판단 필요 |
| 디버깅 | `balanced-thinking` | 가설 기반 |
| 보안 리뷰 | `high-thinking` | 놓친 취약점 비용이 큼 |
| 아키텍처 / 마이그레이션 | `high-thinking` | 다중 파일, 긴 호흡 |
| 문서 / 주석 | `fast` | `quality` 프로파일 → `balanced` |

## 내장 위임 (Cursor / Claude Code)

이들은 제품 내장이라 등급이 도구에 고정되어 있다. 부모 rule은 해당될 때 `generalPurpose`보다 이들을 우선해야 한다.

| 내장 | 용도 | 대표 등급 |
|------|------|-----------|
| `explore` / Explore | 빠른 코드베이스 검색 | `fast` (제품 기본값) |
| `shell` | 터미널 명령, git, CI | `fast` |
| `generalPurpose` | 도구와 판단이 필요한 다단계 작업 | `balanced` 또는 부모 모델 |
| `bugbot` / `security-review` | 전문 리뷰 서브에이전트 | 제품 기본값 |

## 사용자 프로파일

두 등급이 다 합당할 때 프로파일이 등급을 한 단계 이동시킨다.

| 프로파일 | 규칙 |
|----------|------|
| `budget` | 한 등급 **낮게** 선호 (최저 `fast`) |
| `balanced` | 기본값 그대로 |
| `quality` | 한 등급 **높게** 선호 (최고 `high-thinking`) |

### 프로파일 적용

```
tier_order = [fast, balanced, balanced-thinking, high-thinking]

budget:   index = max(0, index - 1)
balanced: index 변화 없음
quality:  index = min(len - 1, index + 1)
```

### 프로파일 예외

- `budget`에서 `security-auditor`와 `architect`: 하한 `balanced-thinking` (`fast`나 `balanced`로 낮추지 않음).
- `inherit`은 프로파일로 조정하지 않는다.

## 등급 → 모델 해석

1. 위 표에서 에이전트 또는 작업 유형을 찾는다.
2. 프로파일 편향을 적용한다.
3. [model-catalog.md](model-catalog.md)로 등급을 플랫폼 모델에 매핑한다.
4. 템플릿의 `{{TIER_*}}` 자리표시자를 치환한다.
