---
ticker: LDOS
name: "Leidos Holdings, Inc."
pillar: DEFENSE
tier: NEUTRAL
net_score: 73.02
quant_composite_score: 86.51
market_cap: 17034161850.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -9.54
s5_sv_pct: 47.81
s5_dtc: 3.79
s5_pc_vol: 0.715
s5_em_5d_pct: 4.47
s5_div: 0.121
s5_wc_mat: 0.0
s5_updated: "2026-12-29"
tags:
- pillar/defense
- etf/jedi
- etf/shld
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 8cf3b686ec812075036eaefcad00daaf10a855a5055342561b8f94055a4df9f9
---

# Leidos Holdings, Inc. (LDOS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 73.02 / 86.51 |
| Market Cap | $17.03B (Sweet Spot $2B-$80B: Yes) |
| Price | 139.63 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.869 / 0.079 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.3875 / 0.3398 / 1.141 |
| Primary 0.45d Spread / OI / DTE | 27.64% / 70 / 52 |
| 25d Skew Norm / 5d Delta | 0.0286 / 0.0010 |
| 25d Call Wing (Spread / OI) | 25.81% / 71.0 |
| 25d Put Wing (Spread / OI) | 44.16% / 68.0 |
| Risk Note |  | convexity_gate: spread 27.6%; OI 70 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-16 (days: 49, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-29)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[CACI]], [[LHX]], [[PSN]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -9.54 | 47.81% | 3.79 | 0.7152 | 4.47% | 0.1212 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[LHX]]

### PRO Anomalies
- **[medium] `short_interest_spike`:** Short interest in LDOS rose 26% to 4.76M shares (3.9% of float, ~3.8 days to cover)
- **[medium] `options_skew_extreme`:** LDOS 25-delta skew flattened to the 2nd percentile of its 1-year range: downside protection is unusually cheap versus this stock's own history.
- **[medium] `volume_drop_anomaly`:** LDOS shows unusual volume drop: 468.22K vs 1.35M average (0.3x normal), indicating decreased interest or consolidation phase

### Active Narratives
- BofA Downgrades Leidos Holdings Amidst Healthcare Challenges *(sent=-0.7142857142857143)*
- Chip Stocks Rally Premarket, Cathie Wood Trims AMD Holding *(sent=0.5714285714285714)*
<!-- STAGE5_END -->
