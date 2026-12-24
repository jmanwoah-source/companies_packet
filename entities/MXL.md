---
ticker: MXL
name: "MaxLinear, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -11.43
quant_composite_score: 44.28
market_cap: 4853940000.0
execution_sweet_spot: true
options_gate: "NOTE_CONVEXITY"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -34.55
s5_sv_pct: 43.41
s5_dtc: 2.21
s5_pc_vol: 1.603
s5_em_5d_pct: 12.1
s5_div: 0.246
s5_wc_mat: 0.0
s5_updated: "2026-12-24"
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
wiki_state_hash: d3c941fc960d1248ff230885c39f95b7b40f9fd21d710454e9a30d77e428e76a
---

# MaxLinear, Inc. (MXL)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -11.43 / 44.28 |
| Market Cap | $4.85B (Sweet Spot $2B-$80B: Yes) |
| Price | 53.34 |
| Options Gate / Structure | NOTE_CONVEXITY / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.426 / 0.524 |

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

- Earnings: 2027-02-04 (days: 42, tag: CLEAN_WINDOW)
- Constituent ETFs: XSD (2.13%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-24)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[CRDO]], [[MTSI]], [[SMTC]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -34.55 | 43.41% | 2.21 | 1.6027 | 12.1% | 0.2464 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[CRDO]], [[SMTC]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $89.09 was 80% above MXL's recorded price of $49.42 (11 analysts)
- **[medium] `sentisense_score_3std_deviation`:** MXL SentiSense Score is significantly below, 3.2 standard deviations below baseline (current: -34.71, baseline: 11.00)
- **[medium] `mention_anomaly`:** MXL experiencing significant mention volume spike: 25 mentions (2.2σ above its recent baseline)
<!-- STAGE5_END -->
