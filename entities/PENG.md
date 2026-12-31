---
ticker: PENG
name: "Penguin Solutions, Inc."
pillar: AI_INFRA
tier: NEUTRAL
net_score: -29.55
quant_composite_score: 35.22
market_cap: 2417390008.0
execution_sweet_spot: true
options_gate: "NOTE_EARNINGS"
conv_flag: "RICH_VOL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -4.01
s5_sv_pct: 52.53
s5_dtc: 4.22
s5_pc_vol: 0.326
s5_em_5d_pct: 15.6
s5_div: 0.272
s5_wc_mat: 0.521
s5_updated: "2026-12-31"
tags:
- pillar/ai_infra
- etf/xsd
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_earnings
- liquidity/thin_risk
- signal/filing_risk
wiki_state_hash: 1318a1c5336a6f0a4a8f432b45d186005eed9d7bb12c97a62a5ebb56a51bea64
---

# Penguin Solutions, Inc. (PENG)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -29.55 / 35.22 |
| Market Cap | $2.42B (Sweet Spot $2B-$80B: Yes) |
| Price | 39.88 |
| Options Gate / Structure | NOTE_EARNINGS / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.265 / 0.524 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / RICH_VOL |
| IV 45d / RV 20d / Vol Ratio | 0.9687 / 0.8075 / 1.200 |
| Primary 0.45d Spread / OI / DTE | 18.67% / 36 / 50 |
| 25d Skew Norm / 5d Delta | -0.0708 / N/A |
| 25d Call Wing (Spread / OI) | 53.33% / 166.0 |
| 25d Put Wing (Spread / OI) | 34.67% / 272.0 |
| Risk Note |  | convexity_gate: OI 36 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-05 (days: 5, tag: EARNINGS_BINARY_AVOID)
- Constituent ETFs: XSD (2.09%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-31)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** [[SMCI]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -4.01 | 52.53% | 4.22 | 0.3261 | 15.6% | 0.2722 | 0.521 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $85.63 was 130% above PENG's recorded price of $37.14 (8 analysts)
- **[medium] `short_interest_spike`:** Short interest in PENG rose 23% to 8.20M shares (13.7% of float, ~4.2 days to cover)
- **[medium] `sentiment_price_divergence`:** PENG sentiment reads bullish (0.50) while the share price fell 3.2% on Dec 30

### SEC Item 1A Risk Diff (10-K 2026-10-20, mat=0.521)
- [MODIFIED] Our business, financial condition, operating results and common stock price could be materially affected by the risks described below and elsewhere in this Annual Report, including in Item 7 and the f
- [MODIFIED] This Annual Report contains forward-looking statements that may differ materially from actual results. See “Cautionary Note Regarding Forward-Looking Statements” and the risks described below and else
<!-- STAGE5_END -->
