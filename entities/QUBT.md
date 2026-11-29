---
ticker: QUBT
name: "Quantum Computing, Inc."
pillar: NEXTGEN_COMPUTE
tier: EMERGING_EDGE
net_score: 75.12
quant_composite_score: 87.56
market_cap: 1096080391.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 4.01
s5_sv_pct: 68.09
s5_dtc: 7.8
s5_pc_vol: 0.267
s5_em_5d_pct: 11.82
s5_div: 0.104
s5_wc_mat: null
s5_updated: "2026-11-29"
tags:
- pillar/nextgen_compute
- etf/qtum
- mcap/small
- tier/emerging_edge
- gate/note_low_liq
- signal/sympathy_lag
wiki_state_hash: 7ee334f9b4584357f9509833467ad46220266b04117f6ba9bbee9ebd47f7546b
---

# Quantum Computing, Inc. (QUBT)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | EMERGING_EDGE |
| Net Score / Quant Composite | 75.12 / 87.56 |
| Market Cap | $1.10B (Sweet Spot $2B-$80B: No) |
| Price | 4.83 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.880 / 0.050 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.7373 / 1.0132 / 0.728 |
| Primary 0.45d Spread / OI / DTE | 20.83% / 2410 / 48 |
| 25d Skew Norm / 5d Delta | 0.0835 / N/A |
| 25d Call Wing (Spread / OI) | 26.09% / 2796.0 |
| 25d Put Wing (Spread / OI) | 18.18% / 914.0 |
| Risk Note |  | convexity_gate: spread 20.8% |

## Catalyst & Constituent ETFs

- Earnings: 2026-11-09 (days: -19, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-11-29)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[INFQ]], [[IONQ]], [[QBTS]], [[QNT]], [[RGTI]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 4.01 | 68.09% | 7.8 | 0.2672 | 11.82% | 0.1043 | None |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[QBTS]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $18.00 sits 272% above current price $4.83 for QUBT (6 analysts)
- **[medium] `price_sentiment_divergence`:** QUBT price up 5.2% with lower than average volume (5.08M vs 7.95M average, 0.6x), weak move that may not be sustainable
- **[high] `company_kpi_trend`:** QUBT: Gross Profit (Loss) up 239.7% year over year, Q3 2025 to Q3 2026 (favorable)
<!-- STAGE5_END -->
