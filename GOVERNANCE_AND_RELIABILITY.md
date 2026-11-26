# DEUS PLATFORM: SYSTEM INTEGRITY, RELIABILITY, AND AI GOVERNANCE SPECIFICATION

---

## 1. Overview and Scope

This document specifies the AI engineering safeguards, data-source telemetry, failure recovery protocols, and multi-process SQLite concurrency guarantees implemented across the **Deus Platform**.

---

## 2. Production AI Governance & LLM Architecture

### 2.1. Bounded Scalar Transduction
Google Gemini (`gemini-3.1-flash-lite`) parses central bank statements and economic RSS feeds strictly as a text-to-score transducer:
- **Zero Execution Privileges:** The model cannot invoke OS commands, mutate databases, or execute arbitrary code.
- **Strict Schema Clamping:** Structured JSON responses are validated for numerical bounds ($\text{Sentiment} \in [-1.0, +1.0]$, $\text{Confidence} \in [0.0, 1.0]$); malformed or out-of-range outputs are rejected.

### 2.2. Deterministic Offline VADER Circuit Breaker
```mermaid
graph TD
    A["Incoming News / CB Statement"] --> B{"Gemini API Accessible?"}
    B -- Yes --> C["Run Gemini Scalar Transducer"]
    C --> D{"Valid JSON & HTTP 200?"}
    D -- Yes --> E["Commit Sentiment Score to Cache"]
    D -- No --> F["Trigger Circuit Breaker"]
    B -- No --> F
    F --> G["Fallback: Offline Domain-Tuned VADER"]
    G --> H["Tag Metadata: fallback='VADER'"]
    H --> E
```

Upstream HTTP 429/503 errors or network timeouts automatically trip the circuit breaker to an offline rule-based VADER engine augmented with macroeconomic lexicons, tagging fallback records for full auditability.

### 2.3. Grounded Chain-of-Thought Macro QA (`runner_qa.py`)
The interactive Macro QA assistant injects a deterministic JSON snapshot read directly from SQLite (`deus.db`)—covering session metadata, regime state, currency factor scores, active FX/index signals, and surprise inputs—into the system prompt:
- **Zero-Privilege Read Isolation:** Runs in a bounded-timeout subprocess (`30s`) with read-only database access.
- **Anti-Hallucination Grounding:** Prompt contracts require explicit citation of injected database metrics and forbid fabricating ungrounded policy assumptions.

---

## 3. On-Demand Parallel Data Sources Health Check

To monitor upstream data reliability without adding latency to the core scoring pipeline, `runners/runner_sources_health.py` provides an on-demand diagnostic runner:
- **Zero-Dependency Parallel Probing:** Uses Python's standard `urllib.request` and `concurrent.futures.ThreadPoolExecutor` (per-request timeout `4.0s`) to probe FRED, Yahoo Finance, CFTC Socrata, Google Gemini, and RSS feeds concurrently.
- **Manual Input Staleness Auditing:** Evaluates file modification timestamps against configurable `stale_after_days` thresholds for manual yield and alpha stores.
- **Health Classification State Machine:** Classifies platform state as `HEALTHY`, `DEGRADED` (stale manual inputs or optional feeds), or `CRITICAL` (core market/macro feeds unreachable).
- **Safe Multi-Channel Delivery:** Cached JSON results are exposed via `/api/deus/health` (returning boolean key configuration statuses without leaking secrets) and rendered in mobile-exclusive UI cards (`useIsMobile(768)`) as well as HTML-escaped (`html.escape`) Telegram `/sources` diagnostics.

---

## 4. Multi-Process SQLite WAL Concurrency & Online Backup Protocol

### 4.1. Write-Ahead Logging & Lock Timeouts
Both Python workers (`timeout=30`, `PRAGMA busy_timeout = 30000`) and the Next.js web server (`PRAGMA busy_timeout = 5000`) operate in `WAL` mode with `synchronous = NORMAL` and `foreign_keys = ON`.

### 4.2. Preserving Linux POSIX `fcntl` Locks During Hot Backups
Raw OS file operations (`createReadStream`, `copyFileSync`, `open()`) on a live SQLite WAL file reset POSIX `fcntl` inode locks upon descriptor closure in Linux, risking `-wal`/`-shm` deletion by concurrent processes.
- **Mandatory Online Backup API:** All application-level backups (`/api/export/backup`, `/api/export/email`) execute `await db.$client.backup(tempPath)` on the live singleton connection into `os.tmpdir()` with guaranteed cleanup in `finally`.
- **Idempotent Key-Based Replication:** Synchronization between `deus.db` and `journal.db` is idempotent by primary key (`id`), preserving historical `signal_days` and open position state.

### 4.3. Atomic Double-Buffered JSON Persistence
Manual configuration stores enforce `.tmp` -> `fsync()` -> `.bak` -> atomic `os.replace()` swaps to survive abrupt process termination.

---

## 5. System Failure Recovery Matrix

| Component | Failure Mode | Impact | Automated Recovery Action |
|---|---|---|---|
| **FRED / Yahoo Connectors** | HTTP 429 / Timeout | Missing macro or price series | Fallback to latest valid Parquet snapshot or abort cleanly if stale beyond threshold. |
| **SDMX Connectors (OECD / SNB)** | Schema change / 404 | Missing auxiliary metric | Graceful omission with dynamic weight renormalization across active factors. |
| **Gemini API** | Quota / Timeout | Sentiment unavailable | Automatic circuit breaker fallback to offline VADER (`fallback='VADER'`). |
| **Concurrent WAL Backup** | Export during active write | Potential lock contention | `db.$client.backup()` preserves POSIX `fcntl` locks; `busy_timeout` queues writes safely. |
| **Telegram Daemon** | Network drop | Delayed alert | Exponential-backoff reconnect; zero impact on core scoring pipeline. |

---

## 6. Sanitization & Secret Protection Standards

1. **Zero Secret Leakage:** No API keys, tokens, passwords, server IPs, private domains, or Telegram user IDs are stored in repositories or client bundles.
2. **Environment Variable Isolation:** `FRED_API_KEY`, `GEMINI_API_KEY`, `TELEGRAM_BOT_TOKEN`, and `ALLOWED_TELEGRAM_USERS` are injected strictly via server environment configuration.
3. **Path Portability:** All filesystem paths resolve dynamically relative to project roots via `pathlib.Path`.

---

## 7. Related Technical Specifications

- [Project Abstract & Architecture Overview](README.md)
- [System Architecture Specification](ARCHITECTURE.md)
- [Quantitative Methodology & Risk Architecture](PROJECT_OVERVIEW.md)
