<p align="center">
  <a href="./README.md">English</a> |
  <strong>한국어</strong> |
  <a href="./README.ja.md">日本語</a> |
  <a href="./README.zh-CN.md">简体中文</a> |
  <a href="./README.es.md">Español</a> |
  <a href="./README.de.md">Deutsch</a> |
  <a href="./README.fr.md">Français</a>
</p>

<div align="center">
  <img src="./docs/readme-cover.svg" alt="Club Recruitment 프로젝트 커버 — 포트폴리오와 학습 아카이브" width="100%" />

  <br />

  <p>
    <a href="./index.html"><img src="https://img.shields.io/badge/MAIN-PORTFOLIO-292D2B?style=for-the-badge" alt="메인 페이지 코드" /></a>
    <a href="./club/index.html"><img src="https://img.shields.io/badge/CLUB-RECRUITMENT-D95048?style=for-the-badge" alt="동아리 모집 페이지 코드" /></a>
    <a href="./study/index.html"><img src="https://img.shields.io/badge/STUDY-ARCHIVE-292D2B?style=for-the-badge" alt="학습 아카이브 코드" /></a>
  </p>

  <p>
    <img src="https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white" alt="HTML5" />
    <img src="https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white" alt="CSS3" />
    <img src="https://img.shields.io/badge/JavaScript-Vanilla-F7DF1E?style=flat-square&logo=javascript&logoColor=black" alt="Vanilla JavaScript" />
    <img src="https://img.shields.io/badge/Static%20Site-No%20Build-555555?style=flat-square" alt="빌드 없는 정적 사이트" />
    <img src="https://img.shields.io/badge/Responsive-768px-2E8B57?style=flat-square" alt="반응형 레이아웃" />
  </p>
</div>

# 대학 동아리 모집 웹사이트 · Club Recruitment Web Page

**대학 동아리 모집(club recruitment) 페이지**와 팀 소개 포트폴리오, 개발 **학습 아카이브(Study Archive)**를 한 저장소에 담은 정적 웹사이트입니다. HTML, CSS, Vanilla JavaScript만으로 만들었고 프레임워크나 빌드 단계가 없습니다.

---

## Overview

| | 동아리 모집 · 포트폴리오 | Study Archive |
| :--- | :--- | :--- |
| 내용 | HOME, 멤버, 프로젝트, 활동, 채용(모집 분야·지원 절차·지원 폼·모집 일정) | C언어, Python, 소프트웨어영어, 기초수학 학습 글 8개 |
| 동작 | 단일 HTML 안에서 JavaScript로 화면 전환, 다크/라이트 테마, 캔버스 파티클·타이핑 등 애니메이션 | 카테고리 버튼으로 글 카드 필터링, 최신순 정렬 |
| 소스 | [index.html](./index.html) · [club/index.html](./club/index.html) | [study/index.html](./study/index.html) · [study/posts/](./study/posts/) |

`index.html`과 `club/index.html`은 같은 페이지이며, Study Archive로 가는 링크 경로(`study/` vs `../study/`)만 다릅니다. 메인 화면의 **📚 Study Archive — 학습 노트 보기** 링크로 학습 아카이브에 들어갑니다.

## Features

**동아리 모집 페이지**

- **화면 전환 내비게이션** — `showPage()`가 HOME, 멤버, 프로젝트, 활동, 채용 영역을 바꾸고 활성 메뉴를 표시한 뒤 맨 위로 스크롤합니다.
- **모집(채용) 섹션** — 모집 분야 3개(Rookie 개발자, 디자이너, Programmer), 지원 절차 4단계(서류 제출 → 코딩 테스트 → 면접 → 합격 발표), 모집 일정표를 보여줍니다.
- **지원 폼 데모** — 이름, 이메일, 학과 및 학년, 지원 분야, 지원 동기(필수)와 포트폴리오 URL(선택)을 입력받습니다. 제출하면 2초 뒤 확인 알림을 띄우고 폼을 초기화합니다.
- **다크/라이트 테마** — 버튼 또는 `Alt + T`로 전환하고, 선택한 테마를 `localStorage`에 저장해 다음 방문 때 불러옵니다.
- **키보드 단축키** — `Alt + ←` / `Alt + →`로 이전·다음 화면으로 이동합니다.
- **애니메이션** — 로딩 화면, 스크롤 진행 바, 캔버스 파티클, 타이핑 효과, 코드 에디터 모양 UI, 기술 스택 진행 바, `IntersectionObserver` 기반 숫자 카운트, 클릭 리플 효과.
- **반응형 레이아웃** — `max-width: 768px` 미디어 쿼리로 좁은 화면에 맞춥니다.

