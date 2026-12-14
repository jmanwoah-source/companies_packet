---
ticker: KTOS
name: "Kratos Defense & Security Solutions, Inc."
pillar: DEFENSE
tier: NEUTRAL
net_score: 27.51
quant_composite_score: 63.75
market_cap: 6101944394.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -9.54
s5_sv_pct: 40.05
s5_dtc: 2.24
s5_pc_vol: 0.153
s5_em_5d_pct: 8.32
s5_div: -0.181
s5_wc_mat: 0.0
s5_updated: "2026-12-14"
tags:
- pillar/defense
- etf/jedi
- etf/shld
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 03e0630a4378db23727a86bba691da34f2f6529ecaeba944996640c53468fd50
---

# Kratos Defense & Security Solutions, Inc. (KTOS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 27.51 / 63.75 |
| Market Cap | $6.10B (Sweet Spot $2B-$80B: Yes) |
| Price | 32.41 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.665 / 0.425 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.6587 / 0.6626 / 0.994 |
| Primary 0.45d Spread / OI / DTE | 27.69% / 1456 / 32 |
| 25d Skew Norm / 5d Delta | -0.0767 / -0.1044 |
| 25d Call Wing (Spread / OI) | 103.03% / 523.0 |
| 25d Put Wing (Spread / OI) | 60.00% / 1286.0 |
| Risk Note |  | convexity_gate: spread 27.7% |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: JEDI (1.86%), SHLD (1.03%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-14)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[AVAV]], [[MRCY]], [[RDW]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -9.54 | 40.05% | 2.24 | 0.1529 | 8.32% | -0.1811 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[AVAV]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $70.88 was 118% above KTOS's recorded price of $32.41 (25 analysts)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on KTOS surged to 179% of volume, well above its 20-day avg of 16%
- **[medium] `sentiment_price_divergence`:** KTOS sentiment reads bullish (0.75) while the share price fell 0.9% on Dec 9
<!-- STAGE5_END -->
