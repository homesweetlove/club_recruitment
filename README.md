<p align="center">
  <strong>English</strong> |
  <a href="./README.ko.md">한국어</a> |
  <a href="./README.ja.md">日本語</a> |
  <a href="./README.zh-CN.md">简体中文</a> |
  <a href="./README.es.md">Español</a> |
  <a href="./README.de.md">Deutsch</a> |
  <a href="./README.fr.md">Français</a>
</p>

<div align="center">
  <img src="./docs/readme-cover.svg" alt="Club Recruitment project cover — portfolio and study archive" width="100%" />

  <br />

  <p>
    <a href="./index.html"><img src="https://img.shields.io/badge/MAIN-PORTFOLIO-292D2B?style=for-the-badge" alt="Main page code" /></a>
    <a href="./club/index.html"><img src="https://img.shields.io/badge/CLUB-RECRUITMENT-D95048?style=for-the-badge" alt="Club recruitment page code" /></a>
    <a href="./study/index.html"><img src="https://img.shields.io/badge/STUDY-ARCHIVE-292D2B?style=for-the-badge" alt="Study archive code" /></a>
  </p>

  <p>
    <img src="https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white" alt="HTML5" />
    <img src="https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white" alt="CSS3" />
    <img src="https://img.shields.io/badge/JavaScript-Vanilla-F7DF1E?style=flat-square&logo=javascript&logoColor=black" alt="Vanilla JavaScript" />
    <img src="https://img.shields.io/badge/Static%20Site-No%20Build-555555?style=flat-square" alt="Static site with no build" />
    <img src="https://img.shields.io/badge/Responsive-768px-2E8B57?style=flat-square" alt="Responsive layout" />
  </p>
</div>

# University Club Recruitment Website · Club Recruitment Web Page

A static website that keeps a **university club recruitment (club recruitment) page**, a team introduction portfolio, and a development **Study Archive** in one repository. It is built with HTML, CSS, and Vanilla JavaScript only, with no framework or build step.

---

## Overview

| | Club recruitment · portfolio | Study Archive |
| :--- | :--- | :--- |
| Content | HOME, members, projects, activities, recruitment (recruitment areas · application process · application form · recruitment schedule) | 8 study posts on C language, Python, software English, and basic math |
| Behavior | Screen switching with JavaScript inside a single HTML file, dark/light theme, canvas particles, typing, and other animations | Filter post cards with category buttons, sort newest first |
| Source | [index.html](./index.html) · [club/index.html](./club/index.html) | [study/index.html](./study/index.html) · [study/posts/](./study/posts/) |

`index.html` and `club/index.html` are the same page; only the link path to Study Archive (`study/` vs `../study/`) differs. The **📚 Study Archive — 학습 노트 보기** link on the main screen opens the study archive.

## Features

**Club recruitment page**

- **Screen-switching navigation** — `showPage()` switches among the HOME, members, projects, activities, and recruitment areas, marks the active menu, then scrolls to the top.
- **Recruitment section** — Shows 3 recruitment areas (Rookie developer, designer, Programmer), a 4-step application process (document submission → coding test → interview → acceptance announcement), and a recruitment schedule.
- **Application form demo** — Collects name, email, department and year, application area, and motivation (required), plus a portfolio URL (optional). On submit, it shows a confirmation alert after 2 seconds and resets the form.
- **Dark/light theme** — Toggle with the button or `Alt + T`. The selected theme is saved in `localStorage` and loaded on the next visit.
- **Keyboard shortcuts** — `Alt + ←` / `Alt + →` move to the previous or next screen.
- **Animations** — Loading screen, scroll progress bar, canvas particles, typing effect, code-editor-style UI, tech-stack progress bars, `IntersectionObserver`-based number counting, and a click ripple effect.
- **Responsive layout** — Fits narrow screens with a `max-width: 768px` media query.

**Study Archive**

- Filter post cards with All / C language / Python / Software English / Basic math buttons, and sort by date newest first.
- Post data (title, tags, date, summary) lives in an array inside `study/js/app.js`, and each card links to an individual HTML document under `study/posts/`.

## How It Fits Together

```mermaid
flowchart LR
    V([Visitor]) --> M["index.html<br/>Club recruitment · portfolio"]
    V --> C["club/index.html<br/>Same page, different path only"]
    M -- "Study Archive link" --> S["study/index.html"]
    C -- "../study/" --> S

    M --> N{"showPage()"}
    N --> H[HOME]
    N --> MB[Members]
    N --> P[Projects]
    N --> A[Activities]
    N --> R["Recruitment<br/>Areas · process · form · schedule"]
    R --> F["handleSubmit()<br/>Show alert, then reset form"]
    M -. "Save theme" .-> LS[(localStorage 'theme')]

    S --> J["study/js/app.js<br/>postsData + category filter"]
    J --> D["study/posts/<br/>8 study posts"]
```

## Quickstart

```bash
git clone https://github.com/homesweetlove/club_recruitment.git
cd club_recruitment
python -m http.server 8000
```

| Page | Local address |
| :--- | :--- |
| Main (club recruitment) | <http://localhost:8000/> |
| Club path | <http://localhost:8000/club/> |
| Study Archive | <http://localhost:8000/study/> |

Opening the files directly in a browser also works, but serving them with a static file server is recommended. If you do not have Python, you can use a tool such as VS Code Live Server.

## Tech Stack

| Category | Technologies used |
| :--- | :--- |
| Markup | HTML5 (`lang="ko"`) |
| Style | CSS3, theme switching with CSS Custom Properties (`--bg-primary` and others), `@media (max-width: 768px)` |
| Script | Vanilla JavaScript, Canvas 2D API, Intersection Observer API, `requestAnimationFrame`, `localStorage` |
| Graphics | Inline SVG animation (`<animate>`, `<animateTransform>`) |
| Build / Backend | None — no bundler, package manager, server, or database |

## Repository Structure

```text
club_recruitment/
├── index.html               # Club recruitment · portfolio (inline CSS and JS)
├── club/
│   └── index.html           # Same as index.html; only the Study link is ../study/
├── study/
│   ├── index.html           # Study post list + category filter
│   ├── css/style.css
│   ├── js/app.js            # Post metadata, filter, sort, rendering
│   ├── README.md
│   └── posts/               # 8 study posts
│       ├── basic-math/      # Binary numbers and bit operations, Big O notation
│       ├── c-language/      # Pointers, dynamic memory allocation
│       ├── python/          # List comprehensions, decorators
│       └── software-english/# Reading API docs, Git commit messages
├── docs/
│   └── readme-cover.svg
└── README.md
```

## Notes

> [!IMPORTANT]
> **The application form is a demo.** Submitting it only shows a browser alert (`지원서가 제출되었습니다! 검토 후 연락드리겠습니다.`) and does not send data to a server, store it in a database, or send email.

Member, project, activity, recruitment schedule, and other on-screen content is sample data. To use this for actual club recruitment, the content must be changed.

## Deployment

To deploy with GitHub Pages, select `Deploy from a branch` and `main / (root)` under **Settings → Pages**. After deployment, the addresses are:

- Main: `https://homesweetlove.github.io/club_recruitment/`
- Study: `https://homesweetlove.github.io/club_recruitment/study/`

> These addresses are paths that can be used after deployment is configured. This does not mean GitHub Pages is currently enabled.

---

<div align="center">
  <sub>Originally created in <a href="https://github.com/zlem8952/remind.github.io">zlem8952/remind.github.io</a> · Maintained by <a href="https://github.com/homesweetlove">homesweetlove</a></sub>
</div>
