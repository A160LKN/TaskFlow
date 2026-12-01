# TaskFlow

[![License: MIT](https://img.shields.io/badge/license-MIT-3d5f8a)](LICENSE)

[RU](README.md)

A task tracker in plain HTML, CSS and JavaScript — no frameworks or libraries.

**Live demo:** https://a160lkn.github.io/TaskFlow/

![TaskFlow interface: tasks with priorities, filters and progress](docs/screenshot.png)

**Automated tests:** [taskflow-autotests](https://github.com/A160LKN/taskflow-autotests) — 21 UI tests in Python, Selenium and pytest.

## About

- **Purpose:** A training web app — the target for UI test automation.
- **Problem it solves:** Practising test automation needs a stable, predictable site with clear `data-testid` locators that does not change without notice.
- **Who it is for:** Engineers starting out in test automation.
- **Status:** Complete; used as the system under test by taskflow-autotests.

## Features

- adding tasks with a priority and input validation;
- marking tasks done, editing by double click, deletion with undo;
- "All / Active / Completed" filters and search;
- progress bar and task counter;
- RU/EN language switch;
- dark and light theme (system setting by default);
- data stored in `localStorage`;
- responsive layout for phones;
- `data-testid` attributes for automated tests.

## Technical details

- **HTML:** semantic markup, accessibility attributes (`aria-label`, `role`).
- **CSS:** CSS variables for themes, Flexbox, `@keyframes` and `transition` animations, media queries, `prefers-reduced-motion` support.
- **JavaScript:** a single app state and a `render()` function, event delegation, XSS protection via `textContent`, localisation via `data-i18n`, number animation with `requestAnimationFrame`.

## Structure

```
├── index.html   — markup
├── style.css    — styles, themes and animations
└── script.js    — application logic
```

## Running

Download the repository and open `index.html` in a browser. No build or dependencies are needed.

## Authorship and license

© 2026 Aibol Kazbayev. The source code is available under the MIT License ([LICENSE](LICENSE)): you may use, modify and distribute it provided the copyright notice is kept. The project name and visual identity are not licensed.

Questions and suggestions — [aibolkazbayev@gmail.com](mailto:aibolkazbayev@gmail.com) · [LinkedIn](https://www.linkedin.com/in/aibolkazbayev/). Vulnerabilities — see the [security policy](https://github.com/A160LKN/.github/blob/main/SECURITY.md).
