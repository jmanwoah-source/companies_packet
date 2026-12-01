---
ticker: QUBT
name: "Quantum Computing, Inc."
pillar: NEXTGEN_COMPUTE
tier: GOLDEN
net_score: 82.05
quant_composite_score: 91.03
market_cap: 1096080391.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 5.23
s5_sv_pct: 58.25
s5_dtc: 7.8
s5_pc_vol: 0.134
s5_em_5d_pct: 13.13
s5_div: 0.264
s5_wc_mat: null
s5_updated: "2026-12-01"
tags:
- pillar/nextgen_compute
- etf/qtum
- mcap/small
- tier/golden
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
- signal/sympathy_lag
wiki_state_hash: a22132366107850b9f531191bc0b299c488e9352e1018836d38ada19df8e35f7
---

# Quantum Computing, Inc. (QUBT)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | GOLDEN |
| Net Score / Quant Composite | 82.05 / 91.03 |
| Market Cap | $1.10B (Sweet Spot $2B-$80B: No) |
| Price | 4.83 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 1.035 / 0.050 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.7580 / 1.0625 / 0.713 |
| Primary 0.45d Spread / OI / DTE | 18.18% / 2739 / 45 |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | 57.14% / 8183.0 |
| 25d Put Wing (Spread / OI) | N/A / N/A |
| Risk Note |  | convexity_gate: spread 18.2% |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: QTUM (0.73%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-28 / CALL |
| Triage / Kill Risk / Score Adj | PASS / 35% / -5.0 |
| 10-K Corpus / Degraded | 5347 chars / No |
| Primary Risk | Piotroski F=2/9 indicates weak fundamentals/operations. Litigation history suggests governance/execution risks, though balance sheet is strong. |
| Tribunal Summary | Strong balance sheet (AltmanZ 14.19) and oversold technicals (MFI 26.7) support the call thesis. However, critically weak fundamentals (Piotroski F=2/9) and ongoing legal disputes with BV Advisory create execution risk. No customer concentration data available to verify revenue stability. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-01)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]] | [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[INFQ]], [[IONQ]], [[QBTS]], [[QNT]], [[RGTI]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 5.23 | 58.25% | 7.8 | 0.1338 | 13.13% | 0.2635 | None |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[INFQ]], [[RGTI]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $18.00 sits 255% above current price $5.07 for QUBT (6 analysts)
- **[medium] `sentiment_anomaly`:** QUBT showing significant sentiment anomaly: 1.00 (2.3σ above its recent baseline)
- **[medium] `price_sentiment_divergence`:** QUBT price up 5.2% with lower than average volume (5.08M vs 7.95M average, 0.6x), weak move that may not be sustainable
<!-- STAGE5_END -->
