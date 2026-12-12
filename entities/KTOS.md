---
ticker: KTOS
name: "Kratos Defense & Security Solutions, Inc."
pillar: DEFENSE
tier: NEUTRAL
net_score: 23.1
quant_composite_score: 61.55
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
s5_d30: 7.04
s5_sv_pct: 39.97
s5_dtc: 2.24
s5_pc_vol: 0.715
s5_em_5d_pct: 8.94
s5_div: 0.013
s5_wc_mat: 0.0
s5_updated: "2026-12-11"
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
wiki_state_hash: 00a1c5fab7c1ffab105490924a6751c89ce31bb582bafeb3c95596d2a9b54b30
---

# Kratos Defense & Security Solutions, Inc. (KTOS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 23.10 / 61.55 |
| Market Cap | $6.10B (Sweet Spot $2B-$80B: Yes) |
| Price | 32.41 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.625 / 0.425 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.6481 / 0.6857 / 0.945 |
| Primary 0.45d Spread / OI / DTE | 40.00% / 1466 / 35 |
| 25d Skew Norm / 5d Delta | 0.0512 / 0.1449 |
| 25d Call Wing (Spread / OI) | 25.00% / 512.0 |
| 25d Put Wing (Spread / OI) | 74.07% / 1295.0 |
| Risk Note |  | convexity_gate: spread 40.0% |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: JEDI (1.86%), SHLD (1.03%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-11)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[AVAV]], [[MRCY]], [[RDW]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 7.04 | 39.97% | 2.24 | 0.7148 | 8.94% | 0.013 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[KRMN]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $70.88 was 115% above KTOS's recorded price of $32.93 (25 analysts)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on KTOS surged to 179% of volume, well above its 20-day avg of 16%
- **[medium] `sentiment_price_divergence`:** KTOS sentiment reads bullish (0.75) while the share price fell 0.9% on Dec 9
<!-- STAGE5_END -->
