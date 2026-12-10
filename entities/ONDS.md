---
ticker: ONDS
name: "Ondas Holdings Inc."
pillar: PHYSICAL_AI_ROBOTICS
tier: NEUTRAL
net_score: 13.83
quant_composite_score: 56.91
market_cap: 2566858280.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "OK"
pillar_hub: "[[HUB_PHYSICAL_AI_ROBOTICS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -7.96
s5_sv_pct: 39.88
s5_dtc: 5.59
s5_pc_vol: 0.259
s5_em_5d_pct: 11.41
s5_div: -0.028
s5_wc_mat: 0.0
s5_updated: "2026-12-10"
tags:
- pillar/physical_ai_robotics
- etf/jedi
- etf/robo
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
wiki_state_hash: ca5b9dfbcdc11f0691ef0593daf22f86512476245d46dfb063bb81db79eef5d9
---

# Ondas Holdings Inc. (ONDS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_PHYSICAL_AI_ROBOTICS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 13.83 / 56.91 |
| Market Cap | $2.57B (Sweet Spot $2B-$80B: Yes) |
| Price | 4.34 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / OK |
| Bull / Bear Edge | 0.515 / 0.397 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.7990 / 0.8279 / 0.965 |
| Primary 0.45d Spread / OI / DTE | 49.06% / 4636 / 36 |
| 25d Skew Norm / 5d Delta | 0.0347 / N/A |
| 25d Call Wing (Spread / OI) | 5.41% / 22440.0 |
| 25d Put Wing (Spread / OI) | 5.13% / 3168.0 |
| Risk Note |  | convexity_gate: spread 49.1% |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: JEDI (7.40%), ROBO (0.99%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-04T01:29Z / NONE |
| Triage / Kill Risk / Score Adj | N/A / 95% / N/A |
| 10-K Corpus / Degraded | 14000 chars / No |
| Primary Risk | The company is executing a dilution spiral with 232.36% YoY share count growth to fund an accumulated deficit of $368.4M, while gross margins are eroding (QoQ -606 bps) and operating expenses (G&A +159%) are outpacing revenue growth, creating a structural inability to achieve sustainable profitabili |
| Tribunal Summary | Ondas is a classic dilution trap where the equity base has exploded by over 230% YoY to fund a business that remains deeply unprofitable with a $368M accumulated deficit. While revenue grew 605% due to acquisitions, the quality of this growth is poor: gross margins are declining quarter-over-quarter, and G&A expenses have surged 159% to $44.5M, indicating severe operational inefficiency and integration costs. The company is burning cash (negative FCF yield) and relying on continuous equity issuance to survive, which guarantees permanent shareholder dilution. With no evidence of a path to posit |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-10)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[AVAV]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -7.96 | 39.88% | 5.59 | 0.2594 | 11.41% | -0.0278 | 0.0 |

### PRO Anomalies
- **[medium] `sentiment_price_divergence`:** ONDS sentiment reads bullish (0.58) while the share price fell 0.6% on Dec 9
- **[medium] `analyst_target_divergence`:** Analyst mean target $16.68 was 304% above ONDS's recorded price of $4.12 (10 analysts)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on ONDS surged to 90% of volume, well above its 20-day avg of 23%
<!-- STAGE5_END -->
