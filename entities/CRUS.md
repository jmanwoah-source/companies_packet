---
ticker: CRUS
name: "Cirrus Logic, Inc."
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: 85.11
quant_composite_score: 92.55
market_cap: 5315798481.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 4.01
s5_sv_pct: 69.99
s5_dtc: 4.8
s5_pc_vol: 0.359
s5_em_5d_pct: 5.36
s5_div: 0.23
s5_wc_mat: 0.745
s5_updated: "2026-12-14"
tags:
- pillar/nextgen_compute
- etf/qtum
- etf/xsd
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/filing_risk
wiki_state_hash: 56f79215ec81784ae777fb52ebefb654ed0a5d68c9aea113a43b5eaa7fca80dd
---

# Cirrus Logic, Inc. (CRUS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 85.11 / 92.55 |
| Market Cap | $5.32B (Sweet Spot $2B-$80B: Yes) |
| Price | 106.61 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 1.071 / 0.000 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.4128 / 0.4922 / 0.839 |
| Primary 0.45d Spread / OI / DTE | 87.58% / 64 / 32 |
| 25d Skew Norm / 5d Delta | 0.0601 / -0.0638 |
| 25d Call Wing (Spread / OI) | 127.78% / 11.0 |
| 25d Put Wing (Spread / OI) | 88.37% / 16.0 |
| Risk Note |  | convexity_gate: spread 87.6%; OI 64 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-02 (days: 50, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-14)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** [[SWKS]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 4.01 | 69.99% | 4.8 | 0.359 | 5.36% | 0.2299 | 0.745 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $136.67 was 28% above CRUS's recorded price of $106.61 (3 analysts)
- **[medium] `price_sentiment_divergence`:** CRUS price down 2.6% with significantly lower volume (0 vs 755.71K average, 0.0x), weak move that may not be sustainable
- **[medium] `sentiment_price_divergence`:** CRUS sentiment reads bearish (-0.50) while the share price rose 1.2% on Dec 9

### SEC Item 1A Risk Diff (10-Q 2026-11-04, mat=0.745)
- [MODIFIED] second quarters of fiscal years 2027 and 2026, our ten largest end customers represented approximately 97 percent of our net sales. For the first six months of fiscal years 2027 and 2026, our ten larg
- [MODIFIED] We are subject to taxes in the U.S. and numerous foreign jurisdictions, including the United Kingdom (“U.K.”), where a number of our subsidiaries are organized. Due to economic and political condition
<!-- STAGE5_END -->
