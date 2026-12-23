---
ticker: NET
name: "Cloudflare, Inc."
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: -67.44
quant_composite_score: 16.28
market_cap: 121828968630.0
execution_sweet_spot: false
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "NORMAL"
short_wing_warning: "OK"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 18.44
s5_sv_pct: 49.81
s5_dtc: 2.46
s5_pc_vol: 1.048
s5_em_5d_pct: 8.11
s5_div: 0.03
s5_wc_mat: 0.216
s5_updated: "2026-12-23"
tags:
- pillar/nextgen_compute
- etf/qtum
- mcap/mega_corridor
- tier/neutral
- gate/approved
- liquidity/normal
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
wiki_state_hash: c29d70cea2f2fbb73e63f1d4d2c3a2f751b7b3e8d3c3178d98824a824eb9b5a0
---

# Cloudflare, Inc. (NET)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -67.44 / 16.28 |
| Market Cap | $121.83B (Sweet Spot $2B-$80B: No) |
| Price | 374.75 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | NORMAL / OK |
| Bull / Bear Edge | 0.270 / 0.966 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.6510 / 0.9036 / 0.720 |
| Primary 0.45d Spread / OI / DTE | 9.52% / 150 / 58 |
| 25d Skew Norm / 5d Delta | 0.0780 / 0.0300 |
| 25d Call Wing (Spread / OI) | 10.24% / 203.0 |
| 25d Put Wing (Spread / OI) | 11.46% / 241.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-09 (days: 48, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-23)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 18.44 | 49.81% | 2.46 | 1.0475 | 8.11% | 0.0299 | 0.216 |

### PRO Anomalies
- **[medium] `sentiment_price_divergence`:** NET sentiment reads bullish (0.17) while the share price fell 2.4% on Dec 22
- **[medium] `price_sentiment_divergence`:** NET price down 2.4% with significantly lower volume (2.91M vs 7.12M average, 0.4x), weak move that may not be sustainable
- **[medium] `volume_drop_anomaly`:** NET shows unusual volume drop: 2.91M vs 7.12M average (0.4x normal), indicating decreased interest or consolidation phase
<!-- STAGE5_END -->
