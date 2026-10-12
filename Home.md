여행용 앱 **Backpack**을 만드는 팀의 규칙과 컨벤션입니다.
프론트엔드(Flutter)와 백엔드(Spring)가 한 레포(`lib/`, `backend/`)에서 같이 작업합니다.

## 처음이라면 이 순서로 읽으세요

1. [[브랜치와 작업 순서|브랜치와-작업-순서]]: 브랜치 만들기부터 PR 합치기까지 따라 하기
2. [[커밋 메시지|커밋-메시지]]: `feat: 내용` 형식 하나만 기억하기
3. [[PR과 이슈 작성법|PR과-이슈-작성법]]
4. 내 담당 쪽 컨벤션
   - 프론트: [[프론트엔드 Flutter 컨벤션|프론트엔드-Flutter-컨벤션]]
   - 백엔드: [[백엔드 Spring 컨벤션|백엔드-Spring-컨벤션]]
5. [[프론트·백엔드 공통 약속|프론트-백엔드-공통-약속]]: 서로 맞춰야 하는 것

## 한눈에 보기

| 항목 | 규칙 |
|---|---|
| 브랜치 | `main` + 작업 브랜치(`feat/trip-create`)만 사용 |
| 커밋·PR·이슈 제목 | `feat: 여행 목록 화면 추가` |
| 타입 | `feat` `fix` `docs` `refactor` `test` `chore` (헷갈리면 `chore`) |
| 합치기 | PR → 리뷰 → **Squash and merge** |

## 설계 문서

- [ERD](https://github.com/sasiljangnan2/Backpack_Crop/blob/main/docs/erd/README.md)
- [API 명세](https://github.com/sasiljangnan2/Backpack_Crop/blob/main/docs/api/README.md)
