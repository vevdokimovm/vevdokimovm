# Vasilii Evdokimov

<!-- STATUS -->
> **Сейчас:** `v1.1.2` · 2026-08-29 · Пересборка: архив содержал устаревший канон
> где стоим — [`WATCHLOG.md`](WATCHLOG.md) §0.
<!-- /STATUS -->

**Backend & data engineer.** Python, FastAPI, PostgreSQL — decision-support systems,
data pipelines and analytics you can reproduce from raw inputs.

[![Email](https://img.shields.io/badge/email-vevdokimovm3%40proton.me-2b2d42?style=flat-square)](mailto:vevdokimovm3@proton.me)
[![Telegram](https://img.shields.io/badge/telegram-vmevdokimov-26A5E4?style=flat-square&logo=telegram&logoColor=white)](https://t.me/vmevdokimov)
[![LinkedIn](https://img.shields.io/badge/linkedin-in%2Fvmevdokimov-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/vmevdokimov/)

<br>

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)
![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)

---

## Что это и зачем

Публичный GitHub-профиль (репозиторий `vevdokimovm/vevdokimovm`, спецрепа, README которой
GitHub показывает на странице профиля). Витрина человека для международного найма —
не портфолио проектов (это `vevdokimovm.github.io`) и не стратегия трудоустройства
(это `career`, приватная). Обновлена и опубликована 25.08.2026 по прямому запросу
владельца, образец — референс `mdportnov.pdf`.

_Перенесено из [`MANIFEST.md`](MANIFEST.md) §1 — единственного места, где это написано человеком._

## What I actually do

- **Decision-support systems.** Not dashboards that show numbers — systems that
  recommend an action and can explain why. My bachelor's thesis is one, backed by
  an empirical study I designed and ran myself.
- **Reproducible analytics.** Every figure in my reports rebuilds from the raw data
  with one command. If it doesn't reproduce, it doesn't ship.
- **Methodology over vibes.** Confidence intervals instead of averages, pre-registered
  predictions instead of hindsight, stated limits instead of silent assumptions.

---

## Selected work

| Project | What it is |
|---|---|
| **[finpilot](https://github.com/vevdokimovm/finpilot)** | Decision-support system for personal finance: allocates free cash flow across debt, reserve and goals. FastAPI + PostgreSQL, explainable decision model. My BSc thesis, defended at NUST MISIS. |
| **[game-analytics-engine](https://github.com/vevdokimovm/game-analytics-engine)** | Domain-pluggable engine for competitive-play analysis — games plug in via a six-point contract: percentiles, Wilson intervals, meta drift. Adapters: Dota 2, chess. Response caching and snapshot/drift history over time. |
| **[claude-usage](https://github.com/vevdokimovm/claude-usage)** | Where your Claude Code budget actually goes: context growth, cost per turn, cache-write split, machine-readable limit resets. Local session logs only. CSV export, session-history snapshots. |
| **[algorithms-site](https://github.com/vevdokimovm/algorithms-site)** | Algorithms explained the way I wanted them at sixteen: idea → interactive visualisation → the three places it actually breaks → a task with a checker. Single HTML file, light/dark theme. |
| **[vk-graph](https://github.com/vevdokimovm/vk-graph)** | 3D visualisation of a VK friend graph — FastAPI backend, interactive frontend, JSON and GraphML export. |
| **[salvation](https://github.com/vevdokimovm/salvation)** | Christian practice journal: eight sections with scripture-based self-check questions. Counts what was done, never scores who you are. Single HTML file, no build. |
| **[vevdokimovm.github.io](https://vevdokimovm.github.io/)** | Role-switching résumé site (backend / analyst / DevOps / C++), two languages, print gives a ready résumé for the selected role. Content lives in one JSON, no code changes needed. |

---

## Background

**BSc, Computer Science and Engineering** — NUST MISIS, Moscow (2022–2026), defended.
Before that: **Applied Mathematics and Informatics, MEPhI** (2019–2022) — analysis,
linear algebra, complex analysis, differential equations, probability and statistics.

- **Thesis — FinPilot:** a decision-support system for choosing a personal financial
  strategy. Backed by an author-designed 62-question survey, **n = 385 respondents**
  (cleaned sample 375); the anonymised dataset is published with the work.
  Implementation act signed by an industry partner.
- **Publication:** research article accepted by a peer-reviewed RSCI journal;
  an extended version prepared for a Scopus / Web of Science submission.
- **A. A. Bochvar Academic Competition** (NUST MISIS): submitted project report,
  abstracts and presentations in Russian and English.
- **Internship — VK Education** (summer 2025): chat-bot development for a VK community.
- **Currently:** applying for a Master's in Computer Engineering at NUST MISIS —
  enrollment consent submitted, position within the budget quota.

---

## Stack

![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-D71F00?style=flat-square&logo=sqlalchemy&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white)
![Poetry](https://img.shields.io/badge/Poetry-60A5FA?style=flat-square&logo=poetry&logoColor=white)

**Data & methods:** statistical modelling — Wilson intervals, Elo, regression · matplotlib
**Practices:** reproducible pipelines · regression test suites · design records (ADR) · post-mortems

---

## Currently building

- **A research engine** — the scientific method as a product: hypothesis, design of
  experiment, control, pre-registration, independent review. The game analytics engine
  turned out to be one instance of it; the open question is whether the general case
  holds for a third domain without special cases. Written down as a skeleton with an
  exit criterion, not started as code — abstractions are extracted from the second and
  third case, never designed before the first.
- **A third domain adapter for game-analytics-engine** — the six-point contract has
  held for two very different games (Dota 2, chess); a third is the actual test of
  whether the abstraction is real or just convenient for two data points.

---

## Languages

Russian — native · English — working proficiency, preparing for IELTS Academic.

Open to backend and data roles, including relocation.

## Структура

<!-- STRUCTURE:AUTO:START -->
| Папка | Файлов | Что внутри по существу |
|---|---|---|
| [`reports/`](reports/) | 2 | Ревизия репы — 26.08.2026 |

_Столбец «что внутри» собран из `MANIFEST.md` §3, где он есть, иначе из заголовков самих файлов. Ничего не сочинено: где описания нет — так и написано._
<!-- STRUCTURE:AUTO:END -->
