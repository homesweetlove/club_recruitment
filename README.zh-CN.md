<p align="center">
  <a href="./README.md">English</a> |
  <a href="./README.ko.md">한국어</a> |
  <a href="./README.ja.md">日本語</a> |
  <strong>简体中文</strong> |
  <a href="./README.es.md">Español</a> |
  <a href="./README.de.md">Deutsch</a> |
  <a href="./README.fr.md">Français</a>
</p>

<div align="center">
  <img src="./docs/readme-cover.svg" alt="Club Recruitment 项目封面 — 作品集与学习档案" width="100%" />

  <br />

  <p>
    <a href="./index.html"><img src="https://img.shields.io/badge/MAIN-PORTFOLIO-292D2B?style=for-the-badge" alt="主页代码" /></a>
    <a href="./club/index.html"><img src="https://img.shields.io/badge/CLUB-RECRUITMENT-D95048?style=for-the-badge" alt="社团招新页面代码" /></a>
    <a href="./study/index.html"><img src="https://img.shields.io/badge/STUDY-ARCHIVE-292D2B?style=for-the-badge" alt="学习档案代码" /></a>
  </p>

  <p>
    <img src="https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white" alt="HTML5" />
    <img src="https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white" alt="CSS3" />
    <img src="https://img.shields.io/badge/JavaScript-Vanilla-F7DF1E?style=flat-square&logo=javascript&logoColor=black" alt="Vanilla JavaScript" />
    <img src="https://img.shields.io/badge/Static%20Site-No%20Build-555555?style=flat-square" alt="无需构建的静态站点" />
    <img src="https://img.shields.io/badge/Responsive-768px-2E8B57?style=flat-square" alt="响应式布局" />
  </p>
</div>

# 大学社团招新网站 · Club Recruitment Web Page

这是一个静态网站，把**大学社团招新（club recruitment）页面**、团队介绍作品集，以及开发**学习档案（Study Archive）**放在同一个仓库中。仅使用 HTML、CSS 和 Vanilla JavaScript 构建，没有框架，也没有构建步骤。

---

## Overview

| | 社团招新 · 作品集 | Study Archive |
| :--- | :--- | :--- |
| 内容 | HOME、成员、项目、活动、招聘（招新方向 · 申请流程 · 申请表 · 招新日程） | C 语言、Python、软件英语、基础数学学习文章 8 篇 |
| 行为 | 在单个 HTML 中用 JavaScript 切换画面，深色/浅色主题，画布粒子、打字等动画 | 用分类按钮筛选文章卡片，按最新排序 |
| 源码 | [index.html](./index.html) · [club/index.html](./club/index.html) | [study/index.html](./study/index.html) · [study/posts/](./study/posts/) |

`index.html` 与 `club/index.html` 是同一页面，仅前往 Study Archive 的链接路径（`study/` 与 `../study/`）不同。通过主画面上的 **📚 Study Archive — 학습 노트 보기** 链接进入学习档案。

## Features

**社团招新页面**

- **画面切换导航** — `showPage()` 在 HOME、成员、项目、活动、招聘区域之间切换，标出当前菜单，然后滚动到顶部。
- **招新（招聘）区块** — 展示 3 个招新方向（Rookie 开发者、设计师、Programmer）、4 步申请流程（提交材料 → 编程测试 → 面试 → 公布录取），以及招新日程表。
- **申请表演示** — 收集姓名、邮箱、院系及年级、申请方向、申请动机（必填）以及作品集 URL（选填）。提交后 2 秒显示确认提示，并重置表单。
- **深色/浅色主题** — 通过按钮或 `Alt + T` 切换，并把所选主题保存到 `localStorage`，下次访问时加载。
- **键盘快捷键** — 使用 `Alt + ←` / `Alt + →` 切换到上一屏或下一屏。
- **动画** — 加载画面、滚动进度条、画布粒子、打字效果、代码编辑器样式 UI、技术栈进度条、基于 `IntersectionObserver` 的数字计数、点击涟漪效果。
- **响应式布局** — 使用 `max-width: 768px` 媒体查询适配窄屏。

**Study Archive**

