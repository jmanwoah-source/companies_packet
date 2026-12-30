---
ticker: HIMX
name: "Himax Technologies, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 47.09
quant_composite_score: 73.54
market_cap: 1348312315.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "RICH_VOL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 14.45
s5_sv_pct: 42.25
s5_dtc: 3.31
s5_pc_vol: 0.781
s5_em_5d_pct: 9.97
s5_div: null
s5_wc_mat: null
s5_updated: "2026-12-30"
tags:
- pillar/semi_subsystems
- mcap/small
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
wiki_state_hash: 660728ac52e153c7b0bb7f466d6f639d3c417aca7411a9b9c4194f24aa7c7578
---

# Himax Technologies, Inc. (HIMX)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 47.09 / 73.54 |
| Market Cap | $1.35B (Sweet Spot $2B-$80B: No) |
| Price | 7.73 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.492 / 0.057 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / RICH_VOL |
| IV 45d / RV 20d / Vol Ratio | 0.8249 / 0.5052 / 1.633 |
| Primary 0.45d Spread / OI / DTE | 40.00% / 47 / 51 |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | 155.56% / 2.0 |
| 25d Put Wing (Spread / OI) | N/A / N/A |
| Risk Note |  | convexity_gate: spread 40.0%; OI 47 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-11 (days: 43, tag: CLEAN_WINDOW)
- Constituent ETFs: None

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-30)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 14.45 | 42.25% | 3.31 | 0.7809 | 9.97% | None | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $19.60 was 157% above HIMX's recorded price of $7.61 (2 analysts)
- **[medium] `sentiment_price_divergence`:** HIMX sentiment reads bullish (1.00) while the share price fell 1.2% on Dec 29
- **[medium] `options_oi_wall_concentration`:** HIMX has a large call open-interest wall at the $10 strike for 2027-01-15: 13,518 contracts, 18% of all call open interest. Large walls often act as reference levels into expiry.
<!-- STAGE5_END -->
