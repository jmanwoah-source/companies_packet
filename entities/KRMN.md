---
ticker: KRMN
name: "Karman Holdings Inc."
pillar: DEFENSE
tier: NEUTRAL
net_score: -18.68
quant_composite_score: 40.66
market_cap: 4160232843.0
execution_sweet_spot: true
options_gate: "NOTE_CONVEXITY"
conv_flag: "NO_DATA"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 4.01
s5_sv_pct: 65.38
s5_dtc: 6.11
s5_pc_vol: 0.448
s5_em_5d_pct: 11.55
s5_div: -0.078
s5_wc_mat: null
s5_updated: "2026-12-10"
tags:
- pillar/defense
- etf/shld
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_convexity
wiki_state_hash: e0bfbbfdae72c66e8b500a45d05782cb7570be18eb5edf247c2f28ecc311f99f
---

# Karman Holdings Inc. (KRMN)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -18.68 / 40.66 |
| Market Cap | $4.16B (Sweet Spot $2B-$80B: Yes) |
| Price | 31.39 |
| Options Gate / Structure | NOTE_CONVEXITY / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.404 / 0.564 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / NO_DATA |
| IV 45d / RV 20d / Vol Ratio | N/A / N/A / N/A |
| Primary 0.45d Spread / OI / DTE | N/A / N/A / 36 |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | 33.33% / 135.0 |
| 25d Put Wing (Spread / OI) | 51.85% / 427.0 |
| Risk Note |  | convexity_gate: no quoted contracts in 0.38-0.55 call delta band |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: SHLD (0.68%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-10)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[KTOS]], [[MRCY]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 4.01 | 65.38% | 6.11 | 0.4481 | 11.55% | -0.0779 | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $65.23 was 91% above KRMN's recorded price of $34.08 (13 analysts)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on KRMN surged to 137% of volume, well above its 20-day avg of 25%
- **[medium] `price_sentiment_divergence`:** KRMN price up 11.6% with significantly lower volume (0 vs 2.81M average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
