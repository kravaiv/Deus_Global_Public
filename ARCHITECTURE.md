# DEUS PLATFORM: SYSTEM ARCHITECTURE SPECIFICATION

> **Software Design Description structured following IEEE 1016 conventions**

---

## 1. Architectural Philosophy and Design Principles

The **Deus Platform** is architected as an integrated quantitative macro oracle, AI-governed intelligence workspace, and execution analytics ecosystem.

```text
       +--------------------------------------------------------+
       |                External Ingestion Sources              |
       |      (FRED API, Yahoo Finance, SDMX, Gemini RSS)       |
       +---------------------------+----------------------------+
                                   |
                                   v
       +--------------------------------------------------------+
       |     Python Deus Core Engine (packages/deus-engine)     |
       |  * Causal PIT Rolling Z-Scores                         |
       |  * Event-Driven Surprise Aggregator (Exponential Decay)|
       |  * CurrencyScorer (tanh Compression & CycleBlender)    |
       |  * Zero-Lag Intervention Tail-Risk Veto                |
       |  * Multi-Asset Index & Commodity Engine (Cooldown FSM) |
       |  * Gemini Transducer & Deterministic VADER Breaker     |
       +---------------------------+----------------------------+
                                   | (ACID IPC + Idempotent PK Sync)
                                   v
       +--------------------------------------------------------+
       |     Shared SQLite 3 WAL (deus.db & journal.db)         |
       |  WAL Mode * busy_timeout * Online Backup API (.backup) |
       +---------------------------+----------------------------+
                                   |
                                   v
       +--------------------------------------------------------+
       |        Full-Stack Web Hub (apps/web - Next.js 15)      |
       |  +--------------------------++-----------------------+ |
       |  | Proprietary Intelligence || LuxAlgo Trade Journal | |
       |  | * /deus (Scores & Veto)  || * Trade Logging       | |
       |  | * /statistics (Live/BT)  || * Calendar & Replay   | |
       |  | * Grounded CoT Macro QA  || * Importers (MT4/5)   | |
       |  | * Data Feeds Health API  || * Prop Firm Tracker   | |
       |  +--------------------------++-----------------------+ |
       +--------------------------------------------------------+
```

The system is governed by four core architectural principles:
1. **Unidirectional Dependency & State Flow:** Information progresses from external ingestion, through causal PIT normalization and nonlinear scoring, to cross-sectional evaluation and ACID SQLite persistence.
2. **Strict Decoupling of Signal Oracle and Execution:** The quantitative core operates as a deterministic analytical oracle without live broker execution privileges.
3. **Point-in-Time Determinism & Zero Lookahead:** Reporting lags are enforced structurally in ingestion pipelines; historical truncation tests guarantee future observations cannot alter past scores.
4. **POSIX-Safe Multi-Process Concurrency:** Node.js (`better-sqlite3` / Drizzle ORM) and Python (`sqlite3`) coordinate over shared SQLite WAL databases using `busy_timeout` and the SQLite Online Backup API (`db.$client.backup()`) to preserve Linux `fcntl` inode locks.

---

## 2. Monorepo Component Topology

```text
Deus_Platform/
├── apps/web/
│   ├── src/app/
│   │   ├── api/deus/
│   │   │   ├── scoring/                   # GET/POST macro & multi-asset scoring + veto flags
│   │   │   ├── gemini/                    # POST central bank & RSS sentiment analysis
│   │   │   ├── qa/                        # POST grounded CoT Macro QA reflection
│   │   │   ├── manual/                    # GET/POST atomic manual overrides
│   │   │   ├── macro/                     # GET/POST event-driven surprise data
│   │   │   ├── health/                    # GET cached / POST live parallel feed audit
│   │   │   └── history/                   # GET historical signal & index timeline
│   │   ├── api/export/
│   │   │   ├── backup/                    # GET hot snapshot via SQLite Online Backup API
│   │   │   └── email/                     # POST backup delivery via Online Backup API
│   │   ├── deus/                          # /deus Institutional Macro Workspace
│   │   └── statistics/                    # /statistics Live vs Backtest Attribution
│   ├── src/components/
│   │   ├── deus/                          # Scores/Veto, Gemini, Surprise Sizer, QA, History
│   │   ├── statistics/                    # Instrument Passport & Category Matrix
│   │   └── data-sources-settings.tsx      # Mobile-exclusive health diagnostics
│   ├── src/lib/
│   │   ├── diy-cesi.ts                    # 1:1 TypeScript parity with Python surprise engine
│   │   └── use-is-mobile.ts               # Breakpoint exclusivity hook (768px)
│   └── src/server/
│       ├── deus.ts                        # Subprocess IPC runners & health cache
│       ├── statistics-service.ts          # Risk-normalized live aggregation & open tracking
│       └── deus-calibration.ts            # Backtest baseline store & symbol canonicalizer
├── packages/
│   ├── deus-engine/
│   │   ├── execution/veto_filters.py      # Zero-lag sovereign intervention veto
│   │   ├── modules/                       # Ingestion, normalization, scoring, matrix, db
│   │   ├── runners/                       # scoring, gemini_rss, qa, sources_health
│   │   ├── scripts/                       # live_run, index_run, position_sizer, telegram_bot
│   │   └── tests/                         # Pytest & unittest suites
│   ├── core/                              # Base trade & metric domain types (LuxAlgo)
│   └── importers/                         # Multi-broker statement parsers (LuxAlgo)
└── docs_deus_core/                        # 6-domain research & rejected-ideas knowledge base
```

