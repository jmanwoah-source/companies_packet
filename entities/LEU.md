---
ticker: LEU
name: "Centrus Energy Corp."
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: -50.9
quant_composite_score: 24.55
market_cap: 1585369264.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 5.53
s5_sv_pct: 38.82
s5_dtc: 7.1
s5_pc_vol: 1.072
s5_em_5d_pct: 10.72
s5_div: 0.656
s5_wc_mat: 0.0
s5_updated: "2026-12-29"
tags:
- pillar/energy_materials
- etf/ura
- mcap/small
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
wiki_state_hash: 0a58e7e12bed9936a7ac643adfe0382092a3e8223731cc350ad5300911018d20
---

# Centrus Energy Corp. (LEU)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -50.90 / 24.55 |
| Market Cap | $1.59B (Sweet Spot $2B-$80B: No) |
| Price | 79.67 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.307 / 0.784 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.8391 / 0.7928 / 1.058 |
| Primary 0.45d Spread / OI / DTE | 27.40% / 41 / 52 |
| 25d Skew Norm / 5d Delta | 0.0226 / -0.0359 |
| 25d Call Wing (Spread / OI) | 50.00% / 102.0 |
| 25d Put Wing (Spread / OI) | 25.00% / 33.0 |
| Risk Note |  | convexity_gate: spread 27.4%; OI 41 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-10 (days: 43, tag: CLEAN_WINDOW)
- Constituent ETFs: URA (2.00%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-29)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 5.53 | 38.82% | 7.1 | 1.0716 | 10.72% | 0.6557 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $152.74 was 93% above LEU's recorded price of $78.93 (21 analysts)
- **[medium] `sentiment_price_divergence`:** LEU sentiment reads bullish (0.67) while the share price fell 0.9% on Dec 28
- **[high] `volume_drop_anomaly`:** LEU shows unusual volume drop: 279.13K vs 940.86K average (0.3x normal), indicating decreased interest or consolidation phase
<!-- STAGE5_END -->
