---
ticker: SNDK
name: "Sandisk Corporation"
pillar: AI_INFRA
tier: NEUTRAL
net_score: 83.62
quant_composite_score: 91.81
market_cap: 105089240800.0
execution_sweet_spot: false
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "TIGHT"
short_wing_warning: "OK"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 57.76
s5_sv_pct: 39.29
s5_dtc: 1.0
s5_pc_vol: 0.909
s5_em_5d_pct: 10.93
s5_div: 0.061
s5_wc_mat: null
s5_updated: "2026-12-24"
tags:
- pillar/ai_infra
- mcap/mega_corridor
- tier/neutral
- gate/approved
- liquidity/tight
- signal/skew_extreme
wiki_state_hash: ad5d61dd2fce49dd8a678e13d56d03fbd414dafc7685785f08e809a0f341b011
---

# Sandisk Corporation (SNDK)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 83.62 / 91.81 |
| Market Cap | $105.09B (Sweet Spot $2B-$80B: No) |
| Price | 92.32 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | TIGHT / OK |
| Bull / Bear Edge | 1.027 / 0.000 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.8512 / 1.1044 / 0.771 |
| Primary 0.45d Spread / OI / DTE | 3.68% / 1522 / 57 |
| 25d Skew Norm / 5d Delta | 0.0293 / -0.0039 |
| 25d Call Wing (Spread / OI) | 10.53% / 491.0 |
| 25d Put Wing (Spread / OI) | 7.55% / 3290.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-04 (days: 42, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-24)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[STX]], [[WDC]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 57.76 | 39.29% | 1.0 | 0.909 | 10.93% | 0.0615 | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $220.45 was 152% above SNDK's recorded price of $87.32 (24 analysts)
- **[medium] `options_pc_ratio_extreme`:** SNDK put/call volume ratio fell to the 2nd percentile of its 1-year range (0.47): call activity is unusually dominant relative to this stock's own history.
- **[medium] `price_sentiment_divergence`:** SNDK price down 6.0% with lower than average volume (82.73M vs 112.02M average, 0.7x), weak move that may not be sustainable

### Active Narratives
- Micron Shifts NAND Production From Mobile Phones to Data-Center SSDs *(sent=-0.07142857142857142)*
- Goldman Sachs Upgrades Micron to Buy From Neutral While Trimming Target to $1,100 *(sent=0.3125)*
<!-- STAGE5_END -->
