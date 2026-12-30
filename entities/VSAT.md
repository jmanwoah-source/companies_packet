---
ticker: VSAT
name: "Viasat, Inc."
pillar: AI_INFRA
tier: NEUTRAL
net_score: -70.0
quant_composite_score: 15.0
market_cap: 8484996736.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "RICH_VOL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -16.91
s5_sv_pct: 49.27
s5_dtc: 2.62
s5_pc_vol: 0.684
s5_em_5d_pct: 9.35
s5_div: 0.263
s5_wc_mat: 0.0
s5_updated: "2026-12-30"
tags:
- pillar/ai_infra
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: d909b611eacbf541ef299a796fdfe1fcf5579acc27fdde8b4d319f50c062aa4d
---

# Viasat, Inc. (VSAT)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -70.00 / 15.00 |
| Market Cap | $8.48B (Sweet Spot $2B-$80B: Yes) |
| Price | 60.96 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.082 / 0.819 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / RICH_VOL |
| IV 45d / RV 20d / Vol Ratio | 0.7270 / 0.4500 / 1.615 |
| Primary 0.45d Spread / OI / DTE | 34.78% / 266 / 51 |
| 25d Skew Norm / 5d Delta | -0.0121 / 0.0236 |
| 25d Call Wing (Spread / OI) | 59.34% / 600.0 |
| 25d Put Wing (Spread / OI) | 38.20% / 32.0 |
| Risk Note |  | convexity_gate: spread 34.8% |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-04 (days: 36, tag: CLEAN_WINDOW)
- Constituent ETFs: None

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-30)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[IRDM]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -16.91 | 49.27% | 2.62 | 0.6844 | 9.35% | 0.2629 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $106.49 was 76% above VSAT's recorded price of $60.50 (11 analysts)
- **[medium] `options_oi_wall_concentration`:** VSAT has a large put open-interest wall at the $60 strike for 2027-01-15: 30,719 contracts, 52% of all put open interest. Large walls often act as reference levels into expiry.
- **[medium] `volume_drop_anomaly`:** VSAT shows unusual volume drop: 1.22M vs 3.43M average (0.4x normal), indicating decreased interest or consolidation phase
<!-- STAGE5_END -->