---

## 3. Inter-Process Communication (IPC) & POSIX WAL Lock Preservation

### 3.1. Subprocess IPC & Idempotent Replication
Python runners (`runner_scoring.py`, `runner_sources_health.py`) are spawned via `node:child_process.execFile` with explicit timeouts and structured JSON `stdout` contracts. Signal replication from `deus.db` to `journal.db` is strictly idempotent by primary key (`id`), preserving existing open position state and signal age (`signal_days`).

### 3.2. Linux POSIX `fcntl` Lock Preservation & Online Backup API
In Linux, `better-sqlite3` (Node.js) and `sqlite3` (Python) coordinate SQLite WAL access via POSIX `fcntl` advisory locks bound to the `(pid, inode)` pair. Opening and closing a raw OS file descriptor on `journal.db` (e.g., via `fs.createReadStream`, `fs.copyFileSync`, or a secondary connection) **drops all POSIX `fcntl` locks held by that process on the inode**. Sibling Python workers then interpret the lock count as zero and unlink `-wal`/`-shm` out from under the running web server (`database disk image is malformed`).

**Architectural Mitigation (`apps/web/src/db/index.ts`):**
1. All live connections enforce `PRAGMA busy_timeout = 5000;` (Node.js) and `PRAGMA busy_timeout = 30000;` (Python).
2. Hot database exports (`/api/export/backup`, `/api/export/email`) invoke `backupJournalDb()` using SQLite's native Online Backup API (`await db.$client.backup(tempPath)`) into `os.tmpdir()`, guaranteeing atomic page-level snapshots with zero `fcntl` lock drops and guaranteed `finally` cleanup.

```mermaid
sequenceDiagram
    autonumber
    participant Client as Admin Client
    participant API as Export Route (/api/export/backup)
    participant DB as Live Singleton (better-sqlite3 WAL)
    participant Tmp as Temp Snapshot (os.tmpdir)
    participant Py as Concurrent Python Worker

    Client->>API: GET /api/export/backup
    API->>DB: backupJournalDb(tempPath)
    DB->>Tmp: SQLite Online Backup API (.backup)
    Note over DB,Py: POSIX fcntl inode locks remain intact
    Py->>DB: Concurrent WAL read/write (queued via busy_timeout)
    Tmp-->>API: Stream verified snapshot bytes
    API->>Tmp: Unlink temp file in finally block
    API-->>Client: HTTP 200 OK (Consistent .db Snapshot)
```

---

## 4. `/deus`, `/statistics` & Health API Contracts

| Endpoint | Method | Architectural Action | Upstream Worker / Service |
|---|:---:|---|---|
| `/api/deus/scoring` | `POST` / `GET` | Triggers macro & multi-asset pipeline or reads latest session, `vetoReason`, and `hasBojVeto` flags. | `runner_scoring.py` / SQLite WAL |
| `/api/deus/health` | `GET` / `POST` | Reads cached feed status or runs parallel on-demand API & staleness diagnostics. | `runner_sources_health.py` |
| `/api/deus/gemini` | `POST` | Executes bounded LLM sentiment transduction with offline VADER fallback. | `runner_gemini_rss.py` |
| `/api/deus/qa` | `POST` | Executes grounded CoT Macro QA over deterministic SQLite snapshot. | `runner_qa.py` |
| `/api/deus/macro` | `GET` / `POST` | Manages event-driven surprise inputs with 1:1 Python/TS calculation parity. | `src/lib/diy-cesi.ts` |
| `/api/statistics` | `GET` | Aggregates live trades vs risk-normalized backtests with broker symbol canonicalization (`resolveCanonicalInstrumentKey`) and `Open Now` filtering. | `statistics-service.ts` |
| `/api/export/backup` | `GET` | Produces hot WAL-safe `.db` snapshot via Online Backup API. | `backupJournalDb()` |

