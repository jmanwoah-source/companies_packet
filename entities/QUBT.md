---
ticker: QUBT
name: "Quantum Computing, Inc."
pillar: NEXTGEN_COMPUTE
tier: EMERGING_EDGE
net_score: 74.57
quant_composite_score: 87.28
market_cap: 1096080391.0
execution_sweet_spot: false
options_gate: "NOTE_CONVEXITY"
conv_flag: "NO_DATA"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "UNKNOWN"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 5.22
s5_sv_pct: 58.06
s5_dtc: 7.8
s5_pc_vol: 0.129
s5_em_5d_pct: 10.1
s5_div: 0.256
s5_wc_mat: null
s5_updated: "2026-12-02"
tags:
- pillar/nextgen_compute
- etf/qtum
- mcap/small
- tier/emerging_edge
- gate/note_convexity
- action/veto_squeeze
- signal/squeeze_veto
- signal/sympathy_lag
wiki_state_hash: 27c08efe5ab409dd66282c925295ae84f616958dedfdf2942b9b6f0c04bf9e7d
---

# Quantum Computing, Inc. (QUBT)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | EMERGING_EDGE |
| Net Score / Quant Composite | 74.57 / 87.28 |
| Market Cap | $1.10B (Sweet Spot $2B-$80B: No) |
| Price | 4.83 |
| Options Gate / Structure | NOTE_CONVEXITY / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / UNKNOWN |
| Bull / Bear Edge | 0.863 / 0.044 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / NO_DATA |
| IV 45d / RV 20d / Vol Ratio | N/A / N/A / N/A |
| Primary 0.45d Spread / OI / DTE | N/A / N/A / N/A |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | N/A / N/A |
| 25d Put Wing (Spread / OI) | N/A / N/A |
| Risk Note |  | convexity_gate: empty option chain |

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
## Stage 5: Live Signal Telemetry (2026-12-02)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]] | [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[INFQ]], [[IONQ]], [[QBTS]], [[QNT]], [[RGTI]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 5.22 | 58.06% | 7.8 | 0.1293 | 10.1% | 0.256 | None |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[INFQ]], [[IONQ]], [[QBTS]], [[QNT]], [[RGTI]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $18.00 sits 237% above current price $5.33 for QUBT (6 analysts)
- **[medium] `sentiment_price_divergence`:** QUBT sentiment reads bearish (-1.00) while the share price rose 5.0% on Nov 30
- **[medium] `sentiment_anomaly`:** QUBT showing significant sentiment anomaly: 1.00 (2.3σ above its recent baseline)
<!-- STAGE5_END -->
