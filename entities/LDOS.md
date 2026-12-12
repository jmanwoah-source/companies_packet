---
ticker: LDOS
name: "Leidos Holdings, Inc."
pillar: DEFENSE
tier: NEUTRAL
net_score: 70.76
quant_composite_score: 85.38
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
s5_d30: 4.01
s5_sv_pct: 70.14
s5_dtc: 4.0
s5_pc_vol: 0.091
s5_em_5d_pct: 5.09
s5_div: -0.043
s5_wc_mat: 0.0
s5_updated: "2026-12-11"
tags:
- pillar/defense
- etf/jedi
- etf/shld
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: b9fe9dcc76e5c98a41805839ad0eada50414f0690eb65dfc7f9b112b1b5d8cfe
---

# Leidos Holdings, Inc. (LDOS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 70.76 / 85.38 |
| Market Cap | $17.27B (Sweet Spot $2B-$80B: Yes) |
| Price | 141.58 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.875 / 0.125 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.3449 / 0.3534 / 0.976 |
| Primary 0.45d Spread / OI / DTE | 63.83% / 35 / 35 |
| 25d Skew Norm / 5d Delta | 0.1081 / N/A |
| 25d Call Wing (Spread / OI) | 159.42% / 331.0 |
| 25d Put Wing (Spread / OI) | 170.00% / 25.0 |
| Risk Note |  | convexity_gate: spread 63.8%; OI 35 < 100 |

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
## Stage 5: Live Signal Telemetry (2026-12-11)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[CACI]], [[LHX]], [[PSN]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 4.01 | 70.14% | 4.0 | 0.0914 | 5.09% | -0.0432 | 0.0 |

### PRO Anomalies
- **[high] `short_volume_ratio_spike`:** Short selling pressure on LDOS surged to 231% of volume, well above its 20-day avg of 16%
- **[medium] `options_skew_extreme`:** LDOS 25-delta skew steepened to the 98th percentile of its 1-year range: demand for downside protection is unusually strong.
- **[high] `short_volume_ratio_spike`:** Short selling pressure on LDOS surged to 264% of volume, well above its 20-day avg of 15%

### Active Narratives
- BofA Downgrades Leidos Holdings Amidst Healthcare Challenges *(sent=-0.7142857142857143)*
- Chip Stocks Rally Premarket, Cathie Wood Trims AMD Holding *(sent=0.5714285714285714)*
<!-- STAGE5_END -->
