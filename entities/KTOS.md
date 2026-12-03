---
ticker: KTOS
name: "Kratos Defense & Security Solutions, Inc."
pillar: DEFENSE
tier: NEUTRAL
net_score: 10.62
quant_composite_score: 55.31
market_cap: 5721631908.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 6.34
s5_sv_pct: 50.12
s5_dtc: 1.69
s5_pc_vol: 0.602
s5_em_5d_pct: 9.07
s5_div: 0.405
s5_wc_mat: 0.0
s5_updated: "2026-12-03"
tags:
- pillar/defense
- etf/jedi
- etf/shld
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
- signal/sympathy_lag
wiki_state_hash: e7b7259c8c2848af7a0e65caf0af3f0a64257b670ff43a96be4f3e5a916a0747
---

# Kratos Defense & Security Solutions, Inc. (KTOS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 10.62 / 55.31 |
| Market Cap | $5.72B (Sweet Spot $2B-$80B: Yes) |
| Price | 30.39 |
| Options Gate / Structure | NOTE_LOW_LIQ / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.664 / 0.574 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.6624 / 0.8425 / 0.786 |
| Primary 0.45d Spread / OI / DTE | 93.88% / 0 / 50 |
| 25d Skew Norm / 5d Delta | -0.0377 / -0.1754 |
| 25d Call Wing (Spread / OI) | 193.33% / 0.0 |
| 25d Put Wing (Spread / OI) | 194.20% / 0.0 |
| Risk Note |  | convexity_gate: spread 93.9%; OI 0 < 100 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: JEDI (1.80%), SHLD (0.88%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-03)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]] | [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[AVAV]], [[MRCY]], [[RDW]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 6.34 | 50.12% | 1.69 | 0.6021 | 9.07% | 0.4045 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[AVAV]], [[RDW]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $72.35 sat 130% above KTOS's price of $31.33 when this signal was computed (26 analysts)
- **[medium] `price_sentiment_divergence`:** KTOS price up 5.0% with significantly lower volume (2.11M vs 4.74M average, 0.4x), weak move that may not be sustainable
- **[medium] `volume_drop_anomaly`:** KTOS shows unusual volume drop: 2.11M vs 4.74M average (0.4x normal), indicating decreased interest or consolidation phase
<!-- STAGE5_END -->
