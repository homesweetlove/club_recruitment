<p align="center">
  <a href="./README.md">English</a> |
  <a href="./README.ko.md">한국어</a> |
  <a href="./README.ja.md">日本語</a> |
  <a href="./README.zh-CN.md">简体中文</a> |
  <a href="./README.es.md">Español</a> |
  <strong>Deutsch</strong> |
  <a href="./README.fr.md">Français</a>
</p>

<div align="center">
  <img src="./docs/readme-cover.svg" alt="Club-Recruitment-Projektcover — Portfolio und Lernarchiv" width="100%" />

  <br />

  <p>
    <a href="./index.html"><img src="https://img.shields.io/badge/MAIN-PORTFOLIO-292D2B?style=for-the-badge" alt="Code der Hauptseite" /></a>
    <a href="./club/index.html"><img src="https://img.shields.io/badge/CLUB-RECRUITMENT-D95048?style=for-the-badge" alt="Code der Club-Recruiting-Seite" /></a>
    <a href="./study/index.html"><img src="https://img.shields.io/badge/STUDY-ARCHIVE-292D2B?style=for-the-badge" alt="Code des Lernarchivs" /></a>
  </p>

  <p>
    <img src="https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white" alt="HTML5" />
    <img src="https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white" alt="CSS3" />
    <img src="https://img.shields.io/badge/JavaScript-Vanilla-F7DF1E?style=flat-square&logo=javascript&logoColor=black" alt="Vanilla JavaScript" />
    <img src="https://img.shields.io/badge/Static%20Site-No%20Build-555555?style=flat-square" alt="Statische Website ohne Build" />
    <img src="https://img.shields.io/badge/Responsive-768px-2E8B57?style=flat-square" alt="Responsives Layout" />
  </p>
</div>

# Website zur Aufnahme in einen Universitätsclub · Club Recruitment Web Page

Eine statische Website, die eine **Seite zur Aufnahme in einen Universitätsclub (club recruitment)**, ein Teamvorstellungs-Portfolio und ein Entwicklungs-**Lernarchiv (Study Archive)** in einem Repository zusammenführt. Sie ist nur mit HTML, CSS und Vanilla JavaScript gebaut, ohne Framework und ohne Build-Schritt.

---

## Overview

| | Club-Aufnahme · Portfolio | Study Archive |
| :--- | :--- | :--- |
| Inhalt | HOME, Mitglieder, Projekte, Aktivitäten, Recruiting (Aufnahmebereiche · Bewerbungsablauf · Bewerbungsformular · Aufnahmezeitplan) | 8 Lernbeiträge zu C, Python, Software-Englisch und Grundlagenmathematik |
| Verhalten | Bildschirmwechsel mit JavaScript in einer einzigen HTML-Datei, dunkles/helles Theme, Canvas-Partikel, Tipp-Effekt und weitere Animationen | Beitragskarten mit Kategorie-Schaltflächen filtern, neueste zuerst sortieren |
| Quellcode | [index.html](./index.html) · [club/index.html](./club/index.html) | [study/index.html](./study/index.html) · [study/posts/](./study/posts/) |

`index.html` und `club/index.html` sind dieselbe Seite; nur der Linkpfad zum Study Archive (`study/` bzw. `../study/`) unterscheidet sich. Über den Link **📚 Study Archive — 학습 노트 보기** auf dem Hauptbildschirm gelangt man ins Lernarchiv.

## Features

**Seite zur Club-Aufnahme**

- **Navigation mit Bildschirmwechsel** — `showPage()` wechselt zwischen den Bereichen HOME, Mitglieder, Projekte, Aktivitäten und Recruiting, markiert das aktive Menü und scrollt dann nach oben.
- **Aufnahme-(Recruiting-)Bereich** — Zeigt 3 Aufnahmebereiche (Rookie-Entwickler, Designer, Programmer), einen 4-stufigen Bewerbungsablauf (Unterlagen einreichen → Coding-Test → Vorstellungsgespräch → Bekanntgabe der Aufnahme) und einen Aufnahmezeitplan.
- **Demo des Bewerbungsformulars** — Erfasst Name, E-Mail, Fachbereich und Semester, Bewerbungsbereich und Motivation (Pflicht) sowie eine Portfolio-URL (optional). Nach dem Absenden erscheint nach 2 Sekunden ein Bestätigungshinweis, und das Formular wird zurückgesetzt.
- **Dunkles/helles Theme** — Umschalten per Schaltfläche oder `Alt + T`. Das gewählte Theme wird in `localStorage` gespeichert und beim nächsten Besuch geladen.
- **Tastenkürzel** — `Alt + ←` / `Alt + →` wechseln zum vorherigen bzw. nächsten Bildschirm.
- **Animationen** — Ladebildschirm, Scroll-Fortschrittsbalken, Canvas-Partikel, Tipp-Effekt, UI im Stil eines Code-Editors, Fortschrittsbalken des Tech-Stacks, zahlenbasiertes Hochzählen mit `IntersectionObserver` und ein Klick-Ripple-Effekt.
- **Responsives Layout** — Passt sich schmalen Bildschirmen mit einer Media Query `max-width: 768px` an.