**Study Archive**

- 전체 / C언어 / 파이썬 / 소프트웨어영어 / 기초수학 필터 버튼으로 글 카드를 거르고 날짜 최신순으로 정렬합니다.
- 글 데이터(제목, 태그, 날짜, 요약)는 `study/js/app.js` 안의 배열에 들어 있고, 각 카드는 `study/posts/` 아래 개별 HTML 문서로 연결됩니다.

## How It Fits Together

```mermaid
flowchart LR
    V([방문자]) --> M["index.html<br/>동아리 모집 · 포트폴리오"]
    V --> C["club/index.html<br/>같은 페이지, 경로만 다름"]
    M -- "Study Archive 링크" --> S["study/index.html"]
    C -- "../study/" --> S

    M --> N{"showPage()"}
    N --> H[HOME]
    N --> MB[멤버]
    N --> P[프로젝트]
    N --> A[활동]
    N --> R["채용<br/>모집 분야 · 지원 절차 · 지원 폼 · 모집 일정"]
    R --> F["handleSubmit()<br/>알림 표시 후 폼 초기화"]
    M -. "테마 저장" .-> LS[(localStorage 'theme')]

    S --> J["study/js/app.js<br/>postsData + 카테고리 필터"]
    J --> D["study/posts/<br/>학습 글 8개"]
```

## Quickstart

```bash
git clone https://github.com/homesweetlove/club_recruitment.git
cd club_recruitment
python -m http.server 8000
```

| 페이지 | 로컬 주소 |
| :--- | :--- |
| 메인 (동아리 모집) | <http://localhost:8000/> |
| Club 경로 | <http://localhost:8000/club/> |
| Study Archive | <http://localhost:8000/study/> |

파일을 브라우저에서 바로 열어도 동작하지만, 정적 파일 서버로 띄우는 편을 권장합니다. Python이 없으면 VS Code Live Server 같은 도구를 써도 됩니다.

## Tech Stack

| 구분 | 사용 기술 |
| :--- | :--- |
| Markup | HTML5 (`lang="ko"`) |
| Style | CSS3, CSS Custom Properties(`--bg-primary` 등)로 테마 전환, `@media (max-width: 768px)` |
| Script | Vanilla JavaScript, Canvas 2D API, Intersection Observer API, `requestAnimationFrame`, `localStorage` |
| Graphics | 인라인 SVG 애니메이션 (`<animate>`, `<animateTransform>`) |
| Build / Backend | 없음 — 번들러, 패키지 매니저, 서버, 데이터베이스를 쓰지 않습니다 |

## Repository Structure

```text
club_recruitment/
├── index.html               # 동아리 모집 · 포트폴리오 (CSS·JS 인라인)
├── club/
│   └── index.html           # index.html과 동일, Study 링크만 ../study/
├── study/
│   ├── index.html           # 학습 글 목록 + 카테고리 필터
│   ├── css/style.css
│   ├── js/app.js            # 글 메타데이터, 필터, 정렬, 렌더링
│   ├── README.md
│   └── posts/               # 학습 글 8개
│       ├── basic-math/      # 이진수와 비트 연산, Big O 표기법
│       ├── c-language/      # 포인터, 동적 메모리 할당
│       ├── python/          # 리스트 컴프리헨션, 데코레이터
│       └── software-english/# API 문서 읽기, Git 커밋 메시지
├── docs/
│   └── readme-cover.svg
└── README.md
```

## Notes

> [!IMPORTANT]
> **지원 폼은 데모입니다.** 제출해도 브라우저 알림(`지원서가 제출되었습니다! 검토 후 연락드리겠습니다.`)만 뜨고, 서버 전송·DB 저장·이메일 발송은 하지 않습니다.

멤버, 프로젝트, 활동, 모집 일정 등 화면 속 내용은 예시 데이터입니다. 실제 동아리 모집에 쓰려면 내용을 바꿔야 합니다.

## Deployment

GitHub Pages로 배포하려면 **Settings → Pages**에서 `Deploy from a branch`, `main / (root)`를 선택합니다. 배포하면 주소는 다음과 같습니다.

- Main: `https://homesweetlove.github.io/club_recruitment/`
- Study: `https://homesweetlove.github.io/club_recruitment/study/`

> 이 주소는 배포 설정 후 쓸 수 있는 경로입니다. 현재 GitHub Pages가 켜져 있다는 뜻은 아닙니다.

---

<div align="center">
  <sub>Originally created in <a href="https://github.com/zlem8952/remind.github.io">zlem8952/remind.github.io</a> · Maintained by <a href="https://github.com/homesweetlove">homesweetlove</a></sub>
</div>
