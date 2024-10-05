## Commit Convention
```
<type> : <subject>                     // 제목 행: 50자 이내 (최대 72자)
                                               // 제목과 본문 사이 빈 행
<body>                                         // 본문: 72자마다 줄바꿈
```
### Commit Type
type | 설명
-- | --
feat | 새 기능 추가
refactor | 리팩토링(코드의 기능 변경 X, 개선 작업)
fix | 버그 수정
chore | 빌드 스크립트 수정 등 개발외 작업
test | 테스트 코드 추가/수정

## Branch Convention
```
feat/#{issue_number}
```
### Branch Prefix
prefix | 설명
-- | --
feat | 새 기능 개발
refactor | 리팩토링(코드의 기능 변경 X, 개선 작업)
fix | 버그 수정
chore | 빌드 스크립트 수정 등의 개발외 작업
