---
ticker: ONDS
name: "Ondas Holdings Inc."
pillar: PHYSICAL_AI_ROBOTICS
tier: NEUTRAL
net_score: -3.97
quant_composite_score: 48.01
market_cap: 2424912200.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_PHYSICAL_AI_ROBOTICS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -11.28
s5_sv_pct: 43.39
s5_dtc: 5.04
s5_pc_vol: 0.398
s5_em_5d_pct: 10.38
s5_div: 0.091
s5_wc_mat: 0.0
s5_updated: "2026-12-03"
tags:
- pillar/physical_ai_robotics
- etf/jedi
- etf/robo
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/sympathy_lag
wiki_state_hash: e29ff194aaa307bd4d9b1df96e72a7fec64c1864f17e91b1765057d17a97326f
---

# Ondas Holdings Inc. (ONDS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_PHYSICAL_AI_ROBOTICS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -3.97 / 48.01 |
| Market Cap | $2.42B (Sweet Spot $2B-$80B: Yes) |
| Price | 4.10 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.605 / 0.639 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.7441 / 1.2680 / 0.587 |
| Primary 0.45d Spread / OI / DTE | 73.33% / 0 / 50 |
| 25d Skew Norm / 5d Delta | -0.0097 / -0.0878 |
| 25d Call Wing (Spread / OI) | 165.71% / 0.0 |
| 25d Put Wing (Spread / OI) | 136.00% / 0.0 |
| Risk Note |  | convexity_gate: spread 73.3%; OI 0 < 100 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: JEDI (7.50%), ROBO (0.95%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-04T01:29Z / NONE |
| Triage / Kill Risk / Score Adj | N/A / 95% / N/A |
| 10-K Corpus / Degraded | 14000 chars / No |
| Primary Risk | The company is executing a dilution spiral with 232.36% YoY share count growth to fund an accumulated deficit of $368.4M, while gross margins are eroding (QoQ -606 bps) and operating expenses (G&A +159%) are outpacing revenue growth, creating a structural inability to achieve sustainable profitabili |
| Tribunal Summary | Ondas is a classic dilution trap where the equity base has exploded by over 230% YoY to fund a business that remains deeply unprofitable with a $368M accumulated deficit. While revenue grew 605% due to acquisitions, the quality of this growth is poor: gross margins are declining quarter-over-quarter, and G&A expenses have surged 159% to $44.5M, indicating severe operational inefficiency and integration costs. The company is burning cash (negative FCF yield) and relying on continuous equity issuance to survive, which guarantees permanent shareholder dilution. With no evidence of a path to posit |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-03)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[AVAV]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -11.28 | 43.39% | 5.04 | 0.398 | 10.38% | 0.0906 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[AVAV]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $16.68 sat 282% above ONDS's price of $4.36 when this signal was computed (10 analysts)
- **[medium] `price_sentiment_divergence`:** ONDS price up 5.1% with significantly lower volume (16.57M vs 45.03M average, 0.4x), weak move that may not be sustainable
- **[medium] `volume_drop_anomaly`:** ONDS shows unusual volume drop: 16.57M vs 45.03M average (0.4x normal), indicating decreased interest or consolidation phase
<!-- STAGE5_END -->
