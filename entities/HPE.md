---
ticker: HPE
name: "Hewlett Packard Enterprise Company"
pillar: AI_INFRA
tier: EMERGING_EDGE
net_score: 71.3
quant_composite_score: 85.65
market_cap: 56272160000.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 33.5
s5_sv_pct: 63.48
s5_dtc: 2.93
s5_pc_vol: 0.326
s5_em_5d_pct: 8.39
s5_div: 0.037
s5_wc_mat: 0.0
s5_updated: "2026-12-04"
tags:
- pillar/ai_infra
- etf/dtcr
- etf/qtum
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/emerging_edge
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 4b3521f7c6fa358311d258c45484ed07eac19dd8382d59515f577f65313c98ff
---

# Hewlett Packard Enterprise Company (HPE)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | EMERGING_EDGE |
| Net Score / Quant Composite | 71.30 / 85.65 |
| Market Cap | $56.27B (Sweet Spot $2B-$80B: Yes) |
| Price | 42.76 |
| Options Gate / Structure | NOTE_LOW_LIQ / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 1.132 / 0.372 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.5297 / 1.1646 / 0.455 |
| Primary 0.45d Spread / OI / DTE | 113.49% / 5 / 49 |
| 25d Skew Norm / 5d Delta | 0.1108 / -0.0789 |
| 25d Call Wing (Spread / OI) | 69.50% / 0.0 |
| 25d Put Wing (Spread / OI) | 36.95% / 67.0 |
| Risk Note |  | convexity_gate: spread 113.5%; OI 5 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2026-11-23 (days: -11, tag: POST_EARNINGS_DRIFT)
- Constituent ETFs: DTCR (2.13%), QTUM (1.35%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-04)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]] | [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[ANET]], [[DELL]], [[SMCI]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 33.5 | 63.48% | 2.93 | 0.3255 | 8.39% | 0.0375 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[DELL]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $64.77 was 34% above HPE's $48.01 price on Dec 4 (21 analysts)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on HPE surged to 30% of volume, well above its 20-day avg of 13%
- **[medium] `sentiment_price_divergence`:** HPE sentiment reads bullish (0.78) while the share price fell 1.2% on Dec 2
<!-- STAGE5_END -->
