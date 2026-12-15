---
ticker: ONDS
name: "Ondas Holdings Inc."
pillar: PHYSICAL_AI_ROBOTICS
tier: NEUTRAL
net_score: 19.81
quant_composite_score: 59.91
market_cap: 2365768000.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "TIGHT"
short_wing_warning: "OK"
pillar_hub: "[[HUB_PHYSICAL_AI_ROBOTICS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 22.08
s5_sv_pct: 53.5
s5_dtc: 5.59
s5_pc_vol: 0.3
s5_em_5d_pct: 12.3
s5_div: -0.003
s5_wc_mat: 0.0
s5_updated: "2026-12-15"
tags:
- pillar/physical_ai_robotics
- etf/jedi
- etf/robo
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/approved
- liquidity/tight
- action/veto_squeeze
- signal/squeeze_veto
- signal/sympathy_lag
wiki_state_hash: d15e2b80a0a49baff6abafe0386e773207a365f425b308be476414c96dedd376
---

# Ondas Holdings Inc. (ONDS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_PHYSICAL_AI_ROBOTICS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 19.81 / 59.91 |
| Market Cap | $2.37B (Sweet Spot $2B-$80B: Yes) |
| Price | 4.00 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | TIGHT / OK |
| Bull / Bear Edge | 0.550 / 0.379 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.8745 / 0.8142 / 1.074 |
| Primary 0.45d Spread / OI / DTE | 4.26% / 3604 / 31 |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | 16.67% / 5350.0 |
| 25d Put Wing (Spread / OI) | N/A / N/A |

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
## Stage 5: Live Signal Telemetry (2026-12-15)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]] | [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[AVAV]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 22.08 | 53.5% | 5.59 | 0.3002 | 12.3% | -0.0033 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[AVAV]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $16.68 was 348% above ONDS's recorded price of $3.72 (10 analysts)
- **[medium] `mention_anomaly`:** ONDS experiencing significant mention volume spike: 34 mentions (2.2σ above its recent baseline)
- **[medium] `price_sentiment_divergence`:** ONDS price down 7.0% with significantly lower volume (0 vs 34.79M average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
