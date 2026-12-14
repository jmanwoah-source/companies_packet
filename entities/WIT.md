---
ticker: WIT
name: "Wipro Limited"
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: -5.23
quant_composite_score: 47.38
market_cap: 22018437701.0
execution_sweet_spot: true
options_gate: "NOTE_CONVEXITY"
conv_flag: "NO_DATA"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "UNKNOWN"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 26.25
s5_sv_pct: 60.83
s5_dtc: 11.11
s5_pc_vol: 1.0
s5_em_5d_pct: 10.31
s5_div: 0.0
s5_wc_mat: null
s5_updated: "2026-12-14"
tags:
- pillar/nextgen_compute
- etf/qtum
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_convexity
- action/veto_squeeze
- signal/squeeze_veto
wiki_state_hash: 01520ad89b95066bac02ed9962215a83449a39d88db0846304e34ce758c0279b
---

# Wipro Limited (WIT)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -5.23 / 47.38 |
| Market Cap | $22.02B (Sweet Spot $2B-$80B: Yes) |
| Price | 2.19 |
| Options Gate / Structure | NOTE_CONVEXITY / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / UNKNOWN |
| Bull / Bear Edge | 0.493 / 0.537 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / NO_DATA |
| IV 45d / RV 20d / Vol Ratio | N/A / N/A / N/A |
| Primary 0.45d Spread / OI / DTE | N/A / N/A / N/A |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | N/A / N/A |
| 25d Put Wing (Spread / OI) | N/A / N/A |
| Risk Note |  | convexity_gate: no quoted contracts in 0.38-0.55 call delta band |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-15 (days: 32, tag: PRE_EARNINGS_RUNUP)
- Constituent ETFs: QTUM (1.47%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-14)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 26.25 | 60.83% | 11.11 | 1.0 | 10.31% | 0.0 | None |

### PRO Anomalies
- **[medium] `price_sentiment_divergence`:** WIT price down 4.0% with significantly lower volume (0 vs 5.62M average, 0.0x), weak move that may not be sustainable
- **[medium] `sentiment_price_divergence`:** WIT sentiment reads bullish (0.75) while the share price fell 4.0% on Dec 9
- **[high] `short_volume_ratio_spike`:** Short selling pressure on WIT surged to 124% of volume, well above its 20-day avg of 27%
<!-- STAGE5_END -->
