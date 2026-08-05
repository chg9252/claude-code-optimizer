<!-- agent-model-optimizer:start -->

## 모델 라우팅

`.claude/agents/`의 서브에이전트는 작업 유형별로 등급이 매겨져 있다. 메인 세션에서 전부 처리하지 말고 위임을 우선한다.

| 작업 | 에이전트 | 등급 |
|------|----------|------|
| 코드베이스 탐색 | `explorer` | fast |
| 코드 리뷰 | `reviewer` | balanced-thinking |
| 테스트 | `tester` | balanced |
| 보안 | `security-auditor` (설치 시) | high-thinking |
| 아키텍처 | `architect` (설치 시) | high-thinking |

빠른 탐색은 내장 Explore로 충분하다. 팀 공유 탐색 규칙이 필요할 때 커스텀 `explorer`를 쓴다.

<!-- agent-model-optimizer:end -->
