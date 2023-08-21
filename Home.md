## 브랜치 전략
- 개발 브랜치
  - develop
- 기능 브랜치
  - feature/#[issue-number]-{subject}
  - ex) feature/#1-login

머지는 Squash Merge로~

## 커밋 컨벤션
```
#11 {타입}: {주제}

- {커밋 상세 내용} (있는 경우에만 작성)

---

#11 feat: 로그인 기능 개발

- JWT를 사용해서 로그인 기능 개발
```
- 커밋 타입
  - feat : 새로운 기능 추가
  - test : 테스트코드 추가
  - docs : 문서 추가 / 수정
  - style : 코드와 크게 관련 없는 내용, 변수명, 함수명, 파일명 등 변경 / ex. 포맷팅, 주석
  - refactor : 코드 리팩토링
  - chore : 빌드 업무 수정 / ex. gradle, npm
  - fix : 버그 수정