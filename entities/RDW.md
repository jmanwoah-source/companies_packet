---
ticker: RDW
name: "Redwire Corp"
pillar: DEFENSE
tier: NEUTRAL
net_score: -44.86
quant_composite_score: 27.57
market_cap: 1581384080.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "RICH_VOL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -20.41
s5_sv_pct: 57.76
s5_dtc: 4.09
s5_pc_vol: 4.908
s5_em_5d_pct: 11.27
s5_div: 0.174
s5_wc_mat: 0.0
s5_updated: "2026-12-30"
tags:
- pillar/defense
- etf/jedi
- mcap/small
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: b23a022934846c15598919035471b4bc9de76ab4e7a6c2c2b7c10cc94e7c9ea6
---

# Redwire Corp (RDW)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -44.86 / 27.57 |
| Market Cap | $1.58B (Sweet Spot $2B-$80B: No) |
| Price | 6.32 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.199 / 0.609 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / RICH_VOL |
| IV 45d / RV 20d / Vol Ratio | 0.8780 / 0.7551 / 1.163 |
| Primary 0.45d Spread / OI / DTE | 31.58% / 3541 / 51 |
| 25d Skew Norm / 5d Delta | 0.0188 / N/A |
| 25d Call Wing (Spread / OI) | 22.22% / 1161.0 |
| 25d Put Wing (Spread / OI) | 54.55% / 455.0 |
| Risk Note |  | convexity_gate: spread 31.6% |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-24 (days: 56, tag: CLEAN_WINDOW)
- Constituent ETFs: JEDI (6.51%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-30)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[AVAV]], [[KTOS]], [[RKLB]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -20.41 | 57.76% | 4.09 | 4.9082 | 11.27% | 0.1742 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $11.33 was 84% above RDW's recorded price of $6.14 (12 analysts)
- **[medium] `short_volume_ratio_spike`:** Short selling pressure on RDW surged to 35% of volume, well above its 20-day avg of 21%
- **[medium] `options_pc_ratio_extreme`:** RDW put/call volume ratio reached the 98th percentile of its 1-year range (4.91): put activity is unusually heavy relative to this stock's own history.
<!-- STAGE5_END -->
