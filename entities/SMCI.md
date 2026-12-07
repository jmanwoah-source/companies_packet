---
ticker: SMCI
name: "Super Micro Computer, Inc."
pillar: AI_INFRA
tier: WATCHLIST
net_score: -72.1
quant_composite_score: 13.95
market_cap: 16170838310.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -40.87
s5_sv_pct: 48.9
s5_dtc: 1.45
s5_pc_vol: 0.315
s5_em_5d_pct: 11.34
s5_div: -0.081
s5_wc_mat: 0.0
s5_updated: "2026-12-07"
tags:
- pillar/ai_infra
- etf/dtcr
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/watchlist
- gate/note_low_liq
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 3b060dc79d5a48b8931adc5202a1477be0dce892f58c753cd03276c4e4360598
---

# Super Micro Computer, Inc. (SMCI)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | WATCHLIST |
| Net Score / Quant Composite | -72.10 / 13.95 |
| Market Cap | $16.17B (Sweet Spot $2B-$80B: Yes) |
| Price | 24.53 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.200 / 0.973 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.8137 / 1.0180 / 0.799 |
| Primary 0.45d Spread / OI / DTE | 41.86% / 10 / 46 |
| 25d Skew Norm / 5d Delta | 0.1895 / 0.1318 |
| 25d Call Wing (Spread / OI) | 53.42% / 2.0 |
| 25d Put Wing (Spread / OI) | 41.89% / 84.0 |
| Risk Note |  | convexity_gate: spread 41.9%; OI 10 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-02 (days: 57, tag: CLEAN_WINDOW)
- Constituent ETFs: DTCR (2.27%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-28 / PUT |
| Triage / Kill Risk / Score Adj | CAUTION / 35% / -3.0 |
| 10-K Corpus / Degraded | 12000 chars / No |
| Primary Risk | Fortress balance sheet (AltmanZ 3.47) and oversold MFI (29.3) create short-squeeze/bounce risk, countering the PUT thesis despite customer concentration risks. |
| Tribunal Summary | Strong balance sheet (AltmanZ 3.47) and oversold technicals (MFI 29.3) pose significant bear-trap risk for a PUT. While customer concentration is a valid fragility, the financial fortress status and potential for a short-squeeze rebound make this a moderate-risk short setup. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-07)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[DELL]], [[HPE]], [[PENG]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -40.87 | 48.9% | 1.45 | 0.3148 | 11.34% | -0.0814 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[DELL]]

### PRO Anomalies
- **[medium] `sentiment_price_divergence`:** SMCI sentiment reads bullish (1.00) while the share price fell 4.8% on Dec 6
- **[medium] `analyst_target_divergence`:** Analyst mean target $43.60 was 77% above SMCI's recorded price of $24.53 (15 analysts)
- **[medium] `options_pc_ratio_extreme`:** SMCI put/call volume ratio reached the 98th percentile of its 1-year range (0.89): put activity is unusually heavy relative to this stock's own history.
<!-- STAGE5_END -->
