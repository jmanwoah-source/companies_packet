---
ticker: LDOS
name: "Leidos Holdings, Inc."
pillar: DEFENSE
tier: NEUTRAL
net_score: 68.22
quant_composite_score: 84.11
market_cap: 17272052100.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -18.15
s5_sv_pct: 48.79
s5_dtc: 4.0
s5_pc_vol: 0.318
s5_em_5d_pct: 4.81
s5_div: -0.079
s5_wc_mat: 0.0
s5_updated: "2026-12-17"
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
wiki_state_hash: 733e4df485ce178ed80f7e2c190f0074e95fdfd96b999224bed6754b84016b24
---

# Leidos Holdings, Inc. (LDOS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 68.22 / 84.11 |
| Market Cap | $17.27B (Sweet Spot $2B-$80B: Yes) |
| Price | 141.58 |
| Options Gate / Structure | NOTE_LOW_LIQ / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.868 / 0.159 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.3309 / 0.3687 / 0.897 |
| Primary 0.45d Spread / OI / DTE | 24.00% / 72 / 29 |
| 25d Skew Norm / 5d Delta | 0.0855 / -0.0226 |
| 25d Call Wing (Spread / OI) | 47.62% / 40.0 |
| 25d Put Wing (Spread / OI) | 87.50% / 58.0 |
| Risk Note |  | convexity_gate: spread 24.0%; OI 72 < 100 |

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
## Stage 5: Live Signal Telemetry (2026-12-17)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[CACI]], [[LHX]], [[PSN]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -18.15 | 48.79% | 4.0 | 0.3179 | 4.81% | -0.0785 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[LHX]], [[PSN]]

### PRO Anomalies
- **[medium] `mentions_3std_deviation`:** LDOS Mentions is significantly above, 3.0 standard deviations above baseline (current: 27.00, baseline: 9.07)
- **[medium] `sentiment_price_divergence`:** LDOS sentiment reads bullish (0.65) while the share price fell 1.1% on Dec 16
- **[medium] `mention_anomaly`:** LDOS experiencing significant mention volume spike: 26 mentions (2.5σ above its recent baseline)

### Active Narratives
- BofA Downgrades Leidos Holdings Amidst Healthcare Challenges *(sent=-0.7142857142857143)*
- Chip Stocks Rally Premarket, Cathie Wood Trims AMD Holding *(sent=0.5714285714285714)*
<!-- STAGE5_END -->
