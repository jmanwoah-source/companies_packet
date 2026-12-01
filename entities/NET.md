---
ticker: NET
name: "Cloudflare, Inc."
pillar: NEXTGEN_COMPUTE
tier: WATCHLIST
net_score: -74.96
quant_composite_score: 12.52
market_cap: 106367235878.0
execution_sweet_spot: false
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: "NORMAL"
short_wing_warning: "OK"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -3.87
s5_sv_pct: 72.0
s5_dtc: 1.72
s5_pc_vol: 0.891
s5_em_5d_pct: 9.62
s5_div: 0.168
s5_wc_mat: 0.216
s5_updated: "2026-11-29"
tags:
- pillar/nextgen_compute
- etf/qtum
- mcap/mega_corridor
- tier/watchlist
- gate/approved
- liquidity/normal
- signal/skew_extreme
wiki_state_hash: 08724e65aa5c00c5417d6561cbc23ac98f16f85fc5c4f41b14a976a8d72f29eb
---

# Cloudflare, Inc. (NET)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | WATCHLIST |
| Net Score / Quant Composite | -74.96 / 12.52 |
| Market Cap | $106.37B (Sweet Spot $2B-$80B: No) |
| Price | 296.79 |
| Options Gate / Structure | APPROVED / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | NORMAL / OK |
| Bull / Bear Edge | 0.180 / 1.006 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.6619 / 0.9204 / 0.719 |
| Primary 0.45d Spread / OI / DTE | 9.60% / 894 / 46 |
| 25d Skew Norm / 5d Delta | 0.1219 / N/A |
| 25d Call Wing (Spread / OI) | 10.58% / 2140.0 |
| 25d Put Wing (Spread / OI) | 13.20% / 836.0 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: QTUM (1.95%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-28 / PUT |
| Triage / Kill Risk / Score Adj | CAUTION / 65% / -8.0 |
| 10-K Corpus / Degraded | 12000 chars / No |
| Primary Risk | AltmanZ 10.91 indicates fortress balance sheet, creating severe bear-trap risk for a PUT trade despite weak fundamentals. |
| Tribunal Summary | Strong balance sheet (Z=10.91) and SaaS model provide downside cushion. High cash reserves prevent distress-driven collapse, risking short squeeze despite profitability issues. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-11-29)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -3.87 | 72.0% | 1.72 | 0.891 | 9.62% | 0.1683 | 0.216 |

### PRO Anomalies
- **[medium] `options_skew_extreme`:** NET 25-delta skew steepened to the 100th percentile of its 1-year range: demand for downside protection is unusually strong.
- **[medium] `price_sentiment_divergence`:** NET price up 4.8% with significantly lower volume (1.55M vs 3.75M average, 0.4x), weak move that may not be sustainable
- **[medium] `volume_drop_anomaly`:** NET shows unusual volume drop: 1.55M vs 3.75M average (0.4x normal), indicating decreased interest or consolidation phase
<!-- STAGE5_END -->
