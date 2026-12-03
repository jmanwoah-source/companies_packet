---
ticker: QUBT
name: "Quantum Computing, Inc."
pillar: NEXTGEN_COMPUTE
tier: EMERGING_EDGE
net_score: 75.84
quant_composite_score: 87.92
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
s5_d30: 4.12
s5_sv_pct: 56.13
s5_dtc: 7.8
s5_pc_vol: 0.142
s5_em_5d_pct: 19.65
s5_div: 0.234
s5_wc_mat: null
s5_updated: "2026-12-03"
tags:
- pillar/nextgen_compute
- etf/qtum
- mcap/small
- tier/emerging_edge
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
- signal/sympathy_lag
wiki_state_hash: df40c3b236eb05dd3eed0188da3ca95d41e00e790a9f7cf913532386ae9d22a5
---

# Quantum Computing, Inc. (QUBT)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | EMERGING_EDGE |
| Net Score / Quant Composite | 75.84 / 87.92 |
| Market Cap | $1.10B (Sweet Spot $2B-$80B: No) |
| Price | 4.83 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 1.003 / 0.159 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.8773 / 1.0835 / 0.810 |
| Primary 0.45d Spread / OI / DTE | 146.15% / 0 / 50 |
| 25d Skew Norm / 5d Delta | 0.9291 / 0.8456 |
| 25d Call Wing (Spread / OI) | 193.85% / 0.0 |
| 25d Put Wing (Spread / OI) | 198.46% / 0.0 |
| Risk Note |  | convexity_gate: spread 146.2%; OI 0 < 100 |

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
## Stage 5: Live Signal Telemetry (2026-12-03)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]] | [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[INFQ]], [[IONQ]], [[QBTS]], [[QNT]], [[RGTI]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 4.12 | 56.13% | 7.8 | 0.1424 | 19.65% | 0.2342 | None |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[IONQ]], [[QBTS]], [[RGTI]]

### PRO Anomalies
- **[medium] `volume_spike_anomaly`:** QUBT shows unusual volume spike: 19.90M vs 8.46M average (2.4x normal), indicating increased interest or potential news catalyst
- **[medium] `analyst_target_divergence`:** Analyst mean target $18.00 sat 224% above QUBT's price of $5.55 when this signal was computed (6 analysts)
- **[medium] `sentiment_price_divergence`:** QUBT sentiment reads bearish (-1.00) while the share price rose 5.0% on Nov 30
<!-- STAGE5_END -->