---

## 5. Symbolic Mathematical Core & Signal FSMs

*(Calibrated constants, weights, and thresholds are replaced with symbolic parameters to protect proprietary alpha.)*

### 5.1. Frequency-Adaptive PIT Rolling Z-Score
Every macro series $X$ is normalized causally over an adaptive rolling window $w(\Delta t)$:
$$Z_t = \text{clip}\left(\frac{X_t - \mu_{w,t}}{\sigma_{w,t}}, -Z_{\max}, +Z_{\max}\right)$$

### 5.2. Smooth Nonlinear Composite Compression
To prevent rank collapse when multiple currencies saturate hard clipping bounds simultaneously, composite pillars apply smooth hyperbolic tangent compression:
$$S_{\text{comp}} = c \cdot \tanh\left(\frac{S_{\text{raw}}}{c}\right)$$
This preserves strict monotonicity across tail regimes while maintaining the operational scale of downstream cross-sectional differentials.

### 5.3. Event-Driven Economic Surprise Aggregation
For each official release $k$ with directional polarity $s_k \in \{-1, +1\}$ (inverting counter-cyclical metrics such as unemployment rates) and age $\Delta t_k$ since publication:
$$Z_{\text{surprise}, k}(t) = s_k \cdot \text{clip}\left(z_k, -Z_{\max}, +Z_{\max}\right) \cdot \exp\left(-\frac{\Delta t_k \ln 2}{\tau_{1/2}}\right)$$

### 5.4. Composite Scoring & Variance Penalty
$$\text{Composite}_c = \frac{\sum_{g \in G} w_g(t) \cdot S_{g,c}(t)}{\sum_{g \in G} |w_g(t)|} \times \frac{1}{1 + \lambda \cdot \text{Var}(\{S_{g,c}(t)\})}$$

### 5.5. Cross-Sectional & Multi-Asset Lifecycle FSMs
```mermaid
stateDiagram-v2
    [*] --> CANDIDATE: Differential >= theta_entry
    CANDIDATE --> ACTIVE: Persists N_confirm cycles & Opposite Polarity
    ACTIVE --> VETOED: Intervention Tail-Risk Veto Triggered
    ACTIVE --> TERMINATED: Decay (< theta_exit) / Reversal / Horizon H_max
    VETOED --> [*]
    TERMINATED --> [*]
```

For multi-asset index and commodity instruments, `index_run.py` maintains an intraday gap-aware volatility stop ($P_{\text{stop}} = P_{\text{entry}} \pm k \cdot \text{ATR}_{14}$) paired with a persistent `index_signal_state` cooldown table (`cooldown_dir`) that blocks re-entry in the stopped direction until the macro composite resets.

---

## 6. Persistence Schema Highlights (SQLite 3 WAL)

Core tables in `deus.db` and `journal.db`:
- `sessions`: Run metadata, Markov regime score/label, VIX, credit spread.
- `currency_scores`: Per-currency composite and 5-cluster factor attributions.
- `signals` / `deus_signals`: Cross-sectional FX signals with `consecutive_days`, `status`, and `veto_reason`.
- `index_signals` / `deus_index_signals`: Multi-asset index/commodity signals with `entry_atr`, `stop_price`, `stop_atr_mult`, `risk_pct`, `exit_reason`, and `model_name`.
- `index_signal_state`: Persistent `cooldown_dir`, `cooldown_since_date`, and `last_stop_price` preventing post-stop whipsaw re-entries.
- `deus_settings`: Encrypted configuration and credential store.

---

## 7. Specifications Reference

- [Project Abstract & Architecture Overview](README.md)
- [Quantitative Methodology & Risk Architecture](PROJECT_OVERVIEW.md)
- [System Integrity & AI Governance](GOVERNANCE_AND_RELIABILITY.md)
