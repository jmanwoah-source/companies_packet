---
ticker: SBAC
name: "SBA Communications Corporation"
pillar: AI_INFRA
tier: NEUTRAL
net_score: 19.6
quant_composite_score: 59.8
market_cap: 18549545640.0
execution_sweet_spot: true
options_gate: "NOTE_CONVEXITY"
conv_flag: "NO_DATA"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "UNKNOWN"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -4.89
s5_sv_pct: 47.7
s5_dtc: 2.91
s5_pc_vol: 0.235
s5_em_5d_pct: 4.74
s5_div: -0.134
s5_wc_mat: 0.471
s5_updated: "2026-12-03"
tags:
- pillar/ai_infra
- etf/dtcr
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_convexity
- signal/filing_risk
- signal/skew_extreme
wiki_state_hash: bf898cfe19d9658f14dd47ffc5dcdaf6050ce5fbe4b90424ef66288abc150780
---

# SBA Communications Corporation (SBAC)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 19.60 / 59.80 |
| Market Cap | $18.55B (Sweet Spot $2B-$80B: Yes) |
| Price | 177.63 |
| Options Gate / Structure | NOTE_CONVEXITY / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / UNKNOWN |
| Bull / Bear Edge | 0.562 / 0.394 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / NO_DATA |
| IV 45d / RV 20d / Vol Ratio | N/A / N/A / N/A |
| Primary 0.45d Spread / OI / DTE | N/A / N/A / N/A |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | N/A / N/A |
| 25d Put Wing (Spread / OI) | N/A / N/A |
| Risk Note |  | convexity_gate: empty option chain |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: DTCR (5.19%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-03)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** [[AMT]], [[CCI]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -4.89 | 47.7% | 2.91 | 0.2353 | 4.74% | -0.1342 | 0.471 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $222.19 sat 25% above SBAC's price of $177.29 when this signal was computed (21 analysts)
- **[medium] `sentiment_price_divergence`:** SBAC sentiment reads bearish (-0.67) while the share price rose 0.6% on Dec 2
- **[medium] `options_skew_extreme`:** SBAC 25-delta skew steepened to the 97th percentile of its 1-year range: demand for downside protection is unusually strong.

### SEC Item 1A Risk Diff (10-K 2026-02-27, mat=0.471)
- [MODIFIED] Recently, the U.S. wireless service provider market has reduced to three nationwide wireless service providers, AT&T Wireless, T-Mobile, and Verizon Wireless, and our dependence on these three wireles
- [MODIFIED] Tigo (1) 11.3% 5.8% 5.6% (1)The increase in site leasing revenue derived from Tigo was due to the sites purchased from Millicom during the year ended December 31, 2025.
<!-- STAGE5_END -->
