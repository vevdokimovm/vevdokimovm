# Vasilii Evdokimov

**Backend & data engineer.** Python, FastAPI, PostgreSQL — decision-support systems,
data pipelines and analytics you can reproduce from raw inputs.

[![Email](https://img.shields.io/badge/email-vevdokimovm3%40proton.me-2b2d42?style=flat-square)](mailto:vevdokimovm3@proton.me)
[![Telegram](https://img.shields.io/badge/telegram-vmevdokimov-26A5E4?style=flat-square&logo=telegram&logoColor=white)](https://t.me/vmevdokimov)

[![LinkedIn](https://img.shields.io/badge/linkedin-in%2Fvmevdokimov-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/vmevdokimov/)

---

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
| **[game-analytics-engine](https://github.com/vevdokimovm/game-analytics-engine)** | A domain-pluggable engine for competitive-play analysis. A game plugs in through a six-point contract; percentiles, Wilson intervals and meta drift above it know nothing about the game. Adapters: Dota 2, chess. |
| **[claude-usage](https://github.com/vevdokimovm/claude-usage)** | Where your Claude Code budget actually goes: context growth, cost per turn by context bucket, cache write split, machine-readable limit resets. Reads local session logs; three format traps documented and tested. |
| **[algorithms-site](https://github.com/vevdokimovm/algorithms-site)** | Algorithms explained the way I wanted them at sixteen: idea → interactive visualisation → the three places it actually breaks → a task with a checker. Single HTML file. |
| **[vk-graph](https://github.com/vevdokimovm/vk-graph)** | 3D visualisation of a VK friend graph — FastAPI backend, interactive frontend, JSON and GraphML export. |
| **[salvation](https://github.com/vevdokimovm/salvation)** | Christian practice journal: eight sections with scripture-based self-check questions. Counts what was done, never scores who you are. Single HTML file, no build. |

Also public: **[bron-kerbosch](https://github.com/vevdokimovm/bron-kerbosch)**
(maximal-clique search, baseline vs pivot-optimised) and
**[health-report-generator](https://github.com/vevdokimovm/health-report-generator)**
(health metrics, clean architecture, Docker).

---

## Background

**BSc, Computer Science and Engineering** — NUST MISIS, Moscow (2022–2026).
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

---

## Stack

**Languages:** Python · SQL · C++ (academic) · JavaScript
**Backend:** FastAPI · SQLAlchemy · PostgreSQL · SQLite
**Data:** pandas · NumPy · matplotlib · statistical modelling (Wilson intervals, Elo, regression)
**Tooling:** Docker · Poetry · pytest · Git · Linux/macOS
**Practices:** reproducible pipelines · regression test suites · design records (ADR) · post-mortems

---

## Currently building

- **A research engine** — the scientific method as a product: hypothesis, design of
  experiment, control, pre-registration, independent review. The game analytics engine
  turned out to be one instance of it; the open question is whether the general case
  holds for a third domain without special cases. Written down as a skeleton with an
  exit criterion, not started as code — abstractions are extracted from the second and
  third case, never designed before the first.
- **Snapshot history for claude-usage** — cost trends across weeks, not single sessions.

---

## Languages

Russian — native · English — working proficiency, preparing for IELTS Academic.

Open to backend and data roles, including relocation.
