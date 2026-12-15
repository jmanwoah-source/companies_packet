---
ticker: KRMN
name: "Karman Holdings Inc."
pillar: DEFENSE
tier: NEUTRAL
net_score: -11.71
quant_composite_score: 44.14
market_cap: 4555183269.0
execution_sweet_spot: true
options_gate: "NOTE_CONVEXITY"
conv_flag: "NO_DATA"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 18.64
s5_sv_pct: 67.77
s5_dtc: 6.11
s5_pc_vol: 0.18
s5_em_5d_pct: 11.82
s5_div: -0.133
s5_wc_mat: 0.0
s5_updated: "2026-12-15"
tags:
- pillar/defense
- etf/shld
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_convexity
- action/veto_squeeze
- signal/squeeze_veto
wiki_state_hash: ff09313028952a67c925fd52017a7cc7b9884bb80ffd650db0d34766a833848e
---

# Karman Holdings Inc. (KRMN)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -11.71 / 44.14 |
| Market Cap | $4.56B (Sweet Spot $2B-$80B: Yes) |
| Price | 34.37 |
| Options Gate / Structure | NOTE_CONVEXITY / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.450 / 0.550 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / NO_DATA |
| IV 45d / RV 20d / Vol Ratio | N/A / N/A / N/A |
| Primary 0.45d Spread / OI / DTE | N/A / N/A / 31 |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | 40.00% / 161.0 |
| 25d Put Wing (Spread / OI) | 57.78% / 418.0 |
| Risk Note |  | convexity_gate: no quoted contracts in 0.38-0.55 call delta band |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: SHLD (0.71%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-15)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[KTOS]], [[MRCY]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 18.64 | 67.77% | 6.11 | 0.1797 | 11.82% | -0.1327 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $66.00 was 84% above KRMN's recorded price of $35.75 (13 analysts)
- **[medium] `short_volume_ratio_spike`:** Short selling pressure on KRMN surged to 38% of volume, well above its 20-day avg of 24%
- **[medium] `price_sentiment_divergence`:** KRMN price up 4.0% with significantly lower volume (0 vs 3.00M average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
