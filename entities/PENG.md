---
ticker: PENG
name: "Penguin Solutions, Inc."
pillar: AI_INFRA
tier: NEUTRAL
net_score: -28.47
quant_composite_score: 35.76
market_cap: 2417390008.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -10.36
s5_sv_pct: 45.57
s5_dtc: 4.22
s5_pc_vol: 0.285
s5_em_5d_pct: 13.81
s5_div: 0.067
s5_wc_mat: 0.521
s5_updated: "2026-12-25"
tags:
- pillar/ai_infra
- etf/xsd
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/filing_risk
- signal/sympathy_lag
wiki_state_hash: c67dca6ba24c935e1bc5038e2d03ee6b8fabf7485337a54effd70a1a4fe0f6c3
---

# Penguin Solutions, Inc. (PENG)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -28.47 / 35.76 |
| Market Cap | $2.42B (Sweet Spot $2B-$80B: Yes) |
| Price | 39.88 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.441 / 0.690 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.8536 / 0.9032 / 0.945 |
| Primary 0.45d Spread / OI / DTE | 19.72% / 9 / 57 |
| 25d Skew Norm / 5d Delta | 0.0158 / -0.0697 |
| 25d Call Wing (Spread / OI) | 41.27% / 40.0 |
| 25d Put Wing (Spread / OI) | 22.95% / 54.0 |
| Risk Note |  | convexity_gate: spread 19.7%; OI 9 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-05 (days: 10, tag: PRE_EARNINGS_RUNUP)
- Constituent ETFs: XSD (2.09%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-25)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]] | [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[SMCI]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -10.36 | 45.57% | 4.22 | 0.2849 | 13.81% | 0.0667 | 0.521 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[SMCI]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $85.63 was 114% above PENG's recorded price of $39.88 (8 analysts)
- **[medium] `short_volume_ratio_spike`:** Short selling pressure on PENG surged to 27% of volume, well above its 20-day avg of 15%
- **[medium] `short_interest_spike`:** Short interest in PENG rose 23% to 8.20M shares (13.7% of float, ~4.2 days to cover)

### SEC Item 1A Risk Diff (10-K 2026-10-20, mat=0.521)
- [MODIFIED] Our business, financial condition, operating results and common stock price could be materially affected by the risks described below and elsewhere in this Annual Report, including in Item 7 and the f
- [MODIFIED] This Annual Report contains forward-looking statements that may differ materially from actual results. See “Cautionary Note Regarding Forward-Looking Statements” and the risks described below and else
<!-- STAGE5_END -->
