---
ticker: ALGM
name: "Allegro MicroSystems, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 47.38
quant_composite_score: 73.69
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
s5_d30: -24.11
s5_sv_pct: 39.41
s5_dtc: 4.86
s5_pc_vol: 0.205
s5_em_5d_pct: 9.35
s5_div: 0.134
s5_wc_mat: 0.0
s5_updated: "2026-12-23"
tags:
- pillar/semi_subsystems
- etf/xsd
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/approved
- liquidity/normal
- signal/sympathy_lag
wiki_state_hash: 8777e06dd9924ff9a61f06bb82aa0886740a53eb4a9abe46ee8689addb55a6dd
---

# Allegro MicroSystems, Inc. (ALGM)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 47.38 / 73.69 |
| Market Cap | $6.40B (Sweet Spot $2B-$80B: Yes) |
| Price | 34.30 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | NORMAL / THIN_SHORT_WING |
| Bull / Bear Edge | 0.762 / 0.324 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.6858 / 0.9118 / 0.752 |
| Primary 0.45d Spread / OI / DTE | 9.84% / 5160 / 58 |
| 25d Skew Norm / 5d Delta | 0.1414 / 0.0374 |
| 25d Call Wing (Spread / OI) | 110.00% / 61.0 |
| 25d Put Wing (Spread / OI) | 83.64% / 31.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-04 (days: 43, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-23)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[DIOD]], [[MCHP]], [[ON]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -24.11 | 39.41% | 4.86 | 0.2053 | 9.35% | 0.1338 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[DIOD]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $47.00 was 40% above ALGM's recorded price of $33.43 (14 analysts)
- **[medium] `sentisense_score_3std_deviation`:** ALGM SentiSense Score is significantly below, 3.6 standard deviations below baseline (current: -25.35, baseline: 5.16)
- **[medium] `price_sentiment_divergence`:** ALGM price down 4.5% with significantly lower volume (0 vs 2.34M average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
