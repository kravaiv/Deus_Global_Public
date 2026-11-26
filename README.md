# DEUS PLATFORM: QUANTITATIVE MACRO ORACLE & EXECUTION ANALYTICS ECOSYSTEM

[![Specification](https://img.shields.io/badge/Specification-IEEE%201016%20Conventions-purple.svg)]()
[![TypeScript](https://img.shields.io/badge/TypeScript-5.x-blue.svg)]()
[![Next.js](https://img.shields.io/badge/Next.js-15%20(Turbopack)-black.svg)]()
[![React](https://img.shields.io/badge/React-19-blue.svg)]()
[![Python](https://img.shields.io/badge/Python-3.11+-yellow.svg)]()
[![Storage](https://img.shields.io/badge/Storage-SQLite%203%20WAL%20Online%20Backup-orange.svg)]()
[![AI Governance](https://img.shields.io/badge/AI%20Governance-Gemini%20%2B%20VADER%20Circuit%20Breaker-green.svg)]()
[![Methodology](https://img.shields.io/badge/Methodology-Walk--Forward%20OOS-brightgreen.svg)]()

---

> [!NOTE]
> **Repository Scope & Intellectual Property Protection**:
> This repository serves as a **System Architecture & Quantitative Engineering Showcase** presenting the end-to-end integration of the **Deus Platform**. The ecosystem combines the Python **Deus Core** quantitative macro engine, the **Next.js 15 / React 19 / TypeScript** web hub (`/deus` & `/statistics`), and the adapted **LuxAlgo open-source Trade Journal** foundation.
> Production runtime models, proprietary factor weights, calibrated thresholds, asset selection tiers, sub-model coefficients, and institutional access tokens are excluded as commercial intellectual property and maintained in a private monorepo.

---

## Documentation Suite & Specifications

| Document | Scope & Focus | Standards / Conventions |
|---|---|---|
| [System Architecture Specification](ARCHITECTURE.md) | Monorepo topology (`apps/web` + `packages/deus-engine`), SQLite WAL IPC & POSIX `fcntl` lock preservation via Online Backup API, `/api/deus/*` & `/statistics` contracts, symbolic math core, and security boundaries. | IEEE 1016 SDD |
| [Quantitative Methodology & Risk Architecture](PROJECT_OVERVIEW.md) | Multi-frequency PIT normalization, smooth $\tanh$ composite compression, event-driven surprise aggregation, zero-lag intervention tail-risk veto, multi-asset portfolio engine, and anti-overfitting validation discipline. | Quantitative Engineering / Empirical Validation |
| [System Integrity & AI Governance](GOVERNANCE_AND_RELIABILITY.md) | AI governance (bounded scalar transduction, deterministic VADER circuit breaker, grounded CoT Macro QA), on-demand parallel data-feed health telemetry, and multi-process SQLite WAL concurrency. | AI Safety / Data Governance / Systems Reliability |

---

## 1. System Abstract & Platform Ecosystem

The **Deus Platform** is an institutional-grade quantitative macroeconomic oracle and execution analytics ecosystem across the G8 currency universe (USD, EUR, GBP, JPY, CHF, AUD, CAD, NZD), major equity indices, and benchmark commodities.

The platform operates across three interconnected layers:
1. **Quantitative Macro & Multi-Asset Engine (`packages/deus-engine`):** A vectorized Python signal processing pipeline that ingests macroeconomic indicators, normalizes heterogeneous time series via frequency-adaptive Point-in-Time (PIT) rolling Z-scores, aggregates official economic surprise releases with exponential decay, applies smooth nonlinear $\tanh$ composite compression, evaluates cross-sectional differentials, and runs a parallel multi-asset index/commodity portfolio engine with gap-aware volatility stop-loss and cooldown state management.
2. **Institutional Web Hub (`apps/web` — Next.js 15 / React 19 / TypeScript):** A full-stack web application hosting the proprietary `/deus` intelligence workspace (Scores & Signals, Gemini Intelligence, Event-Driven Surprise & Position Sizer, Grounded Macro QA, Signals History) alongside the `/statistics` risk-normalized live-vs-backtest attribution engine and on-demand data-feed health telemetry (`/api/deus/health`).
3. **Execution Analytics & Trade Journal Foundation:** Adapted from the open-source LuxAlgo Trade Journal (MIT), managing multi-account trade logging, broker statement imports, execution replay, and prop firm consistency tracking.

---

## 2. Component Provenance & Attribution Matrix

| Component Category | Subsystem / Module | Ownership & Attribution | Description & License |
|---|---|---|---|
| **Quantitative Core** | `packages/deus-engine/modules/`<br>`execution/veto_filters.py` | **Proprietary Engineering** | Frequency-adaptive PIT Z-score normalizer, $\tanh$ composite compression, cycle blender, event-driven surprise aggregator, 28-pair matrix, multi-asset index/commodity scoring, and zero-lag intervention veto. |
| **AI Governance & NLP** | `modules/data_ingestion/`<br>`runners/runner_gemini_rss.py`<br>`runners/runner_qa.py` | **Proprietary Engineering** | Bounded scalar LLM transducer ($[-1.0, +1.0]$), deterministic offline VADER circuit breaker, and grounded Chain-of-Thought Macro QA reflection engine. |
| **Telemetry & Health** | `scripts/telegram_bot.py`<br>`runners/runner_sources_health.py` | **Proprietary Engineering** | Asynchronous Telegram alerting daemon and parallel on-demand data-feed health diagnostic runner. |
| **Web Intelligence & Attribution** | `apps/web/src/app/deus/`<br>`apps/web/src/app/statistics/`<br>`apps/web/src/lib/diy-cesi.ts` | **Proprietary Engineering** | Custom Next.js 15 / React 19 institutional UI, 1:1 TypeScript/Python surprise parity, risk-normalized performance attribution, and symbol canonicalization. |
| **Risk & Position Sizing** | `packages/deus-engine/scripts/position_sizer.py`<br>`components/deus/manual-sizer-tab.tsx` | **Proprietary Engineering** | Multi-asset ATR volatility position sizer with contract-size specs and portfolio heat guardrails. |
| **Trade Journal Base** | `apps/web/src/app/journal/`<br>`apps/web/src/app/trades/`<br>`apps/web/src/app/calendar/` | **Open-Source Foundation** | Core trade logging, calendar views, analytics dashboards, and UI layouts adapted from the **LuxAlgo open-source Trade Journal** (MIT License). |
| **Broker Statement Parsers** | `packages/importers/` | **Open-Source Foundation** | Multi-broker statement parsers adapted from LuxAlgo open-source Trade Journal (MIT License). |
| **Execution Visualization** | `packages/core/`<br>`@luxalgo/vela` | **Open-Source Foundation** | Chart replay modules, candlestick rendering utilities, and base trade models adapted from LuxAlgo open-source Trade Journal (MIT License). |

---

## 3. Monorepo Architecture Topology

```mermaid
graph TD
    subgraph INGESTION ["1. Macro & Market Data Ingestion"]
        FRED["FRED API Connector"]
        YAHOO["Yahoo Finance Connector (Thread-Safe Ticker)"]
        SDMX["SDMX Connectors (OECD / SNB)"]
        GEMINI_NEWS["Gemini RSS & CB Sentiment"]
        SURPRISE_IN["Event-Driven Surprise Inputs"]
    end

    subgraph ENGINE ["2. Deus Core Engine (Python 3.11+)"]
        ZSCORE["Causal PIT Rolling Z-Score Normalizer"]
        CESI["Event-Driven Surprise Aggregator (Exponential Decay)"]
        SCORER["CurrencyScorer (tanh Compression & CycleBlender)"]
        VETO["Zero-Lag Intervention Tail-Risk Veto"]
        IDX_ENG["Multi-Asset Index & Commodity Engine (Cooldown FSM)"]
        SIZER["Contract-Aware ATR Sizer & Portfolio Heat Guard"]
    end

    subgraph STORAGE ["3. Shared Storage & IPC (SQLite 3 WAL)"]
        DB[("Shared SQLite WAL: deus.db & journal.db")]
        ONLINE_BAK["SQLite Online Backup API (db.$client.backup)"]
        PARQUET["Parquet Time Series Cache"]
    end

    subgraph WEB_HUB ["4. Web Application Hub (Next.js 15 / React 19)"]
        subgraph DEUS_MOD ["Proprietary Intelligence & Attribution"]
            SCORES_UI["Scores, Signals & Veto Banners (/deus)"]
            STATS_UI["Risk-Normalized Live vs Backtest (/statistics)"]
            HEALTH_UI["On-Demand Data Feeds Health (/settings)"]
            QA_UI["Grounded CoT Macro QA"]
            SIZER_UI["DIY Surprise & Multi-Asset Sizer"]
        end
        subgraph JOURNAL_MOD ["Trade Journal (LuxAlgo Base)"]
            JOURNAL_UI["Trade Journal & Calendar"]
            IMPORTERS["Broker Statement Importers"]
            PROP_UI["Prop Firm Consistency Tracker"]
        end
    end

    subgraph TELEMETRY ["5. Telemetry & Diagnostics"]
        HEALTH_RUN["Parallel Sources Health Runner"]
        TG_BOT["Telegram Alert & Interactive Command Daemon"]
    end

    INGESTION --> ENGINE
    ENGINE --> STORAGE
    STORAGE --> WEB_HUB
    WEB_HUB --> STORAGE
    WEB_HUB --> ONLINE_BAK
    HEALTH_RUN --> WEB_HUB
    HEALTH_RUN --> TG_BOT
    ENGINE --> TG_BOT
```

---

## 4. Quantitative & Systems Engineering Highlights

1. **Smooth Nonlinear Composite Compression:** Replaces hard range clipping with scaled hyperbolic tangent compression ($c \cdot \tanh(S_{\text{raw}} / c)$) to eliminate rank collapse at macro policy extremes without introducing additional free parameters.
2. **Event-Driven Economic Surprise Aggregator:** Computes currency-level surprise vectors purely from official statistical releases with directional sign inversion for counter-cyclical metrics (e.g., unemployment rates) and exponential time decay, maintaining 1:1 mathematical parity between Python (`manual_alpha_loader.py`) and TypeScript (`src/lib/diy-cesi.ts`).
3. **Zero-Lag Sovereign Intervention Tail-Risk Veto:** Detects extreme momentum/mean-reversion stretch decoupled from sovereign yield spreads using pure T+0 market observables, propagating `BLOCKED (VETO)` states end-to-end across SQLite, REST APIs, UI cards, and Telegram alerts.
4. **Multi-Asset Volatility-Stop & Cooldown FSM:** Manages equity index and commodity positions with gap-aware intraday volatility stops and persistent post-stop cooldown tracking (`index_signal_state`) preventing immediate re-entry whipsaws.
5. **Linux POSIX WAL Lock Preservation:** Eliminates `database disk image is malformed` concurrency faults by replacing raw filesystem reads (`node:fs`) on live WAL databases with the SQLite Online Backup API (`db.$client.backup()`), preserving POSIX `fcntl` inode locks across Node.js and Python processes.
6. **Risk-Normalized Attribution (`/statistics`):** Compares live execution against walk-forward calibrated backtest baselines under uniform risk-normalized mark-to-market scaling, with broker ticker canonicalization (`resolveCanonicalInstrumentKey`) and persistent open-position visibility.

---

## 5. Monorepo Structure

```text
Deus_Platform/
├── apps/
│   └── web/                               # Next.js 15 / React 19 / TypeScript Hub
│       ├── src/app/
│       │   ├── api/deus/                  # IPC routes (scoring, gemini, qa, manual, health, macro)
│       │   ├── api/export/                # SQLite Online Backup API export & email routes
│       │   ├── deus/                      # Institutional Deus Intelligence workspace (/deus)
│       │   ├── statistics/                # Risk-normalized live vs backtest attribution (/statistics)
│       │   ├── journal/                   # Trade Journal & trade log views (LuxAlgo base)
│       │   ├── prop-firms/                # Prop firm challenge & consistency tracker
│       │   ├── calendar/                  # Interactive trade calendar
│       │   └── settings/                  # System settings & data-source health panel
│       ├── src/components/
│       │   ├── deus/                      # /deus tab components
│       │   ├── statistics/                # Instrument passport & category matrix components
│       │   └── data-sources-settings.tsx  # Mobile-exclusive health diagnostics UI
│       ├── src/lib/                       # diy-cesi.ts (1:1 Python parity), use-is-mobile.ts
│       └── src/server/                    # deus.ts, statistics-service.ts, deus-calibration.ts
├── packages/
│   ├── core/                              # Pure domain trade & metric engine (LuxAlgo base)
│   ├── deus-engine/                       # Proprietary Python Quantitative Macro Engine
│   │   ├── execution/                     # Intervention veto filters
│   │   ├── modules/                       # Ingestion, PIT normalization, scoring, matrix, context
│   │   ├── runners/                       # IPC runners (scoring, gemini, qa, sources_health)
│   │   ├── scripts/                       # CLI pipelines (live_run, index_run, position_sizer, telegram_bot)
│   │   └── tests/                         # Pytest & unittest automated verification suites
│   └── importers/                         # Broker statement parsers (LuxAlgo base)
├── docs/                                  # Trade Journal documentation
└── docs_deus_core/                        # Structured 6-domain research & rejected-ideas archive
```

---

## 6. Specifications Reference

- [System Architecture Specification](ARCHITECTURE.md)
- [Quantitative Methodology & Risk Architecture](PROJECT_OVERVIEW.md)
- [System Integrity & AI Governance](GOVERNANCE_AND_RELIABILITY.md)

---

## 7. License & Legal Attribution

- **Proprietary Core & Macro Intelligence:** Copyright 2023–2026 Deus Platform Engineering. All rights reserved. Proprietary quantitative models, scoring algorithms, and `/deus` / `/statistics` web modules.
- **Open-Source Trade Journal Foundation:** Adapted from the **LuxAlgo Trade Journal**, licensed under the **MIT License**.
