---
ticker: NET
name: "Cloudflare, Inc."
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: -59.43
quant_composite_score: 20.29
market_cap: 129036302145.0
execution_sweet_spot: false
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "NORMAL"
short_wing_warning: "OK"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 11.59
s5_sv_pct: 45.21
s5_dtc: 1.0
s5_pc_vol: 0.723
s5_em_5d_pct: 6.94
s5_div: -0.024
s5_wc_mat: 0.216
s5_updated: "2026-12-28"
tags:
- pillar/nextgen_compute
- etf/qtum
- mcap/mega_corridor
- tier/neutral
- gate/approved
- liquidity/normal
- signal/retail_crowded
- signal/skew_extreme
wiki_state_hash: f20467e1f1224f0eb280e6f3e6405f628e75f9759466f98c32b302671491025d
---

# Cloudflare, Inc. (NET)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -59.43 / 20.29 |
| Market Cap | $129.04B (Sweet Spot $2B-$80B: No) |
| Price | 396.92 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | NORMAL / OK |
| Bull / Bear Edge | 0.324 / 0.906 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.6520 / 0.8920 / 0.731 |
| Primary 0.45d Spread / OI / DTE | 10.71% / 260 / 53 |
| 25d Skew Norm / 5d Delta | 0.0580 / -0.0200 |
| 25d Call Wing (Spread / OI) | 18.03% / 284.0 |
| 25d Put Wing (Spread / OI) | 8.30% / 482.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-09 (days: 43, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-28)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 11.59 | 45.21% | 1.0 | 0.7227 | 6.94% | -0.0237 | 0.216 |

### PRO Anomalies
- **[high] `volume_drop_anomaly`:** NET shows unusual volume drop: 1.17M vs 6.48M average (0.2x normal), indicating decreased interest or consolidation phase
- **[high] `volume_drop_anomaly`:** NET shows unusual volume drop: 1.65M vs 7.06M average (0.2x normal), indicating decreased interest or consolidation phase
- **[medium] `sentiment_price_divergence`:** NET sentiment reads bullish (0.17) while the share price fell 2.4% on Dec 22
<!-- STAGE5_END -->
