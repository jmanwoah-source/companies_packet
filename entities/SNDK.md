---
ticker: SNDK
name: "Sandisk Corporation"
pillar: AI_INFRA
tier: GOLDEN
net_score: 93.6
quant_composite_score: 96.8
market_cap: 116631754900.0
execution_sweet_spot: false
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "TIGHT"
short_wing_warning: "OK"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 2.56
s5_sv_pct: 44.61
s5_dtc: 1.0
s5_pc_vol: 0.543
s5_em_5d_pct: 15.05
s5_div: 0.028
s5_wc_mat: null
s5_updated: "2026-12-07"
tags:
- pillar/ai_infra
- mcap/mega_corridor
- tier/golden
- gate/approved
- liquidity/tight
- signal/skew_extreme
wiki_state_hash: c83b48a3d6eecfdac91dd7be577f5bb18a14622fad45bdc1bb32cbed04eece65
---

# Sandisk Corporation (SNDK)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | GOLDEN |
| Net Score / Quant Composite | 93.60 / 96.80 |
| Market Cap | $116.63B (Sweet Spot $2B-$80B: No) |
| Price | 102.46 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | TIGHT / OK |
| Bull / Bear Edge | 1.449 / 0.000 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 1.0210 / 1.4109 / 0.724 |
| Primary 0.45d Spread / OI / DTE | 2.30% / 15766 / 39 |
| 25d Skew Norm / 5d Delta | 0.0503 / -0.0353 |
| 25d Call Wing (Spread / OI) | 7.79% / 6990.0 |
| 25d Put Wing (Spread / OI) | 5.50% / 1556.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-04 (days: 59, tag: CLEAN_WINDOW)
- Constituent ETFs: None

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-12-07 / CALL |
| Triage / Kill Risk / Score Adj | PASS / 30% / +2.0 |
| 10-K Corpus / Degraded | 9096 chars / No |
| Primary Risk | Short volume spike (23%) and put/call ratio anomaly (3rd percentile) suggest institutional hedging or short interest despite bullish transcript. Sentiment-price divergence (-10.9% drop) indicates potential trap. |
| Tribunal Summary | Bullish transcript contradicted by technicals: 23% short volume, extreme call skew, and 10.9% price drop. While fundamentals are strong (AltmanZ 14.43, above guidance), the disconnect suggests a potential liquidity trap or short-squeeze reversal risk rather than organic demand surge. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-07)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[STX]], [[WDC]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 2.56 | 44.61% | 1.0 | 0.5429 | 15.05% | 0.0278 | None |

### PRO Anomalies
- **[medium] `options_pc_ratio_extreme`:** SNDK put/call volume ratio fell to the 3rd percentile of its 1-year range (0.54): call activity is unusually dominant relative to this stock's own history.
- **[medium] `short_volume_ratio_spike`:** Short selling pressure on SNDK surged to 23% of volume, well above its 20-day avg of 15%
- **[medium] `sentiment_price_divergence`:** SNDK sentiment reads bullish (0.30) while the share price fell 10.9% on Dec 6

### Active Narratives
- Micron Shifts NAND Production From Mobile Phones to Data-Center SSDs *(sent=-0.07142857142857142)*
- US Stock Futures Rise as Tech Extends Rebound; Tesla and SpaceX in Focus on Merger Report *(sent=0.8)*
<!-- STAGE5_END -->
