---
ticker: HPE
name: "Hewlett Packard Enterprise Company"
pillar: AI_INFRA
tier: EMERGING_EDGE
net_score: 57.22
quant_composite_score: 78.61
market_cap: 60825520000.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -9.54
s5_sv_pct: 33.61
s5_dtc: 2.93
s5_pc_vol: 1.282
s5_em_5d_pct: 8.59
s5_div: 0.072
s5_wc_mat: 0.0
s5_updated: "2026-12-07"
tags:
- pillar/ai_infra
- etf/dtcr
- etf/qtum
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/emerging_edge
- gate/note_low_liq
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: ad68eb40b5af9ce7d08ac48eb3a54ba96c31c918062a7ad86e1502a8fb9b7f77
---

# Hewlett Packard Enterprise Company (HPE)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | EMERGING_EDGE |
| Net Score / Quant Composite | 57.22 / 78.61 |
| Market Cap | $60.83B (Sweet Spot $2B-$80B: Yes) |
| Price | 46.22 |
| Options Gate / Structure | NOTE_LOW_LIQ / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 1.021 / 0.468 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.6522 / 1.0818 / 0.603 |
| Primary 0.45d Spread / OI / DTE | 42.70% / 1 / 46 |
| 25d Skew Norm / 5d Delta | 0.3413 / 0.1825 |
| 25d Call Wing (Spread / OI) | 53.06% / 2.0 |
| 25d Put Wing (Spread / OI) | 99.11% / 0.0 |
| Risk Note |  | convexity_gate: spread 42.7%; OI 1 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2026-11-23 (days: -14, tag: POST_EARNINGS_DRIFT)
- Constituent ETFs: DTCR (2.38%), QTUM (1.38%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-07)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[ANET]], [[DELL]], [[SMCI]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -9.54 | 33.61% | 2.93 | 1.2818 | 8.59% | 0.0721 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[DELL]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $64.39 was 39% above HPE's recorded price of $46.22 (21 analysts)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on HPE surged to 30% of volume, well above its 20-day avg of 13%
- **[medium] `sentiment_price_divergence`:** HPE sentiment reads bullish (0.78) while the share price fell 1.2% on Dec 2
<!-- STAGE5_END -->
