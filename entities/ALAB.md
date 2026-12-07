---
ticker: ALAB
name: "Astera Labs, Inc. Common Stock"
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 72.65
quant_composite_score: 86.32
market_cap: 35206352360.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "NORMAL"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 2.21
s5_sv_pct: 46.13
s5_dtc: 1.5
s5_pc_vol: 0.515
s5_em_5d_pct: 14.02
s5_div: 0.215
s5_wc_mat: null
s5_updated: "2026-12-07"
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
wiki_state_hash: 1bc480ada6035f3eee1a3e6dc2c0da8cb10f4f70c40730941e061e7c0d554fe1
---

# Astera Labs, Inc. Common Stock (ALAB)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 72.65 / 86.32 |
| Market Cap | $35.21B (Sweet Spot $2B-$80B: Yes) |
| Price | 201.43 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | NORMAL / THIN_SHORT_WING |
| Bull / Bear Edge | 1.097 / 0.314 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 1.0095 / 1.4433 / 0.699 |
| Primary 0.45d Spread / OI / DTE | 8.17% / 345 / 39 |
| 25d Skew Norm / 5d Delta | 0.0029 / -0.0794 |
| 25d Call Wing (Spread / OI) | 37.19% / 1713.0 |
| 25d Put Wing (Spread / OI) | 28.32% / 1326.0 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: XSD (2.05%), SMH (0.89%), QTUM (0.86%)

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
## Stage 5: Live Signal Telemetry (2026-12-07)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[CRDO]], [[MRVL]], [[RMBS]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 2.21 | 46.13% | 1.5 | 0.5155 | 14.02% | 0.2149 | None |

### PRO Anomalies
- **[medium] `sentiment_price_divergence`:** ALAB sentiment reads bullish (0.17) while the share price fell 7.2% on Dec 6
- **[medium] `analyst_target_divergence`:** Analyst mean target $338.87 was 68% above ALAB's recorded price of $201.43 (21 analysts)
- **[medium] `sentiment_price_divergence`:** ALAB sentiment reads bearish (-0.38) while the share price rose 4.8% on Dec 3
<!-- STAGE5_END -->
