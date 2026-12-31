<p align="center">
  <a href="./README.md">English</a> |
  <a href="./README.ko.md">한국어</a> |
  <a href="./README.ja.md">日本語</a> |
  <a href="./README.zh-CN.md">简体中文</a> |
  <strong>Español</strong> |
  <a href="./README.de.md">Deutsch</a> |
  <a href="./README.fr.md">Français</a>
</p>

<div align="center">
  <img src="./docs/readme-cover.svg" alt="Portada del proyecto Club Recruitment — portafolio y archivo de estudio" width="100%" />

  <br />

  <p>
    <a href="./index.html"><img src="https://img.shields.io/badge/MAIN-PORTFOLIO-292D2B?style=for-the-badge" alt="Código de la página principal" /></a>
    <a href="./club/index.html"><img src="https://img.shields.io/badge/CLUB-RECRUITMENT-D95048?style=for-the-badge" alt="Código de la página de reclutamiento del club" /></a>
    <a href="./study/index.html"><img src="https://img.shields.io/badge/STUDY-ARCHIVE-292D2B?style=for-the-badge" alt="Código del archivo de estudio" /></a>
  </p>

  <p>
    <img src="https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white" alt="HTML5" />
    <img src="https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white" alt="CSS3" />
    <img src="https://img.shields.io/badge/JavaScript-Vanilla-F7DF1E?style=flat-square&logo=javascript&logoColor=black" alt="Vanilla JavaScript" />
    <img src="https://img.shields.io/badge/Static%20Site-No%20Build-555555?style=flat-square" alt="Sitio estático sin compilación" />
    <img src="https://img.shields.io/badge/Responsive-768px-2E8B57?style=flat-square" alt="Diseño adaptable" />
  </p>
</div>

# Sitio web de reclutamiento de club universitario · Club Recruitment Web Page

Un sitio web estático que reúne en un solo repositorio una **página de reclutamiento de club universitario (club recruitment)**, un portafolio de presentación del equipo y un **archivo de estudio (Study Archive)** de desarrollo. Está hecho solo con HTML, CSS y Vanilla JavaScript, sin framework ni paso de compilación.

---

## Overview

| | Reclutamiento del club · portafolio | Study Archive |
| :--- | :--- | :--- |
| Contenido | HOME, miembros, proyectos, actividades, contratación (áreas de reclutamiento · proceso de solicitud · formulario de solicitud · calendario de reclutamiento) | 8 artículos de estudio sobre lenguaje C, Python, inglés de software y matemáticas básicas |
| Funcionamiento | Cambio de pantallas con JavaScript dentro de un único HTML, tema oscuro/claro, partículas en canvas, escritura y otras animaciones | Filtra las tarjetas de artículos con botones de categoría y ordena de más reciente a más antiguo |
| Código | [index.html](./index.html) · [club/index.html](./club/index.html) | [study/index.html](./study/index.html) · [study/posts/](./study/posts/) |

`index.html` y `club/index.html` son la misma página; solo cambia la ruta del enlace a Study Archive (`study/` frente a `../study/`). El enlace **📚 Study Archive — 학습 노트 보기** de la pantalla principal abre el archivo de estudio.

## Features

**Página de reclutamiento del club**

- **Navegación con cambio de pantallas** — `showPage()` cambia entre las áreas HOME, miembros, proyectos, actividades y contratación, marca el menú activo y luego desplaza hasta arriba.
- **Sección de reclutamiento (contratación)** — Muestra 3 áreas de reclutamiento (desarrollador Rookie, diseñador, Programmer), un proceso de solicitud de 4 pasos (envío de documentos → prueba de programación → entrevista → anuncio de admisión) y un calendario de reclutamiento.
- **Demo del formulario de solicitud** — Recoge nombre, correo, departamento y curso, área de solicitud y motivación (obligatorios), además de una URL de portafolio (opcional). Al enviar, muestra una alerta de confirmación a los 2 segundos y restablece el formulario.
- **Tema oscuro/claro** — Se cambia con el botón o con `Alt + T`. El tema elegido se guarda en `localStorage` y se carga en la siguiente visita.
- **Atajos de teclado** — `Alt + ←` / `Alt + →` pasan a la pantalla anterior o siguiente.
- **Animaciones** — Pantalla de carga, barra de progreso de desplazamiento, partículas en canvas, efecto de escritura, interfaz con aspecto de editor de código, barras de progreso de la pila tecnológica, conteo numérico basado en `IntersectionObserver` y efecto de onda al hacer clic.
- **Diseño adaptable** — Se ajusta a pantallas estrechas con una media query `max-width: 768px`.

