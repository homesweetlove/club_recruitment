<p align="center">
  <a href="./README.md">English</a> |
  <a href="./README.ko.md">한국어</a> |
  <a href="./README.ja.md">日本語</a> |
  <a href="./README.zh-CN.md">简体中文</a> |
  <a href="./README.es.md">Español</a> |
  <a href="./README.de.md">Deutsch</a> |
  <strong>Français</strong>
</p>

<div align="center">
  <img src="./docs/readme-cover.svg" alt="Couverture du projet Club Recruitment — portfolio et archive d’étude" width="100%" />

  <br />

  <p>
    <a href="./index.html"><img src="https://img.shields.io/badge/MAIN-PORTFOLIO-292D2B?style=for-the-badge" alt="Code de la page principale" /></a>
    <a href="./club/index.html"><img src="https://img.shields.io/badge/CLUB-RECRUITMENT-D95048?style=for-the-badge" alt="Code de la page de recrutement du club" /></a>
    <a href="./study/index.html"><img src="https://img.shields.io/badge/STUDY-ARCHIVE-292D2B?style=for-the-badge" alt="Code de l’archive d’étude" /></a>
  </p>

  <p>
    <img src="https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white" alt="HTML5" />
    <img src="https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white" alt="CSS3" />
    <img src="https://img.shields.io/badge/JavaScript-Vanilla-F7DF1E?style=flat-square&logo=javascript&logoColor=black" alt="Vanilla JavaScript" />
    <img src="https://img.shields.io/badge/Static%20Site-No%20Build-555555?style=flat-square" alt="Site statique sans build" />
    <img src="https://img.shields.io/badge/Responsive-768px-2E8B57?style=flat-square" alt="Mise en page responsive" />
  </p>
</div>

# Site web de recrutement de club universitaire · Club Recruitment Web Page

Un site web statique qui réunit dans un seul dépôt une **page de recrutement de club universitaire (club recruitment)**, un portfolio de présentation de l’équipe et une **archive d’étude (Study Archive)** de développement. Il est réalisé uniquement avec HTML, CSS et Vanilla JavaScript, sans framework ni étape de build.

---

## Overview

| | Recrutement du club · portfolio | Study Archive |
| :--- | :--- | :--- |
| Contenu | HOME, membres, projets, activités, recrutement (domaines de recrutement · processus de candidature · formulaire de candidature · calendrier de recrutement) | 8 articles d’étude sur le langage C, Python, l’anglais logiciel et les mathématiques de base |
| Fonctionnement | Changement d’écrans avec JavaScript dans un seul fichier HTML, thème sombre/clair, particules canvas, effet de frappe et autres animations | Filtre les cartes d’articles avec des boutons de catégorie, trie du plus récent au plus ancien |
| Source | [index.html](./index.html) · [club/index.html](./club/index.html) | [study/index.html](./study/index.html) · [study/posts/](./study/posts/) |

`index.html` et `club/index.html` sont la même page ; seul le chemin du lien vers Study Archive (`study/` contre `../study/`) diffère. Le lien **📚 Study Archive — 학습 노트 보기** de l’écran principal ouvre l’archive d’étude.

## Features

**Page de recrutement du club**

- **Navigation par changement d’écrans** — `showPage()` bascule entre les zones HOME, membres, projets, activités et recrutement, marque le menu actif, puis fait défiler vers le haut.
- **Section recrutement** — Affiche 3 domaines de recrutement (développeur Rookie, designer, Programmer), un processus de candidature en 4 étapes (dépôt du dossier → test de code → entretien → annonce d’admission) et un calendrier de recrutement.
- **Démo du formulaire de candidature** — Recueille le nom, l’e-mail, le département et l’année, le domaine de candidature et la motivation (obligatoires), ainsi qu’une URL de portfolio (facultative). À l’envoi, une alerte de confirmation s’affiche après 2 secondes et le formulaire est réinitialisé.
- **Thème sombre/clair** — Basculer avec le bouton ou `Alt + T`. Le thème choisi est enregistré dans `localStorage` et rechargé à la visite suivante.
- **Raccourcis clavier** — `Alt + ←` / `Alt + →` passent à l’écran précédent ou suivant.
- **Animations** — Écran de chargement, barre de progression du défilement, particules canvas, effet de frappe, interface de type éditeur de code, barres de progression de la pile technique, comptage numérique basé sur `IntersectionObserver`, et effet d’ondulation au clic.
- **Mise en page responsive** — S’adapte aux écrans étroits avec une media query `max-width: 768px`.

**Study Archive**

