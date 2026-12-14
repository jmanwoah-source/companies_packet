---
ticker: NOC
name: "Northrop Grumman Corporation"
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: 31.03
quant_composite_score: 65.51
market_cap: 80761963360.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "RICH_VOL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 19.13
s5_sv_pct: 47.77
s5_dtc: 2.69
s5_pc_vol: 0.607
s5_em_5d_pct: 3.58
s5_div: 0.008
s5_wc_mat: 0.0
s5_updated: "2026-12-14"
tags:
- pillar/nextgen_compute
- etf/qtum
- etf/shld
- mcap/mega_corridor
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: e565dd9f36f86e9888c164f3bffc4f4cd1c57781bacc3771ec0bf56dea0608d1
---

# Northrop Grumman Corporation (NOC)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 31.03 / 65.51 |
| Market Cap | $80.76B (Sweet Spot $2B-$80B: No) |
| Price | 568.49 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.495 / 0.222 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / RICH_VOL |
| IV 45d / RV 20d / Vol Ratio | 0.2671 / 0.2168 / 1.232 |
| Primary 0.45d Spread / OI / DTE | 57.14% / 14 / 32 |
| 25d Skew Norm / 5d Delta | -0.0337 / 0.0498 |
| 25d Call Wing (Spread / OI) | 74.29% / 193.0 |
| 25d Put Wing (Spread / OI) | 54.78% / 91.0 |
| Risk Note |  | convexity_gate: spread 57.1%; OI 14 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-26 (days: 43, tag: CLEAN_WINDOW)
- Constituent ETFs: SHLD (7.50%), QTUM (1.50%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-14)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]] | [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[GD]], [[LHX]], [[LMT]], [[RTX]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 19.13 | 47.77% | 2.69 | 0.6074 | 3.58% | 0.0084 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[LHX]], [[LMT]]

### PRO Anomalies
- **[high] `short_volume_ratio_spike`:** Short selling pressure on NOC surged to 105% of volume, well above its 20-day avg of 14%
- **[high] `short_volume_ratio_spike`:** Short selling pressure on NOC surged to 96% of volume, well above its 20-day avg of 14%
- **[high] `short_volume_ratio_spike`:** Short selling pressure on NOC surged to 130% of volume, well above its 20-day avg of 14%
<!-- STAGE5_END -->
