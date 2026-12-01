---
ticker: IONQ
name: "IonQ, Inc."
pillar: NEXTGEN_COMPUTE
tier: MIRAGE_SHORT
net_score: -83.26
quant_composite_score: 8.37
market_cap: 10798601110.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "TIGHT"
short_wing_warning: "OK"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 7.6
s5_sv_pct: 46.7
s5_dtc: 2.15
s5_pc_vol: 0.336
s5_em_5d_pct: 12.78
s5_div: 0.181
s5_wc_mat: 0.0
s5_updated: "2026-11-29"
tags:
- pillar/nextgen_compute
- etf/qtum
- etf/xsd
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/mirage_short
- gate/approved
- liquidity/tight
wiki_state_hash: 0632f70b5bc4da6a4a1445e0880a87eaf7064f8204382e7b4cacc2e920830b2e
---

# IonQ, Inc. (IONQ)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | MIRAGE_SHORT |
| Net Score / Quant Composite | -83.26 / 8.37 |
| Market Cap | $10.80B (Sweet Spot $2B-$80B: Yes) |
| Price | 24.97 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | TIGHT / OK |
| Bull / Bear Edge | 0.090 / 1.107 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.8531 / 1.3192 / 0.647 |
| Primary 0.45d Spread / OI / DTE | 8.00% / 7992 / 46 |
| 25d Skew Norm / 5d Delta | 0.0724 / N/A |
| 25d Call Wing (Spread / OI) | 14.63% / 12149.0 |
| 25d Put Wing (Spread / OI) | 12.54% / 3547.0 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: XSD (2.03%), QTUM (0.63%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-30 / PUT |
| Triage / Kill Risk / Score Adj | CAUTION / 65% / -8.0 |
| 10-K Corpus / Degraded | 8981 chars / No |
| Primary Risk | High AltmanZ (3.54) and explosive revenue growth (336% YoY) create severe bear-trap risk. Fortress balance sheet supports continued burn for growth, contradicting distress thesis. |
| Tribunal Summary | PUT thesis relies on distress, but IONQ shows fortress liquidity (Z=3.54) and hyper-growth (336% rev growth). High cash burn is strategic for scale, not distress. Risk of squeeze on momentum. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-11-29)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[INFQ]], [[QBTS]], [[QNT]], [[QUBT]], [[RGTI]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 7.6 | 46.7% | 2.15 | 0.3362 | 12.78% | 0.1806 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $54.28 sits 117% above current price $24.97 for IONQ (14 analysts)
- **[medium] `sentiment_anomaly`:** IONQ showing significant sentiment anomaly: 0.74 (2.1σ above its recent baseline)
- **[medium] `options_pc_ratio_extreme`:** IONQ put/call volume ratio fell to the 2nd percentile of its 1-year range (0.34): call activity is unusually dominant relative to this stock's own history.
<!-- STAGE5_END -->