- Filtre les cartes d’articles avec les boutons Tous / Langage C / Python / Anglais logiciel / Mathématiques de base, et trie par date du plus récent au plus ancien.
- Les données des articles (titre, tags, date, résumé) se trouvent dans un tableau à l’intérieur de `study/js/app.js`, et chaque carte pointe vers un document HTML distinct sous `study/posts/`.

## How It Fits Together

```mermaid
flowchart LR
    V([Visiteur]) --> M["index.html<br/>Recrutement du club · portfolio"]
    V --> C["club/index.html<br/>Même page, seul le chemin diffère"]
    M -- "Lien Study Archive" --> S["study/index.html"]
    C -- "../study/" --> S

    M --> N{"showPage()"}
    N --> H[HOME]
    N --> MB[Membres]
    N --> P[Projets]
    N --> A[Activités]
    N --> R["Recrutement<br/>Domaines · processus · formulaire · calendrier"]
    R --> F["handleSubmit()<br/>Affiche l’alerte puis réinitialise le formulaire"]
    M -. "Enregistrer le thème" .-> LS[(localStorage 'theme')]

    S --> J["study/js/app.js<br/>postsData + filtre de catégorie"]
    J --> D["study/posts/<br/>8 articles d’étude"]
```

## Quickstart

```bash
git clone https://github.com/homesweetlove/club_recruitment.git
cd club_recruitment
python -m http.server 8000
```

| Page | Adresse locale |
| :--- | :--- |
| Principale (recrutement du club) | <http://localhost:8000/> |
| Chemin Club | <http://localhost:8000/club/> |
| Study Archive | <http://localhost:8000/study/> |

Ouvrir les fichiers directement dans le navigateur fonctionne aussi, mais il est recommandé de les servir avec un serveur de fichiers statiques. Sans Python, vous pouvez utiliser un outil comme VS Code Live Server.

## Tech Stack

| Catégorie | Technologies utilisées |
| :--- | :--- |
| Markup | HTML5 (`lang="ko"`) |
| Style | CSS3, changement de thème avec les CSS Custom Properties (`--bg-primary` et autres), `@media (max-width: 768px)` |
| Script | Vanilla JavaScript, Canvas 2D API, Intersection Observer API, `requestAnimationFrame`, `localStorage` |
| Graphics | Animation SVG inline (`<animate>`, `<animateTransform>`) |
| Build / Backend | Aucun — pas de bundler, de gestionnaire de paquets, de serveur ni de base de données |

## Repository Structure

```text
club_recruitment/
├── index.html               # Recrutement du club · portfolio (CSS et JS inline)
├── club/
│   └── index.html           # Identique à index.html ; seul le lien Study est ../study/
├── study/
│   ├── index.html           # Liste des articles d’étude + filtre de catégorie
│   ├── css/style.css
│   ├── js/app.js            # Métadonnées des articles, filtre, tri, rendu
│   ├── README.md
│   └── posts/               # 8 articles d’étude
│       ├── basic-math/      # Nombres binaires et opérations bit à bit, notation Big O
│       ├── c-language/      # Pointeurs, allocation dynamique de mémoire
│       ├── python/          # Compréhensions de listes, décorateurs
│       └── software-english/# Lecture de documentation d’API, messages de commit Git
├── docs/
│   └── readme-cover.svg
└── README.md
```

## Notes

> [!IMPORTANT]
> **Le formulaire de candidature est une démo.** L’envoi affiche seulement une alerte du navigateur (`지원서가 제출되었습니다! 검토 후 연락드리겠습니다.`) et n’envoie rien à un serveur, n’enregistre rien en base de données et n’envoie pas d’e-mail.

Les membres, projets, activités, le calendrier de recrutement et les autres contenus à l’écran sont des données d’exemple. Pour un recrutement réel du club, il faut modifier le contenu.

## Deployment

Pour déployer avec GitHub Pages, sélectionnez `Deploy from a branch` et `main / (root)` dans **Settings → Pages**. Après le déploiement, les adresses sont :

- Main: `https://homesweetlove.github.io/club_recruitment/`
- Study: `https://homesweetlove.github.io/club_recruitment/study/`

> Ces adresses sont des chemins utilisables après la configuration du déploiement. Cela ne signifie pas que GitHub Pages est actuellement activé.

---

<div align="center">
  <sub>Originally created in <a href="https://github.com/zlem8952/remind.github.io">zlem8952/remind.github.io</a> · Maintained by <a href="https://github.com/homesweetlove">homesweetlove</a></sub>
</div>