- 使用全部 / C 语言 / Python / 软件英语 / 基础数学筛选按钮过滤文章卡片，并按日期从新到旧排序。
- 文章数据（标题、标签、日期、摘要）存放在 `study/js/app.js` 内的数组中，每张卡片链接到 `study/posts/` 下的独立 HTML 文档。

## How It Fits Together

```mermaid
flowchart LR
    V([访客]) --> M["index.html<br/>社团招新 · 作品集"]
    V --> C["club/index.html<br/>同一页面，仅路径不同"]
    M -- "Study Archive 链接" --> S["study/index.html"]
    C -- "../study/" --> S

    M --> N{"showPage()"}
    N --> H[HOME]
    N --> MB[成员]
    N --> P[项目]
    N --> A[活动]
    N --> R["招聘<br/>招新方向 · 申请流程 · 申请表 · 招新日程"]
    R --> F["handleSubmit()<br/>显示提示后重置表单"]
    M -. "保存主题" .-> LS[(localStorage 'theme')]

    S --> J["study/js/app.js<br/>postsData + 分类筛选"]
    J --> D["study/posts/<br/>学习文章 8 篇"]
```

## Quickstart

```bash
git clone https://github.com/homesweetlove/club_recruitment.git
cd club_recruitment
python -m http.server 8000
```

| 页面 | 本地地址 |
| :--- | :--- |
| 主页（社团招新） | <http://localhost:8000/> |
| Club 路径 | <http://localhost:8000/club/> |
| Study Archive | <http://localhost:8000/study/> |

直接在浏览器中打开文件也可以运行，但更推荐用静态文件服务器启动。如果没有 Python，也可以使用 VS Code Live Server 这类工具。

## Tech Stack

| 类别 | 使用技术 |
| :--- | :--- |
| Markup | HTML5 (`lang="ko"`) |
| Style | CSS3，用 CSS Custom Properties（`--bg-primary` 等）切换主题，`@media (max-width: 768px)` |
| Script | Vanilla JavaScript、Canvas 2D API、Intersection Observer API、`requestAnimationFrame`、`localStorage` |
| Graphics | 内联 SVG 动画（`<animate>`、`<animateTransform>`） |
| Build / Backend | 无 — 不使用打包器、包管理器、服务器或数据库 |

## Repository Structure

```text
club_recruitment/
├── index.html               # 社团招新 · 作品集（内联 CSS 与 JS）
├── club/
│   └── index.html           # 与 index.html 相同，仅 Study 链接为 ../study/
├── study/
│   ├── index.html           # 学习文章列表 + 分类筛选
│   ├── css/style.css
│   ├── js/app.js            # 文章元数据、筛选、排序、渲染
│   ├── README.md
│   └── posts/               # 学习文章 8 篇
│       ├── basic-math/      # 二进制与位运算、Big O 记号
│       ├── c-language/      # 指针、动态内存分配
│       ├── python/          # 列表推导式、装饰器
│       └── software-english/# 阅读 API 文档、Git 提交信息
├── docs/
│   └── readme-cover.svg
└── README.md
```

## Notes

> [!IMPORTANT]
> **申请表是演示。** 提交后只会弹出浏览器提示（`지원서가 제출되었습니다! 검토 후 연락드리겠습니다.`），不会向服务器发送、写入数据库或发送邮件。

成员、项目、活动、招新日程等画面内容均为示例数据。若要用于真实的社团招新，需要替换这些内容。

## Deployment

若要用 GitHub Pages 部署，请在 **Settings → Pages** 中选择 `Deploy from a branch` 和 `main / (root)`。部署后的地址如下：

- Main: `https://homesweetlove.github.io/club_recruitment/`
- Study: `https://homesweetlove.github.io/club_recruitment/study/`

> 这些地址是完成部署配置后可用的路径，并不表示当前已经开启 GitHub Pages。

---

<div align="center">
  <sub>Originally created in <a href="https://github.com/zlem8952/remind.github.io">zlem8952/remind.github.io</a> · Maintained by <a href="https://github.com/homesweetlove">homesweetlove</a></sub>
</div>
