---
ticker: ONDS
name: "Ondas Holdings Inc."
pillar: PHYSICAL_AI_ROBOTICS
tier: NEUTRAL
net_score: 28.92
quant_composite_score: 64.46
market_cap: 2365768000.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "OK"
pillar_hub: "[[HUB_PHYSICAL_AI_ROBOTICS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 27.93
s5_sv_pct: 43.6
s5_dtc: 5.59
s5_pc_vol: 0.373
s5_em_5d_pct: 11.89
s5_div: -0.079
s5_wc_mat: 0.0
s5_updated: "2026-12-16"
tags:
- pillar/physical_ai_robotics
- etf/jedi
- etf/robo
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
wiki_state_hash: 0bbf038d91c1ae287e6957d84a056a7591436ac949376eb77e4a0c7187542041
---

# Ondas Holdings Inc. (ONDS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_PHYSICAL_AI_ROBOTICS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 28.92 / 64.46 |
| Market Cap | $2.37B (Sweet Spot $2B-$80B: Yes) |
| Price | 4.00 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / OK |
| Bull / Bear Edge | 0.615 / 0.362 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.7928 / 0.7603 / 1.043 |
| Primary 0.45d Spread / OI / DTE | 38.30% / 3979 / 30 |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | 7.41% / 5675.0 |
| 25d Put Wing (Spread / OI) | N/A / N/A |
| Risk Note |  | convexity_gate: spread 38.3% |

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
## Stage 5: Live Signal Telemetry (2026-12-16)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[AVAV]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 27.93 | 43.6% | 5.59 | 0.3731 | 11.89% | -0.0793 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $16.68 was 359% above ONDS's recorded price of $3.63 (10 analysts)
- **[medium] `price_sentiment_divergence`:** ONDS price down 2.4% with significantly lower volume (0 vs 33.79M average, 0.0x), weak move that may not be sustainable
- **[medium] `mention_anomaly`:** ONDS experiencing significant mention volume spike: 35 mentions (2.3σ above its recent baseline)
<!-- STAGE5_END -->
