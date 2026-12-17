---
ticker: ONDS
name: "Ondas Holdings Inc."
pillar: PHYSICAL_AI_ROBOTICS
tier: NEUTRAL
net_score: 12.0
quant_composite_score: 56.0
market_cap: 2365768000.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_PHYSICAL_AI_ROBOTICS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -25.27
s5_sv_pct: 57.65
s5_dtc: 5.59
s5_pc_vol: 0.452
s5_em_5d_pct: 11.2
s5_div: 0.041
s5_wc_mat: 0.0
s5_updated: "2026-12-17"
tags:
- pillar/physical_ai_robotics
- etf/jedi
- etf/robo
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
wiki_state_hash: f411535024205fcdedfa2511fbe8fa27327d44f1d58c5bdce8c81c122d87bfdb
---

# Ondas Holdings Inc. (ONDS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_PHYSICAL_AI_ROBOTICS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 12.00 / 56.00 |
| Market Cap | $2.37B (Sweet Spot $2B-$80B: Yes) |
| Price | 4.00 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.503 / 0.400 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.7184 / 0.7414 / 0.969 |
| Primary 0.45d Spread / OI / DTE | 68.85% / 143 / 43 |
| 25d Skew Norm / 5d Delta | -0.1146 / N/A |
| 25d Call Wing (Spread / OI) | 70.97% / 74.0 |
| 25d Put Wing (Spread / OI) | 169.23% / 142.0 |
| Risk Note |  | convexity_gate: spread 68.9% |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: JEDI (7.20%), ROBO (0.97%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-04T01:29Z / NONE |
| Triage / Kill Risk / Score Adj | N/A / 95% / N/A |
| 10-K Corpus / Degraded | 14000 chars / No |
| Primary Risk | The company is executing a dilution spiral with 232.36% YoY share count growth to fund an accumulated deficit of $368.4M, while gross margins are eroding (QoQ -606 bps) and operating expenses (G&A +159%) are outpacing revenue growth, creating a structural inability to achieve sustainable profitabili |
| Tribunal Summary | Ondas is a classic dilution trap where the equity base has exploded by over 230% YoY to fund a business that remains deeply unprofitable with a $368M accumulated deficit. While revenue grew 605% due to acquisitions, the quality of this growth is poor: gross margins are declining quarter-over-quarter, and G&A expenses have surged 159% to $44.5M, indicating severe operational inefficiency and integration costs. The company is burning cash (negative FCF yield) and relying on continuous equity issuance to survive, which guarantees permanent shareholder dilution. With no evidence of a path to posit |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-17)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[AVAV]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -25.27 | 57.65% | 5.59 | 0.4521 | 11.2% | 0.0414 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $16.68 was 347% above ONDS's recorded price of $3.73 (10 analysts)
- **[medium] `price_sentiment_divergence`:** ONDS price up 2.8% with significantly lower volume (0 vs 32.76M average, 0.0x), weak move that may not be sustainable
- **[medium] `price_sentiment_divergence`:** ONDS price down 2.4% with significantly lower volume (0 vs 33.79M average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
