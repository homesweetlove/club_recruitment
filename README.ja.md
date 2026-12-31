<p align="center">
  <a href="./README.md">English</a> |
  <a href="./README.ko.md">한국어</a> |
  <strong>日本語</strong> |
  <a href="./README.zh-CN.md">简体中文</a> |
  <a href="./README.es.md">Español</a> |
  <a href="./README.de.md">Deutsch</a> |
  <a href="./README.fr.md">Français</a>
</p>

<div align="center">
  <img src="./docs/readme-cover.svg" alt="Club Recruitment プロジェクトカバー — ポートフォリオと学習アーカイブ" width="100%" />

  <br />

  <p>
    <a href="./index.html"><img src="https://img.shields.io/badge/MAIN-PORTFOLIO-292D2B?style=for-the-badge" alt="メインページのコード" /></a>
    <a href="./club/index.html"><img src="https://img.shields.io/badge/CLUB-RECRUITMENT-D95048?style=for-the-badge" alt="サークル募集ページのコード" /></a>
    <a href="./study/index.html"><img src="https://img.shields.io/badge/STUDY-ARCHIVE-292D2B?style=for-the-badge" alt="学習アーカイブのコード" /></a>
  </p>

  <p>
    <img src="https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white" alt="HTML5" />
    <img src="https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white" alt="CSS3" />
    <img src="https://img.shields.io/badge/JavaScript-Vanilla-F7DF1E?style=flat-square&logo=javascript&logoColor=black" alt="Vanilla JavaScript" />
    <img src="https://img.shields.io/badge/Static%20Site-No%20Build-555555?style=flat-square" alt="ビルドなしの静的サイト" />
    <img src="https://img.shields.io/badge/Responsive-768px-2E8B57?style=flat-square" alt="レスポンシブレイアウト" />
  </p>
</div>

# 大学サークル募集ウェブサイト · Club Recruitment Web Page

**大学サークル募集（club recruitment）ページ**とチーム紹介ポートフォリオ、開発の**学習アーカイブ（Study Archive）**を1つのリポジトリにまとめた静的ウェブサイトです。HTML、CSS、Vanilla JavaScriptだけで作られており、フレームワークやビルド工程はありません。

---

## Overview

| | サークル募集 · ポートフォリオ | Study Archive |
| :--- | :--- | :--- |
| 内容 | HOME、メンバー、プロジェクト、活動、採用（募集分野・応募手順・応募フォーム・募集日程） | C言語、Python、ソフトウェア英語、基礎数学の学習記事 8件 |
| 動作 | 単一 HTML 内で JavaScript により画面を切り替え、ダーク/ライトテーマ、キャンバスパーティクル・タイピングなどのアニメーション | カテゴリボタンで記事カードを絞り込み、新しい順に並べ替え |
| ソース | [index.html](./index.html) · [club/index.html](./club/index.html) | [study/index.html](./study/index.html) · [study/posts/](./study/posts/) |

`index.html` と `club/index.html` は同じページで、Study Archive へのリンクパス（`study/` と `../study/`）だけが異なります。メイン画面の **📚 Study Archive — 학습 노트 보기** リンクから学習アーカイブに入ります。

## Features

**サークル募集ページ**

- **画面切り替えナビゲーション** — `showPage()` が HOME、メンバー、プロジェクト、活動、採用の領域を切り替え、アクティブなメニューを表示したあと先頭までスクロールします。
- **募集（採用）セクション** — 募集分野 3つ（Rookie 開発者、デザイナー、Programmer）、応募手順 4段階（書類提出 → コーディングテスト → 面接 → 合格発表）、募集日程表を表示します。
- **応募フォームのデモ** — 名前、メール、学科および学年、応募分野、志望動機（必須）とポートフォリオ URL（任意）を入力します。送信すると 2秒後に確認アラートを表示し、フォームを初期化します。
- **ダーク/ライトテーマ** — ボタンまたは `Alt + T` で切り替え、選択したテーマを `localStorage` に保存して次回訪問時に読み込みます。
- **キーボードショートカット** — `Alt + ←` / `Alt + →` で前・次の画面へ移動します。
- **アニメーション** — ローディング画面、スクロール進捗バー、キャンバスパーティクル、タイピング効果、コードエディタ風 UI、技術スタックの進捗バー、`IntersectionObserver` による数値カウント、クリックのリップル効果。
- **レスポンシブレイアウト** — `max-width: 768px` のメディアクエリで狭い画面に合わせます。

