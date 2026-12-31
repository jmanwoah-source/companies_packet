---
ticker: ALGM
name: "Allegro MicroSystems, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 53.26
quant_composite_score: 76.63
market_cap: 6144614850.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "TIGHT"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -13.56
s5_sv_pct: 61.34
s5_dtc: 4.94
s5_pc_vol: 0.625
s5_em_5d_pct: 9.28
s5_div: null
s5_wc_mat: 0.0
s5_updated: "2026-12-31"
tags:
- pillar/semi_subsystems
- etf/xsd
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/approved
- liquidity/tight
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 6fe42d9490d7ccfa7cc0de541b61a6463f3a22ff9696455eaa09387fd4e197d2
---

# Allegro MicroSystems, Inc. (ALGM)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 53.26 / 76.63 |
| Market Cap | $6.14B (Sweet Spot $2B-$80B: Yes) |
| Price | 32.95 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | TIGHT / THIN_SHORT_WING |
| Bull / Bear Edge | 0.728 / 0.224 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.7627 / 0.8068 / 0.945 |
| Primary 0.45d Spread / OI / DTE | 4.44% / 5211 / 50 |
| 25d Skew Norm / 5d Delta | 0.0737 / N/A |
| 25d Call Wing (Spread / OI) | 87.18% / 237.0 |
| 25d Put Wing (Spread / OI) | 55.07% / 35.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-04 (days: 35, tag: PRE_EARNINGS_RUNUP)
- Constituent ETFs: XSD (2.79%)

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
## Stage 5: Live Signal Telemetry (2026-12-31)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[DIOD]], [[MCHP]], [[ON]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -13.56 | 61.34% | 4.94 | 0.625 | 9.28% | None | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[ON]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $47.00 was 49% above ALGM's recorded price of $31.50 (14 analysts)
- **[medium] `options_skew_extreme`:** ALGM 25-delta skew flattened to the 0th percentile of its 1-year range: downside protection is unusually cheap versus this stock's own history.
- **[medium] `price_sentiment_divergence`:** ALGM price down 2.7% with significantly lower volume (916.42K vs 1.94M average, 0.5x), weak move that may not be sustainable
<!-- STAGE5_END -->
