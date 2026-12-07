---
ticker: CRUS
name: "Cirrus Logic, Inc."
pillar: NEXTGEN_COMPUTE
tier: EMERGING_EDGE
net_score: 94.36
quant_composite_score: 97.18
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
s5_d30: -9.54
s5_sv_pct: 60.96
s5_dtc: 4.26
s5_pc_vol: 6.696
s5_em_5d_pct: 5.36
s5_div: null
s5_wc_mat: null
s5_updated: "2026-12-07"
tags:
- pillar/nextgen_compute
- etf/qtum
- etf/xsd
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/emerging_edge
- gate/note_low_liq
- signal/sympathy_lag
wiki_state_hash: 36c270205a3074357d403c43ceab410a84101f0b395c440e29451e161ab759fe
---

# Cirrus Logic, Inc. (CRUS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | EMERGING_EDGE |
| Net Score / Quant Composite | 94.36 / 97.18 |
| Market Cap | $5.58B (Sweet Spot $2B-$80B: Yes) |
| Price | 111.99 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 1.504 / 0.000 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.4160 / 0.4999 / 0.832 |
| Primary 0.45d Spread / OI / DTE | 86.42% / 2 / 39 |
| 25d Skew Norm / 5d Delta | -0.0553 / -0.0995 |
| 25d Call Wing (Spread / OI) | 121.65% / 8.0 |
| 25d Put Wing (Spread / OI) | 125.93% / 5.0 |
| Risk Note |  | convexity_gate: spread 86.4%; OI 2 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-02 (days: 57, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-07)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[SWKS]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -9.54 | 60.96% | 4.26 | 6.6957 | 5.36% | None | None |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[SWKS]]

### PRO Anomalies
- **[medium] `sentiment_price_divergence`:** CRUS sentiment reads bullish (0.67) while the share price fell 3.4% on Dec 6
- **[high] `short_volume_ratio_spike`:** Short selling pressure on CRUS surged to 46% of volume, well above its 20-day avg of 20%
- **[medium] `sentiment_price_divergence`:** CRUS sentiment reads bearish (-0.43) while the share price rose 3.0% on Nov 27
<!-- STAGE5_END -->
