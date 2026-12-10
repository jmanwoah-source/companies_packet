---
ticker: ALAB
name: "Astera Labs, Inc. Common Stock"
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 18.75
quant_composite_score: 59.38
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
s5_d30: -14.34
s5_sv_pct: 38.5
s5_dtc: 1.69
s5_pc_vol: 0.505
s5_em_5d_pct: 13.75
s5_div: 0.171
s5_wc_mat: null
s5_updated: "2026-12-10"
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
wiki_state_hash: dd80dbb3bed62e7224616501f1b611229c562e16a9944966ca12493e9dfb5b28
---

# Astera Labs, Inc. Common Stock (ALAB)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 18.75 / 59.38 |
| Market Cap | $35.21B (Sweet Spot $2B-$80B: Yes) |
| Price | 201.43 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.538 / 0.377 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 1.0309 / 1.3851 / 0.744 |
| Primary 0.45d Spread / OI / DTE | 15.97% / 156 / 36 |
| 25d Skew Norm / 5d Delta | 0.0034 / -0.0382 |
| 25d Call Wing (Spread / OI) | 39.73% / 1087.0 |
| 25d Put Wing (Spread / OI) | 34.15% / 380.0 |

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
## Stage 5: Live Signal Telemetry (2026-12-10)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[CRDO]], [[MRVL]], [[RMBS]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -14.34 | 38.5% | 1.69 | 0.5051 | 13.75% | 0.1705 | None |

### PRO Anomalies
- **[medium] `sentiment_price_divergence`:** ALAB sentiment reads bullish (0.85) while the share price fell 4.1% on Dec 9
- **[medium] `analyst_target_divergence`:** Analyst mean target $337.10 was 75% above ALAB's recorded price of $192.18 (22 analysts)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on ALAB surged to 68% of volume, well above its 20-day avg of 16%
<!-- STAGE5_END -->
