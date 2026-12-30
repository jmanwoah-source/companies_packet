---
ticker: LDOS
name: "Leidos Holdings, Inc."
pillar: DEFENSE
tier: NEUTRAL
net_score: 59.03
quant_composite_score: 79.52
market_cap: 17034161850.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "RICH_VOL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -35.92
s5_sv_pct: 39.59
s5_dtc: 3.79
s5_pc_vol: 0.068
s5_em_5d_pct: 4.47
s5_div: -0.085
s5_wc_mat: 0.0
s5_updated: "2026-12-30"
tags:
- pillar/defense
- etf/jedi
- etf/shld
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/approved
- liquidity/thin_risk
- signal/retail_crowded
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 43446a593665d0c454eb43741e81e6cf824f126e0e3abb53c4e378c06e835a62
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
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.639 / 0.063 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / RICH_VOL |
| IV 45d / RV 20d / Vol Ratio | 0.4053 / 0.3381 / 1.199 |
| Primary 0.45d Spread / OI / DTE | 15.93% / 123 / 51 |
| 25d Skew Norm / 5d Delta | -0.0030 / -0.0306 |
| 25d Call Wing (Spread / OI) | 43.14% / 96.0 |
| 25d Put Wing (Spread / OI) | 48.28% / 68.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-16 (days: 48, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-30)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[CACI]], [[LHX]], [[PSN]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -35.92 | 39.59% | 3.79 | 0.0675 | 4.47% | -0.0849 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[LHX]]

### PRO Anomalies
- **[medium] `short_interest_spike`:** Short interest in LDOS rose 26% to 4.76M shares (3.9% of float, ~3.8 days to cover)
- **[medium] `options_pc_ratio_extreme`:** LDOS put/call volume ratio fell to the 4th percentile of its 1-year range (0.07): call activity is unusually dominant relative to this stock's own history.
- **[medium] `volume_drop_anomaly`:** LDOS shows unusual volume drop: 593.46K vs 1.25M average (0.5x normal), indicating decreased interest or consolidation phase

### Active Narratives
- BofA Downgrades Leidos Holdings Amidst Healthcare Challenges *(sent=-0.7142857142857143)*
- Chip Stocks Rally Premarket, Cathie Wood Trims AMD Holding *(sent=0.5714285714285714)*
<!-- STAGE5_END -->
