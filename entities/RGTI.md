---
ticker: RGTI
name: "Rigetti Computing, Inc."
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: -66.58
quant_composite_score: 16.71
market_cap: 3520381410.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 16.02
s5_sv_pct: 64.11
s5_dtc: 3.91
s5_pc_vol: 0.486
s5_em_5d_pct: 13.54
s5_div: 0.322
s5_wc_mat: 0.752
s5_updated: "2026-12-17"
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
- signal/filing_risk
- signal/skew_extreme
wiki_state_hash: 8cebcd20e9e12bdffcd154a9649954d972254c5e9f93577c61499a08e3e6291b
---

# Rigetti Computing, Inc. (RGTI)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -66.58 / 16.71 |
| Market Cap | $3.52B (Sweet Spot $2B-$80B: Yes) |
| Price | 10.27 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.273 / 0.955 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.8662 / 1.1789 / 0.735 |
| Primary 0.45d Spread / OI / DTE | 58.43% / 3 / 43 |
| 25d Skew Norm / 5d Delta | 0.1098 / 0.0794 |
| 25d Call Wing (Spread / OI) | 30.43% / 5.0 |
| 25d Put Wing (Spread / OI) | 52.63% / 1.0 |
| Risk Note |  | convexity_gate: spread 58.4%; OI 3 < 100 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: XSD (2.24%), QTUM (0.78%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-17)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]] | [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** [[INFQ]], [[IONQ]], [[QBTS]], [[QNT]], [[QUBT]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 16.02 | 64.11% | 3.91 | 0.4862 | 13.54% | 0.3222 | 0.752 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $18.99 was 82% above RGTI's recorded price of $10.42 (13 analysts)
- **[medium] `sentiment_price_divergence`:** RGTI sentiment reads bullish (0.36) while the share price fell 2.5% on Dec 16
- **[medium] `price_sentiment_divergence`:** RGTI price down 2.5% with lower than average volume (15.31M vs 24.65M average, 0.6x), weak move that may not be sustainable

### SEC Item 1A Risk Diff (10-Q 2026-11-10, mat=0.752)
- [MODIFIED] Our business was founded in 2013 and has operated quantum computers over the cloud since 2017. As a result of our limited operating history, our ability to accurately forecast the future results of op
- [MODIFIED] Risks Related to the U.S. Department of Commerce Transaction
<!-- STAGE5_END -->
