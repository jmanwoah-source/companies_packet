---
ticker: SNDK
name: "Sandisk Corporation"
pillar: AI_INFRA
tier: GOLDEN
net_score: 86.71
quant_composite_score: 93.36
market_cap: 105089240800.0
execution_sweet_spot: false
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "TIGHT"
short_wing_warning: "OK"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 43.12
s5_sv_pct: 46.98
s5_dtc: 1.0
s5_pc_vol: 0.466
s5_em_5d_pct: 11.82
s5_div: 0.024
s5_wc_mat: 0.0
s5_updated: "2026-12-23"
tags:
- pillar/ai_infra
- mcap/mega_corridor
- tier/golden
- gate/approved
- liquidity/tight
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
wiki_state_hash: 29caadeab8c0c2aa9665ed305bb1d29b95ca71536b3433ff0002dcd092e02798
---

# Sandisk Corporation (SNDK)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | GOLDEN |
| Net Score / Quant Composite | 86.71 / 93.36 |
| Market Cap | $105.09B (Sweet Spot $2B-$80B: No) |
| Price | 92.32 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | TIGHT / OK |
| Bull / Bear Edge | 1.123 / 0.000 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.8626 / 1.1878 / 0.726 |
| Primary 0.45d Spread / OI / DTE | 5.99% / 1468 / 58 |
| 25d Skew Norm / 5d Delta | 0.0136 / -0.0196 |
| 25d Call Wing (Spread / OI) | 10.81% / 361.0 |
| 25d Put Wing (Spread / OI) | 7.55% / 3286.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-04 (days: 43, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-23)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[STX]], [[WDC]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 43.12 | 46.98% | 1.0 | 0.4661 | 11.82% | 0.0236 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $220.45 was 155% above SNDK's recorded price of $86.34 (24 analysts)
- **[medium] `options_pc_ratio_extreme`:** SNDK put/call volume ratio fell to the 2nd percentile of its 1-year range (0.47): call activity is unusually dominant relative to this stock's own history.
- **[medium] `price_sentiment_divergence`:** SNDK price down 6.0% with lower than average volume (82.73M vs 112.02M average, 0.7x), weak move that may not be sustainable

### Active Narratives
- Micron Shifts NAND Production From Mobile Phones to Data-Center SSDs *(sent=-0.07142857142857142)*
- Goldman Sachs Upgrades Micron to Buy From Neutral While Trimming Target to $1,100 *(sent=0.3125)*
<!-- STAGE5_END -->