**Study Archive**

- Filtert Beitragskarten mit den Schaltflächen Alle / C / Python / Software-Englisch / Grundlagenmathematik und sortiert nach Datum, neueste zuerst.
- Die Beitragsdaten (Titel, Tags, Datum, Zusammenfassung) liegen in einem Array in `study/js/app.js`, und jede Karte verweist auf ein einzelnes HTML-Dokument unter `study/posts/`.

## How It Fits Together

```mermaid
flowchart LR
    V([Besucher]) --> M["index.html<br/>Club-Aufnahme · Portfolio"]
    V --> C["club/index.html<br/>Dieselbe Seite, nur anderer Pfad"]
    M -- "Study-Archive-Link" --> S["study/index.html"]
    C -- "../study/" --> S

    M --> N{"showPage()"}
    N --> H[HOME]
    N --> MB[Mitglieder]
    N --> P[Projekte]
    N --> A[Aktivitäten]
    N --> R["Recruiting<br/>Bereiche · Ablauf · Formular · Zeitplan"]
    R --> F["handleSubmit()<br/>Hinweis anzeigen, dann Formular zurücksetzen"]
    M -. "Theme speichern" .-> LS[(localStorage 'theme')]

    S --> J["study/js/app.js<br/>postsData + Kategoriefilter"]
    J --> D["study/posts/<br/>8 Lernbeiträge"]
```

## Quickstart

```bash
git clone https://github.com/homesweetlove/club_recruitment.git
cd club_recruitment
python -m http.server 8000
```

| Seite | Lokale Adresse |
| :--- | :--- |
| Hauptseite (Club-Aufnahme) | <http://localhost:8000/> |
| Club-Pfad | <http://localhost:8000/club/> |
| Study Archive | <http://localhost:8000/study/> |

Die Dateien funktionieren auch, wenn man sie direkt im Browser öffnet; empfohlen ist jedoch, sie über einen statischen Dateiserver bereitzustellen. Ohne Python kann man auch ein Werkzeug wie VS Code Live Server verwenden.

## Tech Stack

| Kategorie | Verwendete Technologien |
| :--- | :--- |
| Markup | HTML5 (`lang="ko"`) |
| Style | CSS3, Theme-Wechsel mit CSS Custom Properties (`--bg-primary` und weitere), `@media (max-width: 768px)` |
| Script | Vanilla JavaScript, Canvas 2D API, Intersection Observer API, `requestAnimationFrame`, `localStorage` |
| Graphics | Inline-SVG-Animation (`<animate>`, `<animateTransform>`) |
| Build / Backend | Keine — es werden kein Bundler, Paketmanager, Server oder Datenbank verwendet |

## Repository Structure

```text
club_recruitment/
├── index.html               # Club-Aufnahme · Portfolio (CSS und JS inline)
├── club/
│   └── index.html           # Wie index.html; nur der Study-Link ist ../study/
├── study/
│   ├── index.html           # Liste der Lernbeiträge + Kategoriefilter
│   ├── css/style.css
│   ├── js/app.js            # Beitragsmetadaten, Filter, Sortierung, Rendering
│   ├── README.md
│   └── posts/               # 8 Lernbeiträge
│       ├── basic-math/      # Binärzahlen und Bitoperationen, Big-O-Notation
│       ├── c-language/      # Zeiger, dynamische Speicherzuweisung
│       ├── python/          # List Comprehensions, Decorators
│       └── software-english/# API-Dokumentation lesen, Git-Commit-Nachrichten
├── docs/
│   └── readme-cover.svg
└── README.md
```

## Notes

> [!IMPORTANT]
> **Das Bewerbungsformular ist eine Demo.** Beim Absenden erscheint nur ein Browserhinweis (`지원서가 제출되었습니다! 검토 후 연락드리겠습니다.`); es werden keine Daten an einen Server gesendet, in einer Datenbank gespeichert oder per E-Mail verschickt.

Mitglieder, Projekte, Aktivitäten, Aufnahmezeitplan und weitere Bildschirminhalte sind Beispieldaten. Für eine echte Club-Aufnahme müssen die Inhalte geändert werden.

## Deployment

Für die Bereitstellung mit GitHub Pages unter **Settings → Pages** `Deploy from a branch` und `main / (root)` wählen. Nach der Bereitstellung lauten die Adressen:

- Main: `https://homesweetlove.github.io/club_recruitment/`
- Study: `https://homesweetlove.github.io/club_recruitment/study/`

> Diese Adressen sind Pfade, die nach der Deployment-Konfiguration genutzt werden können. Das bedeutet nicht, dass GitHub Pages derzeit aktiviert ist.

---

<div align="center">
  <sub>Originally created in <a href="https://github.com/zlem8952/remind.github.io">zlem8952/remind.github.io</a> · Maintained by <a href="https://github.com/homesweetlove">homesweetlove</a></sub>
</div>
