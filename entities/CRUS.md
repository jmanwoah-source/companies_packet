---
ticker: CRUS
name: "Cirrus Logic, Inc."
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: 82.62
quant_composite_score: 91.31
market_cap: 5315798481.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 26.52
s5_sv_pct: 65.44
s5_dtc: 4.8
s5_pc_vol: 0.111
s5_em_5d_pct: 5.43
s5_div: -0.063
s5_wc_mat: 0.745
s5_updated: "2026-12-16"
tags:
- pillar/nextgen_compute
- etf/qtum
- etf/xsd
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
- signal/retail_crowded
- signal/filing_risk
wiki_state_hash: 0b413af445795fa9dbbcfa32c27a47576bea0be06739f0f00aa4ac7848a77085
---

# Cirrus Logic, Inc. (CRUS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 82.62 / 91.31 |
| Market Cap | $5.32B (Sweet Spot $2B-$80B: Yes) |
| Price | 106.61 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 1.106 / 0.106 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.3641 / 0.4813 / 0.756 |
| Primary 0.45d Spread / OI / DTE | 89.16% / 64 / 30 |
| 25d Skew Norm / 5d Delta | 0.1552 / 0.6291 |
| 25d Call Wing (Spread / OI) | 191.84% / 46.0 |
| 25d Put Wing (Spread / OI) | 137.14% / 16.0 |
| Risk Note |  | convexity_gate: spread 89.2%; OI 64 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-02 (days: 48, tag: CLEAN_WINDOW)
- Constituent ETFs: XSD (2.98%), QTUM (0.93%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-12-07 / CALL |
| Triage / Kill Risk / Score Adj | CAUTION / 43% / -5.0 |
| 10-K Corpus / Degraded | 14552 chars / No |
| Primary Risk | Margin compression risk: CFO admits gross margins will drop from recent highs due to 'severe component cost headwinds' and tight wafer pricing, contradicting bullish margin expansion thesis. |
| Tribunal Summary | Bull trap risk: Management acknowledges 'severe' margin pressure and wafer cost headwinds from RF providers. Gross margins expected to decline from 51-53% peak. While backlog is strong, margin compression threatens EPS growth for 30-60 DTE call holders. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-16)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]] | [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** [[SWKS]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 26.52 | 65.44% | 4.8 | 0.1111 | 5.43% | -0.0628 | 0.745 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $136.67 was 29% above CRUS's recorded price of $105.21 (3 analysts)
- **[medium] `sentiment_price_divergence`:** CRUS sentiment reads bullish (0.89) while the share price fell 1.1% on Dec 15
- **[medium] `price_sentiment_divergence`:** CRUS price down 2.6% with significantly lower volume (0 vs 755.71K average, 0.0x), weak move that may not be sustainable

### SEC Item 1A Risk Diff (10-Q 2026-11-04, mat=0.745)
- [MODIFIED] second quarters of fiscal years 2027 and 2026, our ten largest end customers represented approximately 97 percent of our net sales. For the first six months of fiscal years 2027 and 2026, our ten larg
- [MODIFIED] We are subject to taxes in the U.S. and numerous foreign jurisdictions, including the United Kingdom (“U.K.”), where a number of our subsidiaries are organized. Due to economic and political condition
<!-- STAGE5_END -->
