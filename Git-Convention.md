# GitFlow & Commit Convention

## GitFlow (단순화)
- **main**: 제품으로 출시될 수 있는 상태의 브랜치
- **develop**: 다음 출시 버전을 개발하는 브랜치 (기본 작업 브랜치)
- **feat/**: 새로운 기능을 개발하는 브랜치 (예: `feat/bid-system`)
- **fix/**: 버그를 수정하는 브랜치

## Commit Message 규칙
`type: subject` 형식을 따르며, 영어 또는 한글로 명확하게 작성합니다.

| Type | Description |
| :--- | :--- |
| **Feat** | 새로운 기능 추가 |
| **Fix** | 버그 수정 |
| **Docs** | 문서 수정 (README, Wiki 등) |
| **Style** | 코드 포맷팅, 세미콜론 누락 등 (로직 변경 없음) |
| **Refactor** | 코드 리팩토링 |
| **Test** | 테스트 코드 추가 및 수정 |
| **Chore** | 빌드 업무, 패키지 매니저 설정 (pom.xml 등) |
