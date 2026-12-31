---
ticker: CEVA
name: "CEVA, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -68.05
quant_composite_score: 15.98
market_cap: 723166396.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "RICH_VOL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -4.01
s5_sv_pct: 34.09
s5_dtc: 7.43
s5_pc_vol: 0.013
s5_em_5d_pct: 9.9
s5_div: null
s5_wc_mat: 0.0
s5_updated: "2026-12-31"
tags:
- pillar/semi_subsystems
- etf/xsd
- mcap/small
- tier/neutral
- gate/note_low_liq
- signal/sympathy_lag
wiki_state_hash: 91a2235b4f43a34aaa61a20eb991ab6ffcdd05d0d026a967440e2898b7224142
---

# CEVA, Inc. (CEVA)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -68.05 / 15.98 |
| Market Cap | $723.2M (Sweet Spot $2B-$80B: No) |
| Price | 25.35 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.065 / 0.770 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / RICH_VOL |
| IV 45d / RV 20d / Vol Ratio | 0.7628 / 0.5785 / 1.319 |
| Primary 0.45d Spread / OI / DTE | 85.71% / 1 / 50 |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | 129.41% / 142.0 |
| 25d Put Wing (Spread / OI) | N/A / N/A |
| Risk Note |  | convexity_gate: spread 85.7%; OI 1 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-16 (days: 47, tag: CLEAN_WINDOW)
- Constituent ETFs: XSD (0.60%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-31)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[ARM]], [[RMBS]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -4.01 | 34.09% | 7.43 | 0.0129 | 9.9% | None | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[RMBS]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $37.11 was 54% above CEVA's recorded price of $24.08 (9 analysts)
- **[medium] `price_sentiment_divergence`:** CEVA price down 2.1% with significantly lower volume (0 vs 375.67K average, 0.0x), weak move that may not be sustainable
- **[medium] `price_sentiment_divergence`:** CEVA price down 4.1% with significantly lower volume (143.27K vs 371.34K average, 0.4x), weak move that may not be sustainable
<!-- STAGE5_END -->
