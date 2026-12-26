---
ticker: NET
name: "Cloudflare, Inc."
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: -64.53
quant_composite_score: 17.73
market_cap: 129036302145.0
execution_sweet_spot: false
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: "NORMAL"
short_wing_warning: "OK"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -11.11
s5_sv_pct: 45.21
s5_dtc: 1.0
s5_pc_vol: 0.723
s5_em_5d_pct: 6.94
s5_div: -0.013
s5_wc_mat: 0.216
s5_updated: "2026-12-25"
tags:
- pillar/nextgen_compute
- etf/qtum
- mcap/mega_corridor
- tier/neutral
- gate/approved
- liquidity/normal
- signal/skew_extreme
wiki_state_hash: 8a5173d6785c1e35a067f240a18db530f77077958b41a4c13d5b0f6b27e5eddb
---

# Cloudflare, Inc. (NET)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -64.53 / 17.73 |
| Market Cap | $129.04B (Sweet Spot $2B-$80B: No) |
| Price | 396.92 |
| Options Gate / Structure | APPROVED / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | NORMAL / OK |
| Bull / Bear Edge | 0.286 / 0.939 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.6334 / 0.8977 / 0.706 |
| Primary 0.45d Spread / OI / DTE | 10.62% / 151 / 57 |
| 25d Skew Norm / 5d Delta | 0.0412 / -0.0068 |
| 25d Call Wing (Spread / OI) | 9.63% / 284.0 |
| 25d Put Wing (Spread / OI) | 10.11% / 250.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-09 (days: 45, tag: CLEAN_WINDOW)
- Constituent ETFs: QTUM (1.26%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-28 / PUT |
| Triage / Kill Risk / Score Adj | CAUTION / 65% / -8.0 |
| 10-K Corpus / Degraded | 12000 chars / No |
| Primary Risk | AltmanZ 10.91 indicates fortress balance sheet, creating severe bear-trap risk for a PUT trade despite weak fundamentals. |
| Tribunal Summary | Strong balance sheet (Z=10.91) and SaaS model provide downside cushion. High cash reserves prevent distress-driven collapse, risking short squeeze despite profitability issues. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-25)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -11.11 | 45.21% | 1.0 | 0.7227 | 6.94% | -0.0125 | 0.216 |

### PRO Anomalies
- **[high] `volume_drop_anomaly`:** NET shows unusual volume drop: 1.17M vs 6.48M average (0.2x normal), indicating decreased interest or consolidation phase
- **[high] `volume_drop_anomaly`:** NET shows unusual volume drop: 1.65M vs 7.06M average (0.2x normal), indicating decreased interest or consolidation phase
- **[medium] `sentiment_price_divergence`:** NET sentiment reads bullish (0.17) while the share price fell 2.4% on Dec 22
<!-- STAGE5_END -->
