---
ticker: SBAC
name: "SBA Communications Corporation"
pillar: AI_INFRA
tier: NEUTRAL
net_score: 35.36
quant_composite_score: 67.68
market_cap: 18974567600.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -4.01
s5_sv_pct: 58.91
s5_dtc: 2.91
s5_pc_vol: 0.156
s5_em_5d_pct: 4.47
s5_div: null
s5_wc_mat: 0.471
s5_updated: "2026-12-07"
tags:
- pillar/ai_infra
- etf/dtcr
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/filing_risk
- signal/skew_extreme
wiki_state_hash: 9da038bb7b19856d8f0e6a8ec18fe087980edeb4984061049a35bf55208e241e
---

# SBA Communications Corporation (SBAC)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 35.36 / 67.68 |
| Market Cap | $18.97B (Sweet Spot $2B-$80B: Yes) |
| Price | 181.70 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.707 / 0.393 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.3525 / 0.3514 / 1.003 |
| Primary 0.45d Spread / OI / DTE | 58.16% / 13 / 39 |
| 25d Skew Norm / 5d Delta | 0.0057 / -0.0007 |
| 25d Call Wing (Spread / OI) | 191.30% / 7.0 |
| 25d Put Wing (Spread / OI) | 132.80% / 10.0 |
| Risk Note |  | convexity_gate: spread 58.2%; OI 13 < 100 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: DTCR (4.92%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-07)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** [[AMT]], [[CCI]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -4.01 | 58.91% | 2.91 | 0.1558 | 4.47% | None | 0.471 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $222.19 was 27% above SBAC's $173.75 price on Dec 4 (21 analysts)
- **[medium] `sentiment_price_divergence`:** SBAC sentiment reads bearish (-0.67) while the share price rose 0.6% on Dec 2
- **[medium] `options_skew_extreme`:** SBAC 25-delta skew steepened to the 97th percentile of its 1-year range: demand for downside protection is unusually strong.

### SEC Item 1A Risk Diff (10-K 2026-02-27, mat=0.471)
- [MODIFIED] Recently, the U.S. wireless service provider market has reduced to three nationwide wireless service providers, AT&T Wireless, T-Mobile, and Verizon Wireless, and our dependence on these three wireles
- [MODIFIED] Tigo (1) 11.3% 5.8% 5.6% (1)The increase in site leasing revenue derived from Tigo was due to the sites purchased from Millicom during the year ended December 31, 2025.
<!-- STAGE5_END -->