**Study Archive**

- すべて / C言語 / Python / ソフトウェア英語 / 基礎数学のフィルタボタンで記事カードを絞り込み、日付の新しい順に並べ替えます。
- 記事データ（タイトル、タグ、日付、要約）は `study/js/app.js` 内の配列に入っており、各カードは `study/posts/` 配下の個別 HTML 文書へリンクします。

## How It Fits Together

```mermaid
flowchart LR
    V([訪問者]) --> M["index.html<br/>サークル募集 · ポートフォリオ"]
    V --> C["club/index.html<br/>同じページ、パスだけ異なる"]
    M -- "Study Archive リンク" --> S["study/index.html"]
    C -- "../study/" --> S

    M --> N{"showPage()"}
    N --> H[HOME]
    N --> MB[メンバー]
    N --> P[プロジェクト]
    N --> A[活動]
    N --> R["採用<br/>募集分野 · 応募手順 · 応募フォーム · 募集日程"]
    R --> F["handleSubmit()<br/>アラート表示後にフォームを初期化"]
    M -. "テーマを保存" .-> LS[(localStorage 'theme')]

    S --> J["study/js/app.js<br/>postsData + カテゴリフィルタ"]
    J --> D["study/posts/<br/>学習記事 8件"]
```

## Quickstart

```bash
git clone https://github.com/homesweetlove/club_recruitment.git
cd club_recruitment
python -m http.server 8000
```

| ページ | ローカルアドレス |
| :--- | :--- |
| メイン（サークル募集） | <http://localhost:8000/> |
| Club パス | <http://localhost:8000/club/> |
| Study Archive | <http://localhost:8000/study/> |

ファイルをブラウザで直接開いても動作しますが、静的ファイルサーバーで配信する方法を推奨します。Python がない場合は、VS Code Live Server のようなツールを使っても構いません。

## Tech Stack

| 区分 | 使用技術 |
| :--- | :--- |
| Markup | HTML5 (`lang="ko"`) |
| Style | CSS3、CSS Custom Properties（`--bg-primary` など）によるテーマ切り替え、`@media (max-width: 768px)` |
| Script | Vanilla JavaScript、Canvas 2D API、Intersection Observer API、`requestAnimationFrame`、`localStorage` |
| Graphics | インライン SVG アニメーション（`<animate>`、`<animateTransform>`） |
| Build / Backend | なし — バンドラ、パッケージマネージャ、サーバー、データベースは使いません |

## Repository Structure

```text
club_recruitment/
├── index.html               # サークル募集 · ポートフォリオ（CSS・JS はインライン）
├── club/
│   └── index.html           # index.html と同一、Study リンクのみ ../study/
├── study/
│   ├── index.html           # 学習記事一覧 + カテゴリフィルタ
│   ├── css/style.css
│   ├── js/app.js            # 記事メタデータ、フィルタ、並べ替え、描画
│   ├── README.md
│   └── posts/               # 学習記事 8件
│       ├── basic-math/      # 二進数とビット演算、Big O 記法
│       ├── c-language/      # ポインタ、動的メモリ割り当て
│       ├── python/          # リスト内包表記、デコレータ
│       └── software-english/# API ドキュメントの読み方、Git コミットメッセージ
├── docs/
│   └── readme-cover.svg
└── README.md
```

## Notes

> [!IMPORTANT]
> **応募フォームはデモです。** 送信してもブラウザのアラート（`지원서가 제출되었습니다! 검토 후 연락드리겠습니다.`）が表示されるだけで、サーバー送信・DB 保存・メール送信は行いません。

メンバー、プロジェクト、活動、募集日程など画面上の内容はサンプルデータです。実際のサークル募集に使うには、内容を差し替える必要があります。

## Deployment

GitHub Pages でデプロイするには、**Settings → Pages** で `Deploy from a branch`、`main / (root)` を選択します。デプロイ後のアドレスは次のとおりです。

- Main: `https://homesweetlove.github.io/club_recruitment/`
- Study: `https://homesweetlove.github.io/club_recruitment/study/`

> このアドレスはデプロイ設定後に使えるパスです。現在 GitHub Pages が有効になっているという意味ではありません。

---

<div align="center">
  <sub>Originally created in <a href="https://github.com/zlem8952/remind.github.io">zlem8952/remind.github.io</a> · Maintained by <a href="https://github.com/homesweetlove">homesweetlove</a></sub>
</div>
