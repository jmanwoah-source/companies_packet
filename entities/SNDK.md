---
ticker: SNDK
name: "Sandisk Corporation"
pillar: AI_INFRA
tier: NEUTRAL
net_score: 75.42
quant_composite_score: 87.71
market_cap: 116631754900.0
execution_sweet_spot: false
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "NORMAL"
short_wing_warning: "OK"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -52.94
s5_sv_pct: 37.41
s5_dtc: 1.0
s5_pc_vol: 0.389
s5_em_5d_pct: 15.33
s5_div: 0.011
s5_wc_mat: 0.0
s5_updated: "2026-12-10"
tags:
- pillar/ai_infra
- mcap/mega_corridor
- tier/neutral
- gate/approved
- liquidity/normal
- signal/skew_extreme
wiki_state_hash: 2ea379dd2cd0a77034ce7a63faa71607d06fed6409fa303b5c65f4fbf0ba5371
---

# Sandisk Corporation (SNDK)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 75.42 / 87.71 |
| Market Cap | $116.63B (Sweet Spot $2B-$80B: No) |
| Price | 102.46 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | NORMAL / OK |
| Bull / Bear Edge | 0.900 / 0.065 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 1.0280 / 1.3950 / 0.737 |
| Primary 0.45d Spread / OI / DTE | 10.13% / 7281 / 36 |
| 25d Skew Norm / 5d Delta | 0.1022 / 0.0400 |
| 25d Call Wing (Spread / OI) | 5.56% / 16956.0 |
| 25d Put Wing (Spread / OI) | 4.44% / 12459.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-04 (days: 56, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-10)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[STX]], [[WDC]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -52.94 | 37.41% | 1.0 | 0.3893 | 15.33% | 0.0108 | 0.0 |

### PRO Anomalies
- **[medium] `sentiment_price_divergence`:** SNDK sentiment reads bullish (0.27) while the share price fell 6.3% on Dec 9
- **[medium] `analyst_target_divergence`:** Analyst mean target $235.99 was 152% above SNDK's recorded price of $93.42 (24 analysts)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on SNDK surged to 65% of volume, well above its 20-day avg of 16%

### Active Narratives
- Micron Shifts NAND Production From Mobile Phones to Data-Center SSDs *(sent=-0.07142857142857142)*
- US Stock Futures Rise as Tech Extends Rebound; Tesla and SpaceX in Focus on Merger Report *(sent=0.8)*
<!-- STAGE5_END -->
