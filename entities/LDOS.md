---
ticker: LDOS
name: "Leidos Holdings, Inc."
pillar: DEFENSE
tier: NEUTRAL
net_score: 62.87
quant_composite_score: 81.43
market_cap: 17272052100.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -3.04
s5_sv_pct: 62.23
s5_dtc: 4.0
s5_pc_vol: 0.269
s5_em_5d_pct: 4.81
s5_div: -0.088
s5_wc_mat: 0.0
s5_updated: "2026-12-18"
tags:
- pillar/defense
- etf/jedi
- etf/shld
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: c4a7d177d555cb517ee5ade4791910ce2f5b5521672b57ad11fde7fbc36a86d6
---

# Leidos Holdings, Inc. (LDOS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 62.87 / 81.43 |
| Market Cap | $17.27B (Sweet Spot $2B-$80B: Yes) |
| Price | 141.58 |
| Options Gate / Structure | NOTE_LOW_LIQ / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.766 / 0.138 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.3250 / 0.3602 / 0.902 |
| Primary 0.45d Spread / OI / DTE | 23.66% / 196 / 28 |
| 25d Skew Norm / 5d Delta | -0.0877 / -0.2564 |
| 25d Call Wing (Spread / OI) | 30.51% / 273.0 |
| 25d Put Wing (Spread / OI) | 116.67% / 50.0 |
| Risk Note |  | convexity_gate: spread 23.7% |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-16 (days: 60, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-18)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[CACI]], [[LHX]], [[PSN]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -3.04 | 62.23% | 4.0 | 0.269 | 4.81% | -0.0881 | 0.0 |

### PRO Anomalies
- **[medium] `mentions_3std_deviation`:** LDOS Mentions is significantly above, 3.0 standard deviations above baseline (current: 27.00, baseline: 9.07)
- **[medium] `sentiment_price_divergence`:** LDOS sentiment reads bullish (0.67) while the share price fell 1.1% on Dec 16
- **[medium] `mention_anomaly`:** LDOS experiencing significant mention volume spike: 27 mentions (2.6σ above its recent baseline)

### Active Narratives
- BofA Downgrades Leidos Holdings Amidst Healthcare Challenges *(sent=-0.7142857142857143)*
- Chip Stocks Rally Premarket, Cathie Wood Trims AMD Holding *(sent=0.5714285714285714)*
<!-- STAGE5_END -->
