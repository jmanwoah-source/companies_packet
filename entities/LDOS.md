---
ticker: LDOS
name: "Leidos Holdings, Inc."
pillar: DEFENSE
tier: NEUTRAL
net_score: 75.66
quant_composite_score: 87.83
market_cap: 17272052100.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -4.27
s5_sv_pct: 62.09
s5_dtc: 4.0
s5_pc_vol: 0.012
s5_em_5d_pct: 5.23
s5_div: 0.005
s5_wc_mat: 0.0
s5_updated: "2026-12-15"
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
wiki_state_hash: c34a64d7d5ac319a3bb0a2d021a5b15468fab338adb71a152f3fbfb4d6001e2a
---

# Leidos Holdings, Inc. (LDOS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 75.66 / 87.83 |
| Market Cap | $17.27B (Sweet Spot $2B-$80B: Yes) |
| Price | 141.58 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.965 / 0.125 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.3802 / 0.3495 / 1.088 |
| Primary 0.45d Spread / OI / DTE | 25.64% / 184 / 31 |
| 25d Skew Norm / 5d Delta | -0.0121 / -0.1052 |
| 25d Call Wing (Spread / OI) | 31.82% / 38.0 |
| 25d Put Wing (Spread / OI) | 59.15% / 45.0 |
| Risk Note |  | convexity_gate: spread 25.6% |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: SHLD (2.91%), JEDI (1.33%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-12-02 / CALL |
| Triage / Kill Risk / Score Adj | PASS / 35% / -2.0 |
| 10-K Corpus / Degraded | 13984 chars / No |
| Primary Risk | FCF down 30% YoY signals margin pressure; VA contract outcome is binary risk with draft RFP uncertainty. |
| Tribunal Summary | Strong book-to-bill (1.2x) and fortress balance sheet (AltmanZ 3.15) support the call thesis. However, the 30% FCF decline and pending VA contract RFP introduce margin and binary execution risks that temper the bullish conviction for a 30-60 DTE horizon. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-15)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[CACI]], [[LHX]], [[PSN]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -4.27 | 62.09% | 4.0 | 0.012 | 5.23% | 0.0053 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[LHX]]

### PRO Anomalies
- **[medium] `short_volume_ratio_spike`:** Short selling pressure on LDOS surged to 25% of volume, well above its 20-day avg of 16%
- **[high] `options_pc_ratio_extreme`:** LDOS put/call volume ratio fell to the 1st percentile of its 1-year range (0.01): call activity is unusually dominant relative to this stock's own history.
- **[medium] `options_skew_extreme`:** LDOS 25-delta skew steepened to the 99th percentile of its 1-year range: demand for downside protection is unusually strong.

### Active Narratives
- BofA Downgrades Leidos Holdings Amidst Healthcare Challenges *(sent=-0.7142857142857143)*
- Chip Stocks Rally Premarket, Cathie Wood Trims AMD Holding *(sent=0.5714285714285714)*
<!-- STAGE5_END -->
