# 개인 기여 기록

팀의 [최종 통합 브랜치](https://github.com/f5-dev-team/frontend/tree/feature/integrate-final)에 연결된 본인(`Jack542717`)의 비병합 커밋 13개를 확인했습니다. 아래에서는 커밋별 작업과 대표 변경 파일을 정리합니다. 커밋 링크를 통해 팀 저장소에서 실제 변경사항을 검토할 수 있습니다. 전체 팀 코드와 공동 개발 기능을 개인의 단독 구현으로 표기하지 않습니다.

| 날짜 | 주요 기여 | Git 커밋 |
| --- | --- | --- |
| 2026-11-03 | Tailwind CSS/React Router 설정 및 공통 레이아웃 구축 | [`09e9466`](https://github.com/f5-dev-team/frontend/commit/09e9466159d5d725736c1bcdac15edc58b6ac6dd) |
| 2026-11-09 | 회원가입·로그인·학생 정보 화면 구현 | [`804d103`](https://github.com/f5-dev-team/frontend/commit/804d103776f2245372716b6e8917c6f0f4614f2e) |
| 2026-11-27 | 변경된 사용자 요구사항 반영 및 공통 UI 리팩터링 | [`9f3f95b`](https://github.com/f5-dev-team/frontend/commit/9f3f95b5ca86836770a2f9f9b2b2ff1189e46412) |
| 2026-12-04 | 사용자 화면 개선 및 Mock API 연동 | [`0ef8396`](https://github.com/f5-dev-team/frontend/commit/0ef83964f98c9763effba16656ee0982f7c351c6) |
| 2026-12-05 | 실제 인증·학생 정보·추천·알림·문서 API 연동 | [`b3119c6`](https://github.com/f5-dev-team/frontend/commit/b3119c6140a5b2ac844a223c4d141e1b8d09af8e) |
| 2026-12-06 | 북마크와 공고 숨기기 기능 추가 | [`5b1fd75`](https://github.com/f5-dev-team/frontend/commit/5b1fd7569454fbf3082fa018a9d8cb149abfa88c) |
| 2026-12-06 | 북마크·숨기기 연동 및 추천 UI 개선 | [`aef29f2`](https://github.com/f5-dev-team/frontend/commit/aef29f2e5a2be78c0e908606bc04d0d0148129b6) |
| 2026-12-08 | 캠퍼스별 학과 데이터 및 국적 API 연동 | [`521b596`](https://github.com/f5-dev-team/frontend/commit/521b5963d6323ca79b48918a7ec25b6afaaf8b78) |
| 2026-12-10 | v4 추천, 공고 관리, 캘린더 및 판정 근거 API/UI 연동 | [`f2ceee1`](https://github.com/f5-dev-team/frontend/commit/f2ceee102e68b524d737e62f2a6aa462859d51a5) |
| 2026-12-11 | 공고 유형 분류·정렬, 추천 결과 화면 개선 | [`2e145bf`](https://github.com/f5-dev-team/frontend/commit/2e145bf381856f09fb7ed8f64c9306fbdbbbe870) |
| 2026-12-11 | 회원가입 약관 및 개인정보 동의 문서 연결 | [`25f1a23`](https://github.com/f5-dev-team/frontend/commit/25f1a2311b7cce3ec95833479b2941484f8e3f8c) |
| 2026-12-12 | 추천 카드 및 순위 카드 D-day 배지 표시 조건 개선 | [`91f243d`](https://github.com/f5-dev-team/frontend/commit/91f243dfcf0ca749a5f7e384e9d46b3b40f8a3fd) |
| 2026-12-13 | 판정 근거 중복 안내 제거 및 분석 제외 공고 표시 개선 | [`7757ed3`](https://github.com/f5-dev-team/frontend/commit/7757ed3ab17b7c4cb1d364e8db32f79ade7abb03) |

## 변경 파일 중심의 기여 근거

### Tailwind CSS/React Router 설정 및 공통 레이아웃 구축

- [커밋 `09e9466`](https://github.com/f5-dev-team/frontend/commit/09e9466159d5d725736c1bcdac15edc58b6ac6dd) (2026-11-03)
- 대표 변경 파일: `package.json`, `src/App.jsx`, `src/components/AdminLayout.jsx`, `src/components/UserLayout.jsx`, `src/components/ui.jsx` 외

### 회원가입·로그인·학생 정보 화면 구현

- [커밋 `804d103`](https://github.com/f5-dev-team/frontend/commit/804d103776f2245372716b6e8917c6f0f4614f2e) (2026-11-09)
- 대표 변경 파일: `src/components/UserLayout.jsx`, `src/pages/user/LoginPage.jsx`, `src/pages/user/ProfilePage.jsx`, `src/pages/user/SignupPage.jsx`

### 변경된 사용자 요구사항 반영 및 공통 UI 리팩터링

- [커밋 `9f3f95b`](https://github.com/f5-dev-team/frontend/commit/9f3f95b5ca86836770a2f9f9b2b2ff1189e46412) (2026-11-27)
- 대표 변경 파일: `src/components/AdminLayout.jsx`, `src/components/Alert.jsx`, `src/components/Card.jsx`, `src/components/Header.jsx`, `src/components/Modal.jsx` 외

### 사용자 화면 개선 및 Mock API 연동

- [커밋 `0ef8396`](https://github.com/f5-dev-team/frontend/commit/0ef83964f98c9763effba16656ee0982f7c351c6) (2026-12-04)
- 대표 변경 파일: `src/pages/user/HomePage.jsx`, `src/pages/user/ProfilePage.jsx`, `src/pages/user/ResultsPage.jsx`, `src/pages/user/SignupPage.jsx`

### 실제 인증·학생 정보·추천·알림·문서 API 연동

- [커밋 `b3119c6`](https://github.com/f5-dev-team/frontend/commit/b3119c6140a5b2ac844a223c4d141e1b8d09af8e) (2026-12-05)
- 대표 변경 파일: `src/api/index.js`, `src/components/DocumentLink.jsx`, `src/components/NotificationBell.jsx`, `src/components/ScholarshipModal.jsx`, `src/data/departments.js` 외

### 북마크와 공고 숨기기 기능 추가

- [커밋 `5b1fd75`](https://github.com/f5-dev-team/frontend/commit/5b1fd7569454fbf3082fa018a9d8cb149abfa88c) (2026-12-06)
- 대표 변경 파일: `src/components/NotificationBell.jsx`, `src/components/ScholarshipActionButtons.jsx`, `src/components/ScholarshipActionMenu.jsx`, `src/components/ScholarshipActionModal.jsx`, `src/components/UserLayout.jsx` 외

### 북마크·숨기기 연동 및 추천 UI 개선

- [커밋 `aef29f2`](https://github.com/f5-dev-team/frontend/commit/aef29f2e5a2be78c0e908606bc04d0d0148129b6) (2026-12-06)
- 대표 변경 파일: `src/components/NotificationBell.jsx`, `src/components/ScholarshipActionMenu.jsx`, `src/components/ScholarshipActionModal.jsx`, `src/components/results/TopRecommendations.jsx`, `src/pages/user/ResultsPage.jsx`

### 캠퍼스별 학과 데이터 및 국적 API 연동

- [커밋 `521b596`](https://github.com/f5-dev-team/frontend/commit/521b5963d6323ca79b48918a7ec25b6afaaf8b78) (2026-12-08)
- 대표 변경 파일: `src/data/departments.js`, `src/pages/user/ProfilePage.jsx`

### v4 추천, 공고 관리, 캘린더 및 판정 근거 API/UI 연동

- [커밋 `f2ceee1`](https://github.com/f5-dev-team/frontend/commit/f2ceee102e68b524d737e62f2a6aa462859d51a5) (2026-12-10)
- 대표 변경 파일: `src/api/index.js`, `src/components/ScholarshipActionButtons.jsx`, `src/components/ScholarshipActionList.jsx`, `src/components/results/EvidenceModal.jsx`, `src/hooks/useScholarshipActions.js` 외

### 공고 유형 분류·정렬, 추천 결과 화면 개선

- [커밋 `2e145bf`](https://github.com/f5-dev-team/frontend/commit/2e145bf381856f09fb7ed8f64c9306fbdbbbe870) (2026-12-11)
- 대표 변경 파일: `src/api/index.js`, `src/components/ScholarshipModal.jsx`, `src/components/results/ClassifiedNoticeList.jsx`, `src/components/results/ResultCard.jsx`, `src/components/results/TopRecommendations.jsx` 외

### 회원가입 약관 및 개인정보 동의 문서 연결

- [커밋 `25f1a23`](https://github.com/f5-dev-team/frontend/commit/25f1a2311b7cce3ec95833479b2941484f8e3f8c) (2026-12-11)
- 대표 변경 파일: `src/pages/user/SignupPage.jsx`

### 추천 카드 및 순위 카드 D-day 배지 표시 조건 개선

- [커밋 `91f243d`](https://github.com/f5-dev-team/frontend/commit/91f243dfcf0ca749a5f7e384e9d46b3b40f8a3fd) (2026-12-12)
- 대표 변경 파일: `src/components/results/ResultCard.jsx`, `src/components/results/TopRecommendations.jsx`

### 판정 근거 중복 안내 제거 및 분석 제외 공고 표시 개선

- [커밋 `7757ed3`](https://github.com/f5-dev-team/frontend/commit/7757ed3ab17b7c4cb1d364e8db32f79ade7abb03) (2026-12-13)
- 대표 변경 파일: `src/components/results/EvidenceModal.jsx`, `src/pages/user/ResultsPage.jsx`

## PM 기여

- 문제 정의 및 아이디어 선정, 경쟁 서비스 비교·포지셔닝 맵 작성
- 요구사항·기능 명세 작성 및 사용자 흐름 설계
- 기능 우선순위 조정과 팀원 간 구현 가능성 협의
- 기획·프론트엔드 최종 발표 자료 제작

PM 활동은 개인 회고와 당시 Notion의 요구사항·기능 명세 수정본 등 실제 기획 산출물을 확인해 정리했습니다. 공동 기획 원본 문서는 복제하지 않았습니다. [기획 산출물 및 요구사항–개발 연결 사례](planning.md)에서 상세 내용을 확인할 수 있습니다.

[README로 돌아가기](../README.md)
