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
s5_d30: -43.75
s5_sv_pct: 48.77
s5_dtc: 4.09
s5_pc_vol: 2.583
s5_em_5d_pct: 11.27
s5_div: 0.126
s5_wc_mat: 0.0
s5_updated: "2026-12-29"
tags:
- pillar/defense
- etf/jedi
- mcap/small
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: 681e3226e68d0791570ec59ad3d14adb0c4c79baa7eb1aa9e6b8186192b654b4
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
| IV 45d / RV 20d / Vol Ratio | 0.8926 / 0.7758 / 1.151 |
| Primary 0.45d Spread / OI / DTE | 28.57% / 3529 / 52 |
| 25d Skew Norm / 5d Delta | -0.0541 / -0.0003 |
| 25d Call Wing (Spread / OI) | 40.00% / 1146.0 |
| 25d Put Wing (Spread / OI) | 22.22% / 382.0 |
| Risk Note |  | convexity_gate: spread 28.6% |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-24 (days: 57, tag: CLEAN_WINDOW)
- Constituent ETFs: JEDI (6.51%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-29)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[AVAV]], [[KTOS]], [[RKLB]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -43.75 | 48.77% | 4.09 | 2.5831 | 11.27% | 0.1257 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $11.33 was 84% above RDW's recorded price of $6.15 (12 analysts)
- **[medium] `sentiment_price_divergence`:** RDW sentiment reads bullish (0.83) while the share price fell 2.7% on Dec 28
- **[medium] `price_sentiment_divergence`:** RDW price down 2.7% with significantly lower volume (0 vs 11.71M average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
