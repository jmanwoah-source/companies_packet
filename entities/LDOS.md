---
ticker: LDOS
name: "Leidos Holdings, Inc."
pillar: DEFENSE
tier: NEUTRAL
net_score: 70.76
quant_composite_score: 85.38
market_cap: 16960964850.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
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
wiki_state_hash: 39576b8bbffaf345705a394d3d945181bdc1d49666eb85ee1cd93d7c35bd6f39
---

# Leidos Holdings, Inc. (LDOS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 70.76 / 85.38 |
| Market Cap | $16.96B (Sweet Spot $2B-$80B: Yes) |
| Price | 139.03 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.855 / 0.105 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.3771 / 0.3581 / 1.053 |
| Primary 0.45d Spread / OI / DTE | 31.25% / 65 / 59 |
| 25d Skew Norm / 5d Delta | 0.0528 / -0.0327 |
| 25d Call Wing (Spread / OI) | 8.00% / 45.0 |
| 25d Put Wing (Spread / OI) | 44.44% / 64.0 |
| Risk Note |  | convexity_gate: spread 31.2%; OI 65 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-16 (days: 56, tag: CLEAN_WINDOW)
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
