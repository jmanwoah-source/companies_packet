---
ticker: ALAB
name: "Astera Labs, Inc. Common Stock"
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 17.87
quant_composite_score: 58.94
market_cap: 35206352360.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -26.05
s5_sv_pct: 43.3
s5_dtc: 1.5
s5_pc_vol: 0.538
s5_em_5d_pct: 14.02
s5_div: 0.221
s5_wc_mat: null
s5_updated: "2026-12-08"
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
- signal/sympathy_lag
wiki_state_hash: eca682ba15a28cd5f546411553c176ca7a7a47f5a30a925a7464476d05401bdc
---

# Astera Labs, Inc. Common Stock (ALAB)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 17.87 / 58.94 |
| Market Cap | $35.21B (Sweet Spot $2B-$80B: Yes) |
| Price | 201.43 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.548 / 0.394 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 1.0382 / 1.4433 / 0.719 |
| Primary 0.45d Spread / OI / DTE | 18.50% / 1244 / 38 |
| 25d Skew Norm / 5d Delta | 0.0304 / -0.0519 |
| 25d Call Wing (Spread / OI) | 49.62% / 1215.0 |
| 25d Put Wing (Spread / OI) | 26.95% / 372.0 |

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
## Stage 5: Live Signal Telemetry (2026-12-08)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[CRDO]], [[MRVL]], [[RMBS]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -26.05 | 43.3% | 1.5 | 0.5376 | 14.02% | 0.2206 | None |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[RMBS]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $338.87 was 81% above ALAB's recorded price of $186.61 (21 analysts)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on ALAB surged to 107% of volume, well above its 20-day avg of 16%
- **[medium] `price_sentiment_divergence`:** ALAB price down 7.4% with lower than average volume (4.17M vs 5.81M average, 0.7x), weak move that may not be sustainable
<!-- STAGE5_END -->
