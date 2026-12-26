---
ticker: MXL
name: "MaxLinear, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -7.97
quant_composite_score: 46.02
market_cap: 4299750000.0
execution_sweet_spot: true
options_gate: "NOTE_CONVEXITY"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 4.71
s5_sv_pct: 43.21
s5_dtc: 3.2
s5_pc_vol: 0.826
s5_em_5d_pct: 11.48
s5_div: null
s5_wc_mat: 0.0
s5_updated: "2026-12-25"
tags:
- pillar/semi_subsystems
- etf/xsd
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_convexity
- liquidity/thin_risk
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 16e284a5e73dc6f5bafaff2052e9c9f2ebcbc3abc228e96d5819a99e7712c9ba
---

# MaxLinear, Inc. (MXL)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -7.97 / 46.02 |
| Market Cap | $4.30B (Sweet Spot $2B-$80B: Yes) |
| Price | 47.25 |
| Options Gate / Structure | NOTE_CONVEXITY / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.438 / 0.506 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.9639 / 1.0065 / 0.958 |
| Primary 0.45d Spread / OI / DTE | 15.38% / 84 / 57 |
| 25d Skew Norm / 5d Delta | 0.0518 / -0.0508 |
| 25d Call Wing (Spread / OI) | 35.05% / 90.0 |
| 25d Put Wing (Spread / OI) | 31.11% / 1.0 |
| Risk Note |  | convexity_gate: OI 84 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-04 (days: 40, tag: CLEAN_WINDOW)
- Constituent ETFs: XSD (2.76%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-25)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[CRDO]], [[MTSI]], [[SMTC]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 4.71 | 43.21% | 3.2 | 0.8256 | 11.48% | None | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[MTSI]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $89.09 was 88% above MXL's recorded price of $47.25 (11 analysts)
- **[medium] `price_sentiment_divergence`:** MXL price down 4.4% with significantly lower volume (689.49K vs 1.54M average, 0.4x), weak move that may not be sustainable
- **[medium] `volume_drop_anomaly`:** MXL shows unusual volume drop: 689.49K vs 1.54M average (0.4x normal), indicating decreased interest or consolidation phase
<!-- STAGE5_END -->