**Study Archive**

- Filtra las tarjetas de artículos con los botones Todo / Lenguaje C / Python / Inglés de software / Matemáticas básicas y ordena por fecha, de más reciente a más antiguo.
- Los datos de los artículos (título, etiquetas, fecha, resumen) están en un arreglo dentro de `study/js/app.js`, y cada tarjeta enlaza a un documento HTML individual bajo `study/posts/`.

## How It Fits Together

```mermaid
flowchart LR
    V([Visitante]) --> M["index.html<br/>Reclutamiento del club · portafolio"]
    V --> C["club/index.html<br/>Misma página, solo cambia la ruta"]
    M -- "Enlace a Study Archive" --> S["study/index.html"]
    C -- "../study/" --> S

    M --> N{"showPage()"}
    N --> H[HOME]
    N --> MB[Miembros]
    N --> P[Proyectos]
    N --> A[Actividades]
    N --> R["Contratación<br/>Áreas · proceso · formulario · calendario"]
    R --> F["handleSubmit()<br/>Muestra la alerta y restablece el formulario"]
    M -. "Guardar tema" .-> LS[(localStorage 'theme')]

    S --> J["study/js/app.js<br/>postsData + filtro de categoría"]
    J --> D["study/posts/<br/>8 artículos de estudio"]
```

## Quickstart

```bash
git clone https://github.com/homesweetlove/club_recruitment.git
cd club_recruitment
python -m http.server 8000
```

| Página | Dirección local |
| :--- | :--- |
| Principal (reclutamiento del club) | <http://localhost:8000/> |
| Ruta Club | <http://localhost:8000/club/> |
| Study Archive | <http://localhost:8000/study/> |

Abrir los archivos directamente en el navegador también funciona, pero se recomienda servirlos con un servidor de archivos estáticos. Si no tienes Python, puedes usar una herramienta como VS Code Live Server.

## Tech Stack

| Categoría | Tecnologías usadas |
| :--- | :--- |
| Markup | HTML5 (`lang="ko"`) |
| Style | CSS3, cambio de tema con CSS Custom Properties (`--bg-primary` y otras), `@media (max-width: 768px)` |
| Script | Vanilla JavaScript, Canvas 2D API, Intersection Observer API, `requestAnimationFrame`, `localStorage` |
| Graphics | Animación SVG en línea (`<animate>`, `<animateTransform>`) |
| Build / Backend | Ninguno — no se usa empaquetador, gestor de paquetes, servidor ni base de datos |

## Repository Structure

```text
club_recruitment/
├── index.html               # Reclutamiento del club · portafolio (CSS y JS en línea)
├── club/
│   └── index.html           # Igual que index.html; solo el enlace Study es ../study/
├── study/
│   ├── index.html           # Lista de artículos de estudio + filtro de categoría
│   ├── css/style.css
│   ├── js/app.js            # Metadatos de artículos, filtro, orden y renderizado
│   ├── README.md
│   └── posts/               # 8 artículos de estudio
│       ├── basic-math/      # Números binarios y operaciones de bits, notación Big O
│       ├── c-language/      # Punteros, asignación dinámica de memoria
│       ├── python/          # Comprensiones de listas, decoradores
│       └── software-english/# Lectura de documentación de API, mensajes de commit de Git
├── docs/
│   └── readme-cover.svg
└── README.md
```

## Notes

> [!IMPORTANT]
> **El formulario de solicitud es una demo.** Al enviarlo solo aparece una alerta del navegador (`지원서가 제출되었습니다! 검토 후 연락드리겠습니다.`) y no se envían datos a un servidor, no se guardan en una base de datos ni se envía correo.

El contenido en pantalla de miembros, proyectos, actividades, calendario de reclutamiento y demás es de ejemplo. Para usarlo en un reclutamiento real del club, hay que cambiar el contenido.

## Deployment

Para desplegar con GitHub Pages, selecciona `Deploy from a branch` y `main / (root)` en **Settings → Pages**. Tras el despliegue, las direcciones son:

- Main: `https://homesweetlove.github.io/club_recruitment/`
- Study: `https://homesweetlove.github.io/club_recruitment/study/`

> Estas direcciones son rutas que se pueden usar después de configurar el despliegue. No significa que GitHub Pages esté activado ahora.

---

<div align="center">
  <sub>Originally created in <a href="https://github.com/zlem8952/remind.github.io">zlem8952/remind.github.io</a> · Maintained by <a href="https://github.com/homesweetlove">homesweetlove</a></sub>
</div>
