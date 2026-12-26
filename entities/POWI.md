---
ticker: POWI
name: "Power Integrations, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 54.19
quant_composite_score: 77.09
market_cap: 2509660620.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 0.0
s5_sv_pct: 70.89
s5_dtc: 8.17
s5_pc_vol: 0.0
s5_em_5d_pct: 9.07
s5_div: 0.044
s5_wc_mat: 0.0
s5_updated: "2026-12-25"
tags:
- pillar/semi_subsystems
- etf/xsd
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: f1ebdda4f34cf1b30a8a089d836c712364758f22f1cb6d5b37bcaf6b9596e2c7
---

# Power Integrations, Inc. (POWI)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 54.19 / 77.09 |
| Market Cap | $2.51B (Sweet Spot $2B-$80B: Yes) |
| Price | 44.91 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.660 / 0.145 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.7123 / 0.7368 / 0.967 |
| Primary 0.45d Spread / OI / DTE | 106.25% / 2 / 57 |
| 25d Skew Norm / 5d Delta | -0.3866 / N/A |
| 25d Call Wing (Spread / OI) | 182.22% / 1.0 |
| 25d Put Wing (Spread / OI) | 177.01% / 0.0 |
| Risk Note |  | convexity_gate: spread 106.2%; OI 2 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-04 (days: 40, tag: CLEAN_WINDOW)
- Constituent ETFs: XSD (2.12%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-25)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[DIOD]], [[MPWR]], [[NVTS]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 0.0 | 70.89% | 8.17 | 0.0 | 9.07% | 0.0437 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[MPWR]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $58.50 was 30% above POWI's recorded price of $44.91 (4 analysts)
- **[medium] `options_skew_extreme`:** POWI 25-delta skew steepened to the 95th percentile of its 1-year range: demand for downside protection is unusually strong.
- **[medium] `price_sentiment_divergence`:** POWI price down 2.9% with significantly lower volume (274.69K vs 750.52K average, 0.4x), weak move that may not be sustainable
<!-- STAGE5_END -->
