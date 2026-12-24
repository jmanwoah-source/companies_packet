---
ticker: LDOS
name: "Leidos Holdings, Inc."
pillar: DEFENSE
tier: NEUTRAL
net_score: 44.91
quant_composite_score: 72.45
market_cap: 16960964850.0
execution_sweet_spot: true
options_gate: "NOTE_CONVEXITY"
conv_flag: "RICH_VOL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -0.34
s5_sv_pct: 45.1
s5_dtc: 4.0
s5_pc_vol: 1.591
s5_em_5d_pct: 4.13
s5_div: -0.106
s5_wc_mat: 0.0
s5_updated: "2026-12-24"
tags:
- pillar/defense
- etf/jedi
- etf/shld
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_convexity
- liquidity/thin_risk
- signal/skew_extreme
wiki_state_hash: 8ba9103cd799e208b6492d4ac3759184ec4b0c12d10b175e7e4dac712b265e8e
---

# Leidos Holdings, Inc. (LDOS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 44.91 / 72.45 |
| Market Cap | $16.96B (Sweet Spot $2B-$80B: Yes) |
| Price | 139.03 |
| Options Gate / Structure | NOTE_CONVEXITY / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.542 / 0.131 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / RICH_VOL |
| IV 45d / RV 20d / Vol Ratio | 0.3956 / 0.3414 / 1.159 |
| Primary 0.45d Spread / OI / DTE | 13.53% / 70 / 57 |
| 25d Skew Norm / 5d Delta | 0.0276 / 0.1153 |
| 25d Call Wing (Spread / OI) | 25.95% / 71.0 |
| 25d Put Wing (Spread / OI) | 18.87% / 244.0 |
| Risk Note |  | convexity_gate: OI 70 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-16 (days: 54, tag: CLEAN_WINDOW)
- Constituent ETFs: SHLD (2.82%), JEDI (1.27%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-12-02 / CALL |
| Triage / Kill Risk / Score Adj | PASS / 35% / -2.0 |
| 10-K Corpus / Degraded | 13984 chars / No |
| Primary Risk | FCF down 30% YoY signals margin pressure; VA contract outcome is binary risk with draft RFP uncertainty. |
| Tribunal Summary | Strong book-to-bill (1.2x) and fortress balance sheet (AltmanZ 3.15) support the call thesis. However, the 30% FCF decline and pending VA contract RFP introduce margin and binary execution risks that temper the bullish conviction for a 30-60 DTE horizon. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-24)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[CACI]], [[LHX]], [[PSN]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -0.34 | 45.1% | 4.0 | 1.5915 | 4.13% | -0.1057 | 0.0 |

### PRO Anomalies
- **[medium] `options_skew_extreme`:** LDOS 25-delta skew flattened to the 0th percentile of its 1-year range: downside protection is unusually cheap versus this stock's own history.
- **[medium] `volume_drop_anomaly`:** LDOS shows unusual volume drop: 493.87K vs 1.45M average (0.3x normal), indicating decreased interest or consolidation phase
- **[medium] `mentions_3std_deviation`:** LDOS Mentions is significantly above, 3.0 standard deviations above baseline (current: 27.00, baseline: 9.07)

### Active Narratives
- BofA Downgrades Leidos Holdings Amidst Healthcare Challenges *(sent=-0.7142857142857143)*
- Chip Stocks Rally Premarket, Cathie Wood Trims AMD Holding *(sent=0.5714285714285714)*
<!-- STAGE5_END -->
