---
ticker: VSAT
name: "Viasat, Inc."
pillar: AI_INFRA
tier: NEUTRAL
net_score: -79.57
quant_composite_score: 10.22
market_cap: 8941538555.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 3.21
s5_sv_pct: 64.64
s5_dtc: 6.72
s5_pc_vol: 0.19
s5_em_5d_pct: 11.34
s5_div: -0.034
s5_wc_mat: 0.0
s5_updated: "2026-12-18"
tags:
- pillar/ai_infra
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: a3cd88622c87de9f1569c12b19e297545c83f677e76aa107691c328b27527b47
---

# Viasat, Inc. (VSAT)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -79.57 / 10.22 |
| Market Cap | $8.94B (Sweet Spot $2B-$80B: Yes) |
| Price | 64.24 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.102 / 1.026 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.7625 / 0.8141 / 0.937 |
| Primary 0.45d Spread / OI / DTE | 24.14% / 62 / 60 |
| 25d Skew Norm / 5d Delta | 0.0201 / 0.0829 |
| 25d Call Wing (Spread / OI) | 52.17% / 278.0 |
| 25d Put Wing (Spread / OI) | 34.97% / 32.0 |
| Risk Note |  | convexity_gate: spread 24.1%; OI 62 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-04 (days: 45, tag: CLEAN_WINDOW)
- Constituent ETFs: None

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-18)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]] | [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[IRDM]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 3.21 | 64.64% | 6.72 | 0.19 | 11.34% | -0.0344 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[IRDM]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $107.64 was 72% above VSAT's recorded price of $62.50 (10 analysts)
- **[medium] `options_oi_wall_concentration`:** VSAT has a large put open-interest wall at the $60 strike for 2027-01-15: 30,334 contracts, 49% of all put open interest. Large walls often act as reference levels into expiry.
- **[medium] `short_volume_ratio_spike`:** Short selling pressure on VSAT surged to 40% of volume, well above its 20-day avg of 24%
<!-- STAGE5_END -->
