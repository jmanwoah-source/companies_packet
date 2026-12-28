---
ticker: LDOS
name: "Leidos Holdings, Inc."
pillar: DEFENSE
tier: NEUTRAL
net_score: 59.03
quant_composite_score: 79.52
market_cap: 17034161850.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "RICH_VOL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -4.01
s5_sv_pct: 11.24
s5_dtc: 3.79
s5_pc_vol: 0.122
s5_em_5d_pct: 4.33
s5_div: 0.1
s5_wc_mat: 0.0
s5_updated: "2026-12-28"
tags:
- pillar/defense
- etf/jedi
- etf/shld
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: c6bc896fb2b7ddd1bfe28a3e4a7fd1e36feef9923f0ef51b4c3c7d78dee00529
---

# Leidos Holdings, Inc. (LDOS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 59.03 / 79.52 |
| Market Cap | $17.03B (Sweet Spot $2B-$80B: Yes) |
| Price | 139.63 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.639 / 0.063 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / RICH_VOL |
| IV 45d / RV 20d / Vol Ratio | 0.4158 / 0.3380 / 1.230 |
| Primary 0.45d Spread / OI / DTE | 57.14% / 70 / 53 |
| 25d Skew Norm / 5d Delta | -0.1097 / -0.0902 |
| 25d Call Wing (Spread / OI) | 58.65% / 71.0 |
| 25d Put Wing (Spread / OI) | 86.96% / 244.0 |
| Risk Note |  | convexity_gate: spread 57.1%; OI 70 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-16 (days: 50, tag: CLEAN_WINDOW)
- Constituent ETFs: SHLD (2.74%), JEDI (1.26%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-12-02 / CALL |
| Triage / Kill Risk / Score Adj | PASS / 35% / -2.0 |
| 10-K Corpus / Degraded | 13984 chars / No |
| Primary Risk | FCF down 30% YoY signals margin pressure; VA contract outcome is binary risk with draft RFP uncertainty. |
| Tribunal Summary | Strong book-to-bill (1.2x) and fortress balance sheet (AltmanZ 3.15) support the call thesis. However, the 30% FCF decline and pending VA contract RFP introduce margin and binary execution risks that temper the bullish conviction for a 30-60 DTE horizon. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-28)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[CACI]], [[LHX]], [[PSN]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -4.01 | 11.24% | 3.79 | 0.122 | 4.33% | 0.1 | 0.0 |

### PRO Anomalies
- **[medium] `short_interest_spike`:** Short interest in LDOS rose 26% to 4.76M shares (3.9% of float, ~3.8 days to cover)
- **[medium] `volume_drop_anomaly`:** LDOS shows unusual volume drop: 600.39K vs 1.41M average (0.4x normal), indicating decreased interest or consolidation phase
- **[medium] `options_skew_extreme`:** LDOS 25-delta skew flattened to the 0th percentile of its 1-year range: downside protection is unusually cheap versus this stock's own history.

### Active Narratives
- BofA Downgrades Leidos Holdings Amidst Healthcare Challenges *(sent=-0.7142857142857143)*
- Chip Stocks Rally Premarket, Cathie Wood Trims AMD Holding *(sent=0.5714285714285714)*
<!-- STAGE5_END -->
