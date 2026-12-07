---
ticker: ACHR
name: "Archer Aviation Inc."
pillar: DEFENSE
tier: EMERGING_EDGE
net_score: 68.2
quant_composite_score: 84.1
market_cap: 2645042660.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -12.16
s5_sv_pct: 54.47
s5_dtc: 4.19
s5_pc_vol: 0.224
s5_em_5d_pct: 10.65
s5_div: -0.282
s5_wc_mat: 0.0
s5_updated: "2026-12-07"
tags:
- pillar/defense
- etf/jedi
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/emerging_edge
- gate/note_low_liq
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 9fbcb0570a44552f1bbb14c4e3c3dcab675e8f1ab5ca721176141c8a40d73ef5
---

# Archer Aviation Inc. (ACHR)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | EMERGING_EDGE |
| Net Score / Quant Composite | 68.20 / 84.10 |
| Market Cap | $2.65B (Sweet Spot $2B-$80B: Yes) |
| Price | 3.38 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 1.000 / 0.292 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.8928 / 1.0920 / 0.818 |
| Primary 0.45d Spread / OI / DTE | 21.43% / 0 / 46 |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | 34.48% / 67.0 |
| 25d Put Wing (Spread / OI) | N/A / N/A |
| Risk Note |  | convexity_gate: spread 21.4%; OI 0 < 100 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: JEDI (2.91%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-07)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[BETA]], [[JOBY]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -12.16 | 54.47% | 4.19 | 0.2239 | 10.65% | -0.2823 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[JOBY]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $9.98 was 195% above ACHR's recorded price of $3.38 (9 analysts)
- **[high] `options_pc_ratio_extreme`:** ACHR put/call volume ratio fell to the 1st percentile of its 1-year range (0.06): call activity is unusually dominant relative to this stock's own history.
- **[medium] `sentiment_anomaly`:** ACHR showing significant sentiment anomaly: 1.00 (2.5σ above its recent baseline)
<!-- STAGE5_END -->
