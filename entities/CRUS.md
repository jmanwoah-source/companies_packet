---
ticker: CRUS
name: "Cirrus Logic, Inc."
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: 87.35
quant_composite_score: 93.68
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
s5_d30: -14.45
s5_sv_pct: 65.22
s5_dtc: 4.26
s5_pc_vol: 0.207
s5_em_5d_pct: 5.43
s5_div: null
s5_wc_mat: null
s5_updated: "2026-12-08"
tags:
- pillar/nextgen_compute
- etf/qtum
- etf/xsd
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/retail_crowded
wiki_state_hash: c1ef309032f9515d622fb31972d5b0bb5d3d9d67c3e63a093212bb7f3630f1f4
---

# Cirrus Logic, Inc. (CRUS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 87.35 / 93.68 |
| Market Cap | $5.58B (Sweet Spot $2B-$80B: Yes) |
| Price | 111.99 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 1.145 / 0.000 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.4114 / 0.4999 / 0.823 |
| Primary 0.45d Spread / OI / DTE | 102.86% / 2 / 38 |
| 25d Skew Norm / 5d Delta | -0.0455 / -0.0897 |
| 25d Call Wing (Spread / OI) | 136.36% / 8.0 |
| 25d Put Wing (Spread / OI) | 193.85% / 1.0 |
| Risk Note |  | convexity_gate: spread 102.9%; OI 2 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-02 (days: 56, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-08)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[SWKS]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -14.45 | 65.22% | 4.26 | 0.2073 | 5.43% | None | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $136.67 was 29% above CRUS's recorded price of $105.44 (3 analysts)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on CRUS surged to 473% of volume, well above its 20-day avg of 21%
- **[medium] `sentiment_price_divergence`:** CRUS sentiment reads bearish (-0.60) while the share price rose 0.8% on Dec 7
<!-- STAGE5_END -->
