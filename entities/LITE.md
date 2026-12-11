---
ticker: LITE
name: "Lumentum Holdings Inc."
pillar: AI_INFRA
tier: NEUTRAL
net_score: 31.94
quant_composite_score: 65.97
market_cap: 52404091253.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "NORMAL"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 9.89
s5_sv_pct: 26.04
s5_dtc: 1.46
s5_pc_vol: 0.582
s5_em_5d_pct: 11.62
s5_div: 0.004
s5_wc_mat: 0.735
s5_updated: "2026-12-11"
tags:
- pillar/ai_infra
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/approved
- liquidity/normal
- signal/filing_risk
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 9f223634874b3c736eec66acc70a9af8122a7e7d3ca544798325f93be945a06f
---

# Lumentum Holdings Inc. (LITE)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 31.94 / 65.97 |
| Market Cap | $52.40B (Sweet Spot $2B-$80B: Yes) |
| Price | 577.87 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | NORMAL / THIN_SHORT_WING |
| Bull / Bear Edge | 0.714 / 0.433 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.8024 / 1.1554 / 0.695 |
| Primary 0.45d Spread / OI / DTE | 9.94% / 588 / 35 |
| 25d Skew Norm / 5d Delta | 0.1280 / 0.0300 |
| 25d Call Wing (Spread / OI) | 22.22% / 499.0 |
| 25d Put Wing (Spread / OI) | 26.69% / 970.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-02 (days: 53, tag: CLEAN_WINDOW)
- Constituent ETFs: None

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-07T13:34Z / CALL |
| Triage / Kill Risk / Score Adj | N/A / 35% / N/A |
| 10-K Corpus / Degraded | 5340 chars / No |
| Primary Risk | The primary structural risk is the $1.55B convertible debt overhang and $2.35B purchase obligations, but the 31.58% YoY share count growth is classified as accretive funding (psfv_carveout=true) rather than a death spiral, leaving the thesis contested but not dead. |
| Tribunal Summary | Lumentum faces a significant capital structure risk with $1.55B in convertible notes and $2.35B in purchase obligations, creating a heavy fixed-cost burden if revenue growth stalls. However, the 31.58% YoY share count increase is not a dilution spiral; it is flagged as accretive funding for hyper-growth (PSFV 0.82), suggesting the equity issuance is supporting a capex ramp rather than masking insolvency. With an Altman Z-score of 5.43 and a 99-quarter runway, the balance sheet is fortress-grade, negating the typical 'dilution + debt' kill vector. The absence of specific customer concentration  |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-11)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]] | [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[AAOI]], [[COHR]], [[MRVL]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 9.89 | 26.04% | 1.46 | 0.5819 | 11.62% | 0.0042 | 0.735 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[AAOI]], [[MRVL]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $1026.03 was 85% above LITE's recorded price of $552.60 (26 analysts)
- **[medium] `sentiment_price_divergence`:** LITE sentiment reads bullish (0.25) while the share price fell 5.2% on Dec 10
- **[medium] `price_sentiment_divergence`:** LITE price down 5.2% with significantly lower volume (0 vs 4.40M average, 0.0x), weak move that may not be sustainable

### SEC Item 1A Risk Diff (10-Q 2026-11-03, mat=0.735)
- [MODIFIED] Our business, financial condition and results of operations are subject to a number of trends, risks and uncertainties. We review and, where applicable, update our risk factors each quarter. There hav
- [MODIFIED] New or expanded FCC restrictions could adversely affect our business and results of operations. The Federal Communications Commission (“FCC”) maintains a “Covered List” of communications equipment and
<!-- STAGE5_END -->
