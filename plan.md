# 프로필 웹사이트 구현 계획

## Context
이민구 개발자의 개인 포트폴리오 웹사이트를 만든다.
참고 이미지의 다크 테마 + 오렌지/레드 포인트 컬러 디자인을 벤치마킹하여
HTML + Tailwind CSS CDN + vanilla JS 단일 파일로 구성한다.

---

## 파일 구조
```
my-profile-site/
└── index.html   (단일 파일)
```

---

## 섹션 구성

### 1. Navbar
- 좌측: 이름 `이민구` (흰색 볼드)
- 우측: Home / About / Projects / Contact 링크
- sticky 상단 고정, 스크롤 시 반투명 배경
- 모바일: 햄버거 메뉴

### 2. Hero Section
- 좌측 텍스트:
  - `안녕하세요.` (작게)
  - `I'm 이민구` (중간)
  - `Frontend / Backend Developer` (대형 볼드)
  - CTA 버튼 2개: "프로젝트 보기" (채움), "연락하기" (아웃라인)
- 우측: 프로필 이미지 placeholder (원형 테두리 + 배경 원)
- 데코 요소: `<` `>` 브라켓 SVG 아이콘

### 3. Tech Stack 스크롤 바
- 가로 무한 슬라이드 애니메이션
- 항목: HTML, CSS, JavaScript, React, Node.js, Git, GitHub, Python, SQL

### 4. About Me Section
- 좌측: 서비스 목록 (세로 선 + 아이콘)
  - 프론트엔드 개발
  - 백엔드 개발
  - 성능 최적화
- 우측:
  - `About me` 제목
  - 소개글: 안녕하세요. 프론트/백엔드 개발자 이민구 입니다.
  - 통계 3개: 완료 프로젝트 / 기술 스택 수 / 경력 연수 (카운트업 애니메이션)

### 5. Projects Section
- 섹션 제목 `Projects` + 하단 선 데코
- **카드 3개 (3열 그리드)**:
  - 카드 1: 쇼핑몰 플랫폼 (React, Node.js, MongoDB)
  - 카드 2: REST API 서버 (Python, FastAPI, PostgreSQL)
  - 카드 3: 포트폴리오 사이트 (HTML, CSS, JavaScript)
- 각 카드: 썸네일 / 기술 태그 / 제목 / 설명 / GitHub + Live Demo 링크

### 6. Contact Section
- 이메일: mklee0924@gmail.com
- GitHub 링크
- 메시지 전송 폼 (이름, 이메일, 메시지)

### 7. Footer
- 저작권 표시 + 네비게이션 링크

---

## 디자인 시스템

| 항목 | 값 |
|---|---|
| 배경색 | `#111827` (gray-900) |
| 포인트 컬러 | `#ef4444` (red-500) / `#f97316` (orange-500) |
| 텍스트 주색 | `#ffffff` |
| 텍스트 부색 | `#9ca3af` (gray-400) |
| 카드 배경 | `#1f2937` (gray-800) |
| 폰트 | Google Fonts - Inter |

---

## 기술 스택
- HTML5 시맨틱 태그
- Tailwind CSS v3 CDN
- vanilla JS (스크롤 애니메이션, 카운트업, 네비 sticky, 햄버거 메뉴)
- CSS keyframes (tech stack 무한 슬라이드)

---

## 검증 방법
1. `index.html` 브라우저에서 직접 열기
2. 각 섹션 네비게이션 링크 스크롤 동작 확인
3. 반응형: 모바일(375px), 태블릿(768px), 데스크톱(1280px) 확인
4. 카운트업 애니메이션 확인
5. Tech stack 슬라이드 무한루프 확인
6. Contact 폼 제출 동작 확인