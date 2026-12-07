---
ticker: VSAT
name: "Viasat, Inc."
pillar: AI_INFRA
tier: NEUTRAL
net_score: -65.84
quant_composite_score: 17.08
market_cap: 9936744045.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -3.39
s5_sv_pct: 64.95
s5_dtc: 4.73
s5_pc_vol: 0.144
s5_em_5d_pct: 11.75
s5_div: -0.029
s5_wc_mat: 0.0
s5_updated: "2026-12-07"
tags:
- pillar/ai_infra
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: 65aeff147b82a25349b6242616b309f1400e3e6bc34371aa7a413630ee598703
---

# Viasat, Inc. (VSAT)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -65.84 / 17.08 |
| Market Cap | $9.94B (Sweet Spot $2B-$80B: Yes) |
| Price | 71.39 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.161 / 0.833 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.9804 / 1.0199 / 0.961 |
| Primary 0.45d Spread / OI / DTE | 22.95% / 1002 / 39 |
| 25d Skew Norm / 5d Delta | -0.1094 / 0.0095 |
| 25d Call Wing (Spread / OI) | 8.00% / 12499.0 |
| 25d Put Wing (Spread / OI) | 29.51% / 30173.0 |
| Risk Note |  | convexity_gate: spread 23.0% |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-04 (days: 59, tag: CLEAN_WINDOW)
- Constituent ETFs: None

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-07)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[IRDM]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -3.39 | 64.95% | 4.73 | 0.1436 | 11.75% | -0.0292 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $107.64 was 50% above VSAT's recorded price of $71.39 (10 analysts)
- **[medium] `options_oi_wall_concentration`:** VSAT has a large put open-interest wall at the $60 strike for 2027-01-15: 30,168 contracts, 51% of all put open interest. Large walls often act as reference levels into expiry.
- **[medium] `sentiment_price_divergence`:** VSAT sentiment reads bullish (0.33) while the share price fell 4.6% on Dec 2
<!-- STAGE5_END -->
