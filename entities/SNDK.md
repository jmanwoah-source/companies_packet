---
ticker: SNDK
name: "Sandisk Corporation"
pillar: AI_INFRA
tier: NEUTRAL
net_score: 80.91
quant_composite_score: 90.46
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
s5_d30: 23.24
s5_sv_pct: 31.88
s5_dtc: 1.0
s5_pc_vol: 0.732
s5_em_5d_pct: 14.64
s5_div: -0.019
s5_wc_mat: 0.0
s5_updated: "2026-12-09"
tags:
- pillar/ai_infra
- mcap/mega_corridor
- tier/neutral
- gate/approved
- liquidity/tight
- signal/skew_extreme
wiki_state_hash: 6b3987153d331b4d93909354825b4b6cd434414254d43d4f15cda8e33de05839
---

# Sandisk Corporation (SNDK)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 80.91 / 90.46 |
| Market Cap | $116.63B (Sweet Spot $2B-$80B: No) |
| Price | 102.46 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | TIGHT / OK |
| Bull / Bear Edge | 1.018 / 0.062 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 1.0269 / 1.3844 / 0.742 |
| Primary 0.45d Spread / OI / DTE | 6.82% / 1602 / 37 |
| 25d Skew Norm / 5d Delta | 0.0861 / 0.0239 |
| 25d Call Wing (Spread / OI) | 5.71% / 12297.0 |
| 25d Put Wing (Spread / OI) | 11.97% / 5684.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-04 (days: 57, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-09)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[STX]], [[WDC]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 23.24 | 31.88% | 1.0 | 0.7319 | 14.64% | -0.0188 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $235.99 was 163% above SNDK's recorded price of $89.60 (24 analysts)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on SNDK surged to 46% of volume, well above its 20-day avg of 16%
- **[high] `short_volume_ratio_spike`:** Short selling pressure on SNDK surged to 57% of volume, well above its 20-day avg of 16%

### Active Narratives
- Micron Shifts NAND Production From Mobile Phones to Data-Center SSDs *(sent=-0.07142857142857142)*
- US Stock Futures Rise as Tech Extends Rebound; Tesla and SpaceX in Focus on Merger Report *(sent=0.8)*
<!-- STAGE5_END -->
