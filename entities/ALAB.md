---
ticker: ALAB
name: "Astera Labs, Inc. Common Stock"
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 26.36
quant_composite_score: 63.18
market_cap: 32696481835.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "NORMAL"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -20.75
s5_sv_pct: 49.37
s5_dtc: 1.69
s5_pc_vol: 1.824
s5_em_5d_pct: 13.95
s5_div: 0.092
s5_wc_mat: null
s5_updated: "2026-12-11"
tags:
- pillar/semi_subsystems
- etf/qtum
- etf/smh
- etf/xsd
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/approved
- liquidity/normal
- signal/skew_extreme
wiki_state_hash: 1b9def8ff144e9807fec4f548058f33f45cb3c8bb7a6a8aa52d154411438088c
---

# Astera Labs, Inc. Common Stock (ALAB)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 26.36 / 63.18 |
| Market Cap | $32.70B (Sweet Spot $2B-$80B: Yes) |
| Price | 187.07 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | NORMAL / THIN_SHORT_WING |
| Bull / Bear Edge | 0.590 / 0.361 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.9268 / 1.3751 / 0.674 |
| Primary 0.45d Spread / OI / DTE | 11.76% / 1321 / 35 |
| 25d Skew Norm / 5d Delta | 0.0759 / -0.0220 |
| 25d Call Wing (Spread / OI) | 33.46% / 1377.0 |
| 25d Put Wing (Spread / OI) | 17.48% / 1349.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-09 (days: 59, tag: CLEAN_WINDOW)
- Constituent ETFs: XSD (1.91%), SMH (0.83%), QTUM (0.77%)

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
## Stage 5: Live Signal Telemetry (2026-12-11)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[CRDO]], [[MRVL]], [[RMBS]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -20.75 | 49.37% | 1.69 | 1.8243 | 13.95% | 0.0925 | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $337.10 was 87% above ALAB's recorded price of $179.50 (22 analysts)
- **[high] `options_pc_ratio_extreme`:** ALAB put/call volume ratio reached the 100th percentile of its 1-year range (1.82): put activity is unusually heavy relative to this stock's own history.
- **[medium] `price_sentiment_divergence`:** ALAB price down 6.6% with lower than average volume (3.86M vs 5.54M average, 0.7x), weak move that may not be sustainable
<!-- STAGE5_END -->
