---
ticker: SNDK
name: "Sandisk Corporation"
pillar: AI_INFRA
tier: NEUTRAL
net_score: 84.26
quant_composite_score: 92.13
market_cap: 99557029900.0
execution_sweet_spot: false
options_gate: "APPROVED"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "TIGHT"
short_wing_warning: "OK"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 51.41
s5_sv_pct: 43.07
s5_dtc: 1.0
s5_pc_vol: 1.111
s5_em_5d_pct: 12.85
s5_div: 0.164
s5_wc_mat: 0.0
s5_updated: "2026-12-31"
tags:
- pillar/ai_infra
- mcap/mega_corridor
- tier/neutral
- gate/approved
- liquidity/tight
- signal/skew_extreme
wiki_state_hash: 2b69aab7ea053b6485c431a4014714ecfd16484db51af36a713b2a0bd7f0b5a4
---

# Sandisk Corporation (SNDK)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 84.26 / 92.13 |
| Market Cap | $99.56B (Sweet Spot $2B-$80B: No) |
| Price | 87.46 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | TIGHT / OK |
| Bull / Bear Edge | 1.046 / 0.000 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.9111 / 0.9122 / 0.999 |
| Primary 0.45d Spread / OI / DTE | 4.94% / 16612 / 50 |
| 25d Skew Norm / 5d Delta | 0.0394 / N/A |
| 25d Call Wing (Spread / OI) | 7.79% / 17657.0 |
| 25d Put Wing (Spread / OI) | 7.41% / 1192.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-04 (days: 35, tag: PRE_EARNINGS_RUNUP)
- Constituent ETFs: None

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-12-23 / CALL |
| Triage / Kill Risk / Score Adj | PASS / 10% / +5.0 |
| 10-K Corpus / Degraded | 9145 chars / No |
| Primary Risk | No bull trap evidence found. Strong AI demand narrative, above-guidance results, and fortress balance sheet (AltmanZ 13.53). |
| Tribunal Summary | Transcript confirms strong AI-driven NAND demand and results above guidance. No dilution, churn, or WIP stalls detected. 10-K confirms separation from WDC but no risk mismatches. Setup appears fundamentally sound for 30-60 DTE. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-31)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[STX]], [[WDC]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 51.41 | 43.07% | 1.0 | 1.1109 | 12.85% | 0.1643 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $220.45 was 157% above SNDK's recorded price of $85.55 (24 analysts)
- **[medium] `sentiment_price_divergence`:** SNDK sentiment reads bullish (0.54) while the share price fell 1.1% on Dec 30
- **[medium] `options_pc_ratio_extreme`:** SNDK put/call volume ratio fell to the 4th percentile of its 1-year range (0.54): call activity is unusually dominant relative to this stock's own history.

### Active Narratives
- Micron Shifts NAND Production From Mobile Phones to Data-Center SSDs *(sent=-0.07142857142857142)*
- Goldman Sachs Upgrades Micron to Buy From Neutral While Trimming Target to $1,100 *(sent=0.3125)*
<!-- STAGE5_END -->
