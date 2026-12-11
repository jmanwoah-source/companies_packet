---
ticker: CRUS
name: "Cirrus Logic, Inc."
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: 84.77
quant_composite_score: 92.39
market_cap: 5584056579.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -4.01
s5_sv_pct: 65.38
s5_dtc: 4.8
s5_pc_vol: 0.603
s5_em_5d_pct: 5.71
s5_div: null
s5_wc_mat: null
s5_updated: "2026-12-11"
tags:
- pillar/nextgen_compute
- etf/qtum
- etf/xsd
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
wiki_state_hash: 88551951355897e44e43339db84db17723ce6f05d06a5e4a527812015d2db1f1
---

# Cirrus Logic, Inc. (CRUS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 84.77 / 92.39 |
| Market Cap | $5.58B (Sweet Spot $2B-$80B: Yes) |
| Price | 111.99 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 1.061 / 0.000 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.3832 / 0.4689 / 0.817 |
| Primary 0.45d Spread / OI / DTE | 93.33% / 64 / 35 |
| 25d Skew Norm / 5d Delta | -0.4739 / N/A |
| 25d Call Wing (Spread / OI) | 173.33% / 4.0 |
| 25d Put Wing (Spread / OI) | 121.43% / 7.0 |
| Risk Note |  | convexity_gate: spread 93.3%; OI 64 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-02 (days: 53, tag: CLEAN_WINDOW)
- Constituent ETFs: XSD (2.96%), QTUM (0.96%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-12-07 / CALL |
| Triage / Kill Risk / Score Adj | CAUTION / 43% / -5.0 |
| 10-K Corpus / Degraded | 14552 chars / No |
| Primary Risk | Margin compression risk: CFO admits gross margins will drop from recent highs due to 'severe component cost headwinds' and tight wafer pricing, contradicting bullish margin expansion thesis. |
| Tribunal Summary | Bull trap risk: Management acknowledges 'severe' margin pressure and wafer cost headwinds from RF providers. Gross margins expected to decline from 51-53% peak. While backlog is strong, margin compression threatens EPS growth for 30-60 DTE call holders. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-11)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[SWKS]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -4.01 | 65.38% | 4.8 | 0.6034 | 5.71% | None | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $136.67 was 32% above CRUS's recorded price of $103.02 (3 analysts)
- **[medium] `price_sentiment_divergence`:** CRUS price down 2.6% with significantly lower volume (0 vs 755.71K average, 0.0x), weak move that may not be sustainable
- **[medium] `sentiment_price_divergence`:** CRUS sentiment reads bearish (-0.50) while the share price rose 1.2% on Dec 9
<!-- STAGE5_END -->
