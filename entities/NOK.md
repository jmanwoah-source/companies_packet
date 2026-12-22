---
ticker: NOK
name: "Nokia Oyj"
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: -35.84
quant_composite_score: 32.08
market_cap: 47252112419.0
execution_sweet_spot: true
options_gate: "NOTE_CONVEXITY"
conv_flag: "NO_DATA"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "OK"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -8.37
s5_sv_pct: 60.33
s5_dtc: 1.6
s5_pc_vol: 0.255
s5_em_5d_pct: 7.29
s5_div: -0.03
s5_wc_mat: null
s5_updated: "2026-12-18"
tags:
- pillar/nextgen_compute
- etf/qtum
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_convexity
- signal/sympathy_lag
wiki_state_hash: 7ce2d04b8a6178645abdb55d6201dad66f79d35d95ea3db6352ddc3fdf20940b
---

# Nokia Oyj (NOK)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -35.84 / 32.08 |
| Market Cap | $47.25B (Sweet Spot $2B-$80B: Yes) |
| Price | 8.35 |
| Options Gate / Structure | NOTE_CONVEXITY / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / OK |
| Bull / Bear Edge | 0.338 / 0.656 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / NO_DATA |
| IV 45d / RV 20d / Vol Ratio | N/A / N/A / N/A |
| Primary 0.45d Spread / OI / DTE | N/A / N/A / 59 |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | 10.53% / 6405.0 |
| 25d Put Wing (Spread / OI) | 7.69% / 2408.0 |
| Risk Note |  | convexity_gate: no quoted contracts in 0.38-0.55 call delta band |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-28 (days: 37, tag: CLEAN_WINDOW)
- Constituent ETFs: QTUM (0.81%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-18)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[CIEN]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -8.37 | 60.33% | 1.6 | 0.2547 | 7.29% | -0.0305 | None |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[CIEN]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $13.91 was 70% above NOK's recorded price of $8.15 (12 analysts)
- **[medium] `short_interest_spike`:** Short interest in NOK rose 23% to 103.59M shares (~1.6 days to cover)
- **[medium] `price_sentiment_divergence`:** NOK price up 6.0% with significantly lower volume (0 vs 53.99M average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
