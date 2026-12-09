---
ticker: NET
name: "Cloudflare, Inc."
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: -64.49
quant_composite_score: 17.75
market_cap: 124839338876.0
execution_sweet_spot: false
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "NORMAL"
short_wing_warning: "OK"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -33.4
s5_sv_pct: 55.77
s5_dtc: 1.72
s5_pc_vol: 0.577
s5_em_5d_pct: 9.69
s5_div: -0.123
s5_wc_mat: 0.216
s5_updated: "2026-12-09"
tags:
- pillar/nextgen_compute
- etf/qtum
- mcap/mega_corridor
- tier/neutral
- gate/approved
- liquidity/normal
- signal/retail_crowded
- signal/skew_extreme
wiki_state_hash: 983fe3db1a99139c97328504895daba34d42bb91780ddf5ec79c3c24dc265e25
---

# Cloudflare, Inc. (NET)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -64.49 / 17.75 |
| Market Cap | $124.84B (Sweet Spot $2B-$80B: No) |
| Price | 384.01 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | NORMAL / OK |
| Bull / Bear Edge | 0.282 / 0.934 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.7070 / 0.8618 / 0.820 |
| Primary 0.45d Spread / OI / DTE | 9.12% / 521 / 37 |
| 25d Skew Norm / 5d Delta | 0.0463 / -0.0043 |
| 25d Call Wing (Spread / OI) | 7.25% / 3264.0 |
| 25d Put Wing (Spread / OI) | 10.72% / 1100.0 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: QTUM (2.23%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-28 / PUT |
| Triage / Kill Risk / Score Adj | CAUTION / 65% / -8.0 |
| 10-K Corpus / Degraded | 12000 chars / No |
| Primary Risk | AltmanZ 10.91 indicates fortress balance sheet, creating severe bear-trap risk for a PUT trade despite weak fundamentals. |
| Tribunal Summary | Strong balance sheet (Z=10.91) and SaaS model provide downside cushion. High cash reserves prevent distress-driven collapse, risking short squeeze despite profitability issues. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-09)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -33.4 | 55.77% | 1.72 | 0.577 | 9.69% | -0.1232 | 0.216 |

### PRO Anomalies
- **[high] `trending_stock_bearish`:** NET is trending bearish with a -7.3% price move and negative sentiment shift
- **[medium] `sentiment_price_divergence`:** NET sentiment reads bullish (0.11) while the share price fell 5.8% on Dec 8
- **[high] `short_volume_ratio_spike`:** Short selling pressure on NET surged to 80% of volume, well above its 20-day avg of 25%
<!-- STAGE5_END -->
