---
ticker: SITM
name: "SiTime Corporation"
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -83.5
quant_composite_score: 8.25
market_cap: 13386838098.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 0.0
s5_sv_pct: 42.78
s5_dtc: 2.85
s5_pc_vol: 0.485
s5_em_5d_pct: 13.4
s5_div: 0.524
s5_wc_mat: 0.0
s5_updated: "2026-12-11"
tags:
- pillar/semi_subsystems
- etf/xsd
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
wiki_state_hash: 9ac5bc2acfa815181690031698155a47851a62dd0291784d493d5f5f49c78dd9
---

# SiTime Corporation (SITM)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -83.50 / 8.25 |
| Market Cap | $13.39B (Sweet Spot $2B-$80B: Yes) |
| Price | 147.71 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.100 / 1.124 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.8925 / 4.0593 / 0.220 |
| Primary 0.45d Spread / OI / DTE | 47.21% / 8 / 35 |
| 25d Skew Norm / 5d Delta | 0.1352 / N/A |
| 25d Call Wing (Spread / OI) | 77.27% / 10.0 |
| 25d Put Wing (Spread / OI) | 129.23% / 28.0 |
| Risk Note |  | convexity_gate: spread 47.2%; OI 8 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-03 (days: 53, tag: CLEAN_WINDOW)
- Constituent ETFs: XSD (2.21%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-11)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[MCHP]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 0.0 | 42.78% | 2.85 | 0.485 | 13.4% | 0.5237 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $232.97 was 71% above SITM's recorded price of $135.91 (12 analysts)
- **[medium] `price_sentiment_divergence`:** SITM price down 4.1% with lower than average volume (1.18M vs 1.97M average, 0.6x), weak move that may not be sustainable
- **[medium] `sentiment_price_divergence`:** SITM sentiment reads bullish (0.50) while the share price fell 4.1% on Dec 9
<!-- STAGE5_END -->
