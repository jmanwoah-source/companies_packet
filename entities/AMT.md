---
ticker: AMT
name: "American Tower Corporation"
pillar: AI_INFRA
tier: NEUTRAL
net_score: -15.46
quant_composite_score: 42.27
market_cap: 94742347560.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -5.53
s5_sv_pct: 48.94
s5_dtc: 3.01
s5_pc_vol: 0.946
s5_em_5d_pct: 3.03
s5_div: 0.055
s5_wc_mat: 0.0
s5_updated: "2026-12-31"
tags:
- pillar/ai_infra
- etf/dtcr
- mcap/mega_corridor
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 18545a6f4936ee5989c8c766beadc0185e253fa03953bd35803095a608de5bf9
---

# American Tower Corporation (AMT)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -15.46 / 42.27 |
| Market Cap | $94.74B (Sweet Spot $2B-$80B: No) |
| Price | 204.29 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.447 / 0.580 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.2166 / 0.2123 / 1.020 |
| Primary 0.45d Spread / OI / DTE | 57.78% / 618 / 50 |
| 25d Skew Norm / 5d Delta | -0.0480 / N/A |
| 25d Call Wing (Spread / OI) | 18.18% / 1026.0 |
| 25d Put Wing (Spread / OI) | 32.26% / 155.0 |
| Risk Note |  | convexity_gate: spread 57.8% |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-23 (days: 54, tag: CLEAN_WINDOW)
- Constituent ETFs: DTCR (16.27%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-31)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[CCI]], [[SBAC]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -5.53 | 48.94% | 3.01 | 0.9461 | 3.03% | 0.0548 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[SBAC]]

### PRO Anomalies
- **[medium] `short_volume_ratio_spike`:** Short selling pressure on AMT surged to 24% of volume, well above its 20-day avg of 16%
- **[medium] `price_sentiment_divergence`:** AMT price down 2.1% with lower than average volume (2.18M vs 2.84M average, 0.8x), weak move that may not be sustainable
- **[medium] `sentiment_price_divergence`:** AMT sentiment reads bullish (0.29) while the share price fell 1.7% on Dec 29
<!-- STAGE5_END -->
