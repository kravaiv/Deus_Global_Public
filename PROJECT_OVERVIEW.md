# DEUS PLATFORM: QUANTITATIVE METHODOLOGY, VALIDATION & RISK ARCHITECTURE

> **Note:** To protect proprietary trading intellectual property, all calibrated factor weights, numeric thresholds, asset selection tiers, and sub-model coefficients are expressed symbolically.

---

## 1. Quantitative Methodology & Economic Premise

The **Deus Platform** models medium- to long-term sovereign currency and cross-asset trajectories from structural macroeconomic divergences across five orthogonal pillars:

```text
                      Composite Score (Single Currency)
                                       |
        +------------------------------+------------------------------+
        v                              v                              v
Monetary Policy Pillar        Growth / Demand Pillar        Inflation Dynamics Pillar
* Sovereign Policy Rate       * Manufacturing & Services    * Headline & Core CPI
* Real Sovereign Yield          Flash PMIs                  * Target Deviation
* Yield Curve Slope           * Labor Momentum              * Stagflation Dampener
* Forward Rate Expectations   * Output Surprises
                                       |
                       +---------------+---------------+
                       v                               v
           Terms of Trade Pillar           Event-Driven Surprises
           * Energy & Industrial Metals    * Official Macro Releases
           * Sovereign Export Baskets      * Exponential Decay Weighting
```

1. **Monetary Policy & Real Yield Divergence:** Capital allocates toward sovereign issuers offering higher risk-adjusted real yields and forward tightening expectations.
2. **Comparative Business Cycle Acceleration:** Leading PMI and labor momentum indicators drive relative growth differentials, blended dynamically via `CycleBlender`.
3. **Inflation & Stagflation Dampening:** When inflation accelerates alongside contracting real activity, the stagflation dampener rebalances factor weights ($w_{\text{inflation}} \downarrow$, $w_{\text{growth}} \uparrow$) to avoid false hawkish signals during supply shocks.
4. **Terms of Trade:** Dynamic commodity sensitivity captures export/import terms-of-trade shocks across commodity-linked and energy-importing economies.
5. **Event-Driven Economic Surprises:** Quantifies consensus forecasting errors strictly from verified official statistical releases.

---

## 2. Key Quantitative Engineering Innovations

### 2.1. Smooth Nonlinear $\tanh$ Compression
Hard clipping (`clip(-Z, +Z)`) causes information loss when multiple currencies saturate the ceiling simultaneously during synchronized central bank tightening/easing cycles. Replacing hard clipping on monetary and inflation composites with $c \cdot \tanh(S_{\text{raw}} / c)$ preserves strict ordinal ranking across tail extremes without adding tunable parameters.

### 2.2. Event-Driven Surprise Aggregation (`diy-cesi`)
Instead of relying on opaque third-party composite indices or noisy sentiment surveys, the engine computes currency-level surprise vectors directly from structured macro releases:
- **Counter-Cyclical Sign Inversion:** Releases where higher prints signify economic deterioration (e.g., unemployment rate) apply $s_k = -1$ automatically.
- **Exponential Half-Life Decay:** Surprise impact decays smoothly over time ($\exp(-\Delta t_k \ln 2 / \tau_{1/2})$) rather than dropping off a cliff on arbitrary calendar cutoffs.
- **Cross-Language Parity:** Identical event definitions, decay math, and clipping rules are shared 1:1 between the Python scoring engine and TypeScript web client (`src/lib/diy-cesi.ts`).

### 2.3. Zero-Lag Sovereign Intervention Tail-Risk Veto
Central bank FX intervention risk spikes when rapid directional momentum and extreme deviation from long-term moving averages decouple from underlying sovereign yield spreads. The `veto_filters.py` module detects these conditions purely from T+0 price action and yield-spread observables—eliminating reliance on lagged weekly positioning reports—and propagates `BLOCKED (VETO)` flags across the database, web dashboard, and Telegram alerts.

### 2.4. Multi-Asset Portfolio Engine & Gap-Aware Volatility Stops
The index and commodity pipeline (`modules/scoring/index_scoring.py`, `scripts/index_run.py`) evaluates causal PIT macro composites alongside:
- **Intraday Gap-Aware Volatility Stops:** Evaluates $P_{\text{stop}} = P_{\text{entry}} \pm k \cdot \text{ATR}_{14}$ strictly on bars subsequent to entry, accounting for overnight gaps.
- **Post-Stop Cooldown State:** Persists `cooldown_dir` in `index_signal_state` so a stopped-out position cannot immediately re-enter in the same direction until the underlying macro composite resets.
- **Contract-Aware Position Sizing & Portfolio Heat:** `position_sizer.py` resolves instrument contract multipliers, minimum lot steps, cross-currency pip values, and aggregate open portfolio heat across FX and index/commodity books.

---

## 3. Empirical Validation & Anti-Overfitting Governance

The platform enforces institutional quantitative research standards documented in `docs_deus_core/`:

1. **Strict Walk-Forward IS/OOS Separation:** Model structure is calibrated on In-Sample history and evaluated strictly Out-of-Sample without parameter refitting.
2. **Zero-Lookahead Truncation Verification:** Automated unit tests truncate input series at arbitrary historical dates $T_0$ and assert that all normalized features and scores for $t \le T_0$ remain invariant ($\max |\Delta| < 10^{-10}$) when future data ($t > T_0$) is appended.
3. **Risk-Normalized Live Attribution (`/statistics`):** Live execution records from broker imports are matched against walk-forward calibrated backtest baselines via `resolveCanonicalInstrumentKey` (normalizing broker suffixes and exchange prefixes) under uniform risk-normalized mark-to-market scaling.
4. **Rejected Hypotheses Discipline (`REJECTED_IDEAS.md`):** Ideas that degrade OOS robustness or introduce overfitting are formally documented and permanently excluded, including:
   - Dynamic inverse-correlation weighting matrices (unstable out-of-sample covariance);
   - Hard ATR stop-losses on slow macro FX trends (increased turnover and degraded risk-adjusted returns);
   - Unverified survey proxy indicators lacking long-horizon consensus backtests;
   - Equity Risk Premium (ERP) and VIX backwardation hard vetoes that prematurely exited sustained secular equity trends.

---

## 4. Prop Firm Risk & Consistency Compliance Engine

To align macro-driven execution with institutional prop firm capital preservation rules, the web hub's Prop Firm Tracker (`apps/web/src/components/prop-firm-tracker.tsx`) models:

```mermaid
graph TD
    subgraph CHALLENGE ["Prop Firm Account Lifecycle"]
        EVAL["1. Evaluation Phase"]
        VERIF["2. Verification Phase"]
        FUNDED["3. Funded Allocation"]
        EVAL --> VERIF --> FUNDED
    end

    subgraph GUARDS ["Risk & Consistency Guardrails"]
        DAILY["Daily Loss Boundary"]
        MAXDD["Max Trailing Drawdown"]
        CONS["Single-Day Profit Consistency Ratio"]
    end

    FUNDED --> DAILY
    FUNDED --> MAXDD
    FUNDED --> CONS
```

- **Daily & Trailing Drawdown Tracking:** Monitors realized and floating equity against configurable account-tier limits.
- **Profit Consistency Ratio:** Flags single-day profit concentration ($\max_t(\text{Profit}_t) / \sum_t \text{Profit}_t$) exceeding institutional evaluation rules.

---

## 5. Specifications Reference

- [Project Abstract & Architecture Overview](README.md)
- [System Architecture Specification](ARCHITECTURE.md)
- [System Integrity & AI Governance](GOVERNANCE_AND_RELIABILITY.md)
