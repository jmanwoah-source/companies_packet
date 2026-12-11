---
ticker: SNDK
name: "Sandisk Corporation"
pillar: AI_INFRA
tier: NEUTRAL
net_score: 83.37
quant_composite_score: 91.68
market_cap: 116631754900.0
execution_sweet_spot: false
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "NORMAL"
short_wing_warning: "OK"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 17.35
s5_sv_pct: 60.28
s5_dtc: 1.0
s5_pc_vol: 0.841
s5_em_5d_pct: 14.71
s5_div: 0.109
s5_wc_mat: 0.0
s5_updated: "2026-12-11"
tags:
- pillar/ai_infra
- mcap/mega_corridor
- tier/neutral
- gate/approved
- liquidity/normal
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
wiki_state_hash: 07addb02646bb01c88c17217510bbe41158186192408a65e730c56f1ac3dec38
---

# Sandisk Corporation (SNDK)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 83.37 / 91.68 |
| Market Cap | $116.63B (Sweet Spot $2B-$80B: No) |
| Price | 102.46 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | NORMAL / OK |
| Bull / Bear Edge | 1.020 / 0.000 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 1.0226 / 1.3266 / 0.771 |
| Primary 0.45d Spread / OI / DTE | 11.61% / 7308 / 35 |
| 25d Skew Norm / 5d Delta | 0.0608 / 0.0105 |
| 25d Call Wing (Spread / OI) | 8.70% / 17119.0 |
| 25d Put Wing (Spread / OI) | 4.17% / 5628.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-04 (days: 55, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-11)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[STX]], [[WDC]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 17.35 | 60.28% | 1.0 | 0.8407 | 14.71% | 0.1094 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $235.99 was 176% above SNDK's recorded price of $85.43 (24 analysts)
- **[medium] `short_volume_ratio_spike`:** Short selling pressure on SNDK surged to 30% of volume, well above its 20-day avg of 16%
- **[medium] `price_sentiment_divergence`:** SNDK price down 8.6% with lower than average volume (95.88M vs 121.11M average, 0.8x), weak move that may not be sustainable

### Active Narratives
- Micron Shifts NAND Production From Mobile Phones to Data-Center SSDs *(sent=-0.07142857142857142)*
- US Stock Futures Rise as Tech Extends Rebound; Tesla and SpaceX in Focus on Merger Report *(sent=0.8)*
<!-- STAGE5_END -->
