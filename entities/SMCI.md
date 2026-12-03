---
ticker: SMCI
name: "Super Micro Computer, Inc."
pillar: AI_INFRA
tier: WATCHLIST
net_score: -70.95
quant_composite_score: 14.53
market_cap: 15663233520.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -23.88
s5_sv_pct: 49.35
s5_dtc: 1.45
s5_pc_vol: 1.015
s5_em_5d_pct: 10.72
s5_div: -0.045
s5_wc_mat: 0.0
s5_updated: "2026-12-03"
tags:
- pillar/ai_infra
- etf/dtcr
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/watchlist
- gate/note_low_liq
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: c8c7d0b108fdb0301842d7fc3432b5f5285dc6200367eeaeab32fb44fc91cc8c
---

# Super Micro Computer, Inc. (SMCI)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | WATCHLIST |
| Net Score / Quant Composite | -70.95 / 14.53 |
| Market Cap | $15.66B (Sweet Spot $2B-$80B: Yes) |
| Price | 23.76 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.243 / 0.996 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.7607 / 1.0408 / 0.731 |
| Primary 0.45d Spread / OI / DTE | 54.88% / 0 / 50 |
| 25d Skew Norm / 5d Delta | 0.0577 / -0.1292 |
| 25d Call Wing (Spread / OI) | 136.23% / 0.0 |
| 25d Put Wing (Spread / OI) | 47.41% / 0.0 |
| Risk Note |  | convexity_gate: spread 54.9%; OI 0 < 100 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: DTCR (2.14%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-28 / PUT |
| Triage / Kill Risk / Score Adj | CAUTION / 35% / -3.0 |
| 10-K Corpus / Degraded | 12000 chars / No |
| Primary Risk | Fortress balance sheet (AltmanZ 3.47) and oversold MFI (29.3) create short-squeeze/bounce risk, countering the PUT thesis despite customer concentration risks. |
| Tribunal Summary | Strong balance sheet (AltmanZ 3.47) and oversold technicals (MFI 29.3) pose significant bear-trap risk for a PUT. While customer concentration is a valid fragility, the financial fortress status and potential for a short-squeeze rebound make this a moderate-risk short setup. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-03)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[DELL]], [[HPE]], [[PENG]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -23.88 | 49.35% | 1.45 | 1.0152 | 10.72% | -0.0452 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[DELL]], [[HPE]], [[PENG]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $43.60 sat 70% above SMCI's price of $25.58 when this signal was computed (15 analysts)
- **[high] `options_pc_ratio_extreme`:** SMCI put/call volume ratio reached the 100th percentile of its 1-year range (1.02): put activity is unusually heavy relative to this stock's own history.
- **[medium] `price_sentiment_divergence`:** SMCI price up 7.8% with lower than average volume (30.50M vs 45.23M average, 0.7x), weak move that may not be sustainable
<!-- STAGE5_END -->
