---
ticker: POWI
name: "Power Integrations, Inc."
pillar: SEMI_SUBSYSTEMS
tier: EMERGING_EDGE
net_score: 83.14
quant_composite_score: 91.57
market_cap: 2400690720.0
execution_sweet_spot: true
options_gate: "NOTE_CONVEXITY"
conv_flag: "NO_DATA"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "UNKNOWN"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 13.68
s5_sv_pct: 72.34
s5_dtc: 5.12
s5_pc_vol: 0.375
s5_em_5d_pct: 9.35
s5_div: 0.058
s5_wc_mat: 0.0
s5_updated: "2026-12-04"
tags:
- pillar/semi_subsystems
- etf/xsd
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/emerging_edge
- gate/note_convexity
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: f7b82fb8e0eb50208faa9bfe2670cb894957874d8fa8e172b10a1a70a1c46b8e
---

# Power Integrations, Inc. (POWI)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | EMERGING_EDGE |
| Net Score / Quant Composite | 83.14 / 91.57 |
| Market Cap | $2.40B (Sweet Spot $2B-$80B: Yes) |
| Price | 42.96 |
| Options Gate / Structure | NOTE_CONVEXITY / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / UNKNOWN |
| Bull / Bear Edge | 1.075 / 0.061 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / NO_DATA |
| IV 45d / RV 20d / Vol Ratio | N/A / N/A / N/A |
| Primary 0.45d Spread / OI / DTE | N/A / N/A / N/A |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | N/A / N/A |
| 25d Put Wing (Spread / OI) | N/A / N/A |
| Risk Note |  | convexity_gate: empty option chain |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: XSD (2.55%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-04)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]] | [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[DIOD]], [[MPWR]], [[NVTS]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 13.68 | 72.34% | 5.12 | 0.375 | 9.35% | 0.0583 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[MPWR]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $58.50 was 30% above POWI's $44.76 price on Dec 4 (4 analysts)
- **[medium] `options_skew_extreme`:** POWI 25-delta skew steepened to the 100th percentile of its 1-year range: demand for downside protection is unusually strong.
- **[medium] `price_sentiment_divergence`:** POWI price up 4.4% with lower than average volume (467.21K vs 752.64K average, 0.6x), weak move that may not be sustainable
<!-- STAGE5_END -->
