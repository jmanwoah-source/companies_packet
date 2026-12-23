---
ticker: CRUS
name: "Cirrus Logic, Inc."
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: 80.09
quant_composite_score: 90.05
market_cap: 5520731712.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -4.01
s5_sv_pct: 58.0
s5_dtc: 4.8
s5_pc_vol: 0.926
s5_em_5d_pct: 4.68
s5_div: null
s5_wc_mat: 0.745
s5_updated: "2026-12-23"
tags:
- pillar/nextgen_compute
- etf/qtum
- etf/xsd
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/filing_risk
wiki_state_hash: 990902fc21e6b6763867d1fc75a62d9c65f8f22207decb7121a51c2f1a039f05
---

# Cirrus Logic, Inc. (CRUS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 80.09 / 90.05 |
| Market Cap | $5.52B (Sweet Spot $2B-$80B: Yes) |
| Price | 110.72 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.936 / 0.000 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.4186 / 0.4367 / 0.959 |
| Primary 0.45d Spread / OI / DTE | 71.84% / 2 / 58 |
| 25d Skew Norm / 5d Delta | -0.0074 / N/A |
| 25d Call Wing (Spread / OI) | 175.31% / 0.0 |
| 25d Put Wing (Spread / OI) | 74.29% / 0.0 |
| Risk Note |  | convexity_gate: spread 71.8%; OI 2 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-02 (days: 41, tag: CLEAN_WINDOW)
- Constituent ETFs: XSD (2.78%), QTUM (0.94%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-12-07 / CALL |
| Triage / Kill Risk / Score Adj | CAUTION / 43% / -5.0 |
| 10-K Corpus / Degraded | 14552 chars / No |
| Primary Risk | Margin compression risk: CFO admits gross margins will drop from recent highs due to 'severe component cost headwinds' and tight wafer pricing, contradicting bullish margin expansion thesis. |
| Tribunal Summary | Bull trap risk: Management acknowledges 'severe' margin pressure and wafer cost headwinds from RF providers. Gross margins expected to decline from 51-53% peak. While backlog is strong, margin compression threatens EPS growth for 30-60 DTE call holders. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-23)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** [[SWKS]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -4.01 | 58.0% | 4.8 | 0.9259 | 4.68% | None | 0.745 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $136.67 was 25% above CRUS's recorded price of $108.66 (3 analysts)
- **[medium] `price_sentiment_divergence`:** CRUS price down 2.4% with lower than average volume (368.96K vs 688.19K average, 0.5x), weak move that may not be sustainable
- **[medium] `sentiment_price_divergence`:** CRUS sentiment reads bearish (-1.00) while the share price rose 0.6% on Dec 21

### SEC Item 1A Risk Diff (10-Q 2026-11-04, mat=0.745)
- [MODIFIED] second quarters of fiscal years 2027 and 2026, our ten largest end customers represented approximately 97 percent of our net sales. For the first six months of fiscal years 2027 and 2026, our ten larg
- [MODIFIED] We are subject to taxes in the U.S. and numerous foreign jurisdictions, including the United Kingdom (“U.K.”), where a number of our subsidiaries are organized. Due to economic and political condition
<!-- STAGE5_END -->
