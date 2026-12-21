---
ticker: ALGM
name: "Allegro MicroSystems, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 59.86
quant_composite_score: 79.93
market_cap: 6396366900.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "NORMAL"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -4.01
s5_sv_pct: 40.44
s5_dtc: 4.86
s5_pc_vol: 0.077
s5_em_5d_pct: 9.42
s5_div: 0.027
s5_wc_mat: 0.0
s5_updated: "2026-12-18"
tags:
- pillar/semi_subsystems
- etf/xsd
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/approved
- liquidity/normal
wiki_state_hash: eda2fadc4ee3981dd5e2063af1fd3598dc2408131f1fa23833efcfbd54c41861
---

# Allegro MicroSystems, Inc. (ALGM)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 59.86 / 79.93 |
| Market Cap | $6.40B (Sweet Spot $2B-$80B: Yes) |
| Price | 34.30 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | NORMAL / THIN_SHORT_WING |
| Bull / Bear Edge | 0.848 / 0.261 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.7773 / 1.0878 / 0.715 |
| Primary 0.45d Spread / OI / DTE | 9.76% / 5214 / 60 |
| 25d Skew Norm / 5d Delta | -0.0380 / -0.0712 |
| 25d Call Wing (Spread / OI) | 60.87% / 42.0 |
| 25d Put Wing (Spread / OI) | 36.62% / 241.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-04 (days: 45, tag: CLEAN_WINDOW)
- Constituent ETFs: XSD (2.69%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-09 / N/A |
| Triage / Kill Risk / Score Adj | N/A / 500% / N/A |
| 10-K Corpus / Degraded | 0 chars / No |
| Customer Concentration | unknown% |
| WIP Inventory Stall | Yes — low |
| Primary Risk | none |
| Tribunal Summary | A=65 B=52 C=85 fin=67 mc=5253226110 kill=5% MODERATE_BULL |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-18)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[DIOD]], [[MCHP]], [[ON]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -4.01 | 40.44% | 4.86 | 0.0772 | 9.42% | 0.027 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $47.14 was 36% above ALGM's recorded price of $34.59 (14 analysts)
- **[medium] `price_sentiment_divergence`:** ALGM price up 13.3% with significantly lower volume (0 vs 2.46M average, 0.0x), weak move that may not be sustainable
- **[medium] `price_sentiment_divergence`:** ALGM price up 9.7% with significantly lower volume (0 vs 2.39M average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
