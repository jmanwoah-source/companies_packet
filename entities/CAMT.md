---
ticker: CAMT
name: "Camtek Ltd."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -75.84
quant_composite_score: 12.08
market_cap: 4322548252.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 9.93
s5_sv_pct: 48.03
s5_dtc: 7.69
s5_pc_vol: 9.441
s5_em_5d_pct: 9.62
s5_div: 0.062
s5_wc_mat: null
s5_updated: "2026-12-24"
tags:
- pillar/semi_subsystems
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/sympathy_lag
wiki_state_hash: e1eedecabc94a9fc08e549d458c66840cad6c5473887cb2f7df71ac5001d0bc0
---

# Camtek Ltd. (CAMT)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -75.84 / 12.08 |
| Market Cap | $4.32B (Sweet Spot $2B-$80B: Yes) |
| Price | 92.51 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.132 / 0.976 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.7083 / 0.7573 / 0.935 |
| Primary 0.45d Spread / OI / DTE | 21.85% / 9 / 57 |
| 25d Skew Norm / 5d Delta | 0.0117 / N/A |
| 25d Call Wing (Spread / OI) | 64.29% / 415.0 |
| 25d Put Wing (Spread / OI) | 87.80% / 350.0 |
| Risk Note |  | convexity_gate: spread 21.8%; OI 9 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-17 (days: 55, tag: CLEAN_WINDOW)
- Constituent ETFs: None

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-24)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[ONTO]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 9.93 | 48.03% | 7.69 | 9.4411 | 9.62% | 0.0622 | None |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[ONTO]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $139.36 was 70% above CAMT's recorded price of $81.88 (11 analysts)
- **[medium] `price_sentiment_divergence`:** CAMT price down 10.2% with significantly lower volume (0 vs 689.13K average, 0.0x), weak move that may not be sustainable
- **[medium] `analyst_called_it`:** CAMT fell 20.4% over the 5 sessions to Dec 10. Shane Brett at Morgan Stanley cut its price target to $152 on Sep 28, 66 days before the move began. Of the 5 firms that published a price target on CAMT in the 90 days before the move, 3 had revised downward, 2 had revised upward and 0 left targets unchanged.
<!-- STAGE5_END -->
