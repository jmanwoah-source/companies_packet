---
ticker: ALAB
name: "Astera Labs, Inc. Common Stock"
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 39.86
quant_composite_score: 69.93
market_cap: 36188627594.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 0.86
s5_sv_pct: 36.62
s5_dtc: 2.15
s5_pc_vol: 0.582
s5_em_5d_pct: 10.72
s5_div: 0.305
s5_wc_mat: 0.0
s5_updated: "2026-12-25"
tags:
- pillar/semi_subsystems
- etf/qtum
- etf/smh
- etf/xsd
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/approved
- liquidity/thin_risk
- signal/skew_extreme
wiki_state_hash: c7571f7d3c9a572bcb8aa896a502696c58bda0070495b13b7a5fa6962a747757
---

# Astera Labs, Inc. Common Stock (ALAB)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 39.86 / 69.93 |
| Market Cap | $36.19B (Sweet Spot $2B-$80B: Yes) |
| Price | 207.05 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.712 / 0.353 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.8495 / 1.0485 / 0.810 |
| Primary 0.45d Spread / OI / DTE | 18.65% / 149 / 57 |
| 25d Skew Norm / 5d Delta | 0.0134 / -0.0673 |
| 25d Call Wing (Spread / OI) | 21.96% / 88.0 |
| 25d Put Wing (Spread / OI) | 24.55% / 31.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-09 (days: 45, tag: CLEAN_WINDOW)
- Constituent ETFs: XSD (2.77%), QTUM (1.20%), SMH (1.04%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-09 / N/A |
| Triage / Kill Risk / Score Adj | N/A / 2500% / N/A |
| 10-K Corpus / Degraded | 0 chars / No |
| Customer Concentration | unknown% |
| WIP Inventory Stall | Yes — low |
| Primary Risk | none |
| Tribunal Summary | A=65 B=58 C=55 fin=78 mc=33085343421 kill=25% MODERATE_BULL |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-25)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[CRDO]], [[MRVL]], [[RMBS]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 0.86 | 36.62% | 2.15 | 0.5821 | 10.72% | 0.3055 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $326.30 was 57% above ALAB's recorded price of $207.05 (24 analysts)
- **[medium] `sentiment_price_divergence`:** ALAB sentiment reads bullish (1.00) while the share price fell 2.3% on Dec 24
- **[medium] `price_sentiment_divergence`:** ALAB price down 2.3% with significantly lower volume (1.39M vs 4.16M average, 0.3x), weak move that may not be sustainable
<!-- STAGE5_END -->
