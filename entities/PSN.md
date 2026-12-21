---
ticker: PSN
name: "Parsons Corporation"
pillar: DEFENSE
tier: NEUTRAL
net_score: 7.89
quant_composite_score: 53.94
market_cap: 6063215550.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "RICH_VOL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 10.17
s5_sv_pct: 66.8
s5_dtc: 5.77
s5_pc_vol: 0.025
s5_em_5d_pct: 6.19
s5_div: -0.102
s5_wc_mat: 0.0
s5_updated: "2026-12-18"
tags:
- pillar/defense
- etf/jedi
- etf/shld
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/early_inst_bull
wiki_state_hash: ce68f111e84c8aa14b4fcb73cbbdf90c36daefaea4ca033e5fa8236424672346
---

# Parsons Corporation (PSN)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 7.89 / 53.94 |
| Market Cap | $6.06B (Sweet Spot $2B-$80B: Yes) |
| Price | 57.45 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.403 / 0.336 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / RICH_VOL |
| IV 45d / RV 20d / Vol Ratio | 0.4257 / 0.3556 / 1.197 |
| Primary 0.45d Spread / OI / DTE | 31.58% / 1 / 60 |
| 25d Skew Norm / 5d Delta | -0.1468 / N/A |
| 25d Call Wing (Spread / OI) | 96.30% / 1.0 |
| 25d Put Wing (Spread / OI) | 165.96% / 0.0 |
| Risk Note |  | convexity_gate: spread 31.6%; OI 1 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-10 (days: 51, tag: CLEAN_WINDOW)
- Constituent ETFs: JEDI (1.72%), SHLD (1.02%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-18)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[LDOS]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 10.17 | 66.8% | 5.77 | 0.025 | 6.19% | -0.1018 | 0.0 |

### PRO Anomalies
- **[medium] `price_sentiment_divergence`:** PSN price down 2.0% with lower than average volume (603.44K vs 1.01M average, 0.6x), weak move that may not be sustainable
- **[medium] `price_sentiment_divergence`:** PSN price down 3.1% with lower than average volume (575.84K vs 1.01M average, 0.6x), weak move that may not be sustainable
- **[high] `short_volume_ratio_spike`:** Short selling pressure on PSN surged to 508% of volume, well above its 20-day avg of 25%
<!-- STAGE5_END -->
