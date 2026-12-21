---
ticker: ALAB
name: "Astera Labs, Inc. Common Stock"
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 9.9
quant_composite_score: 54.95
market_cap: 42056061683.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 30.74
s5_sv_pct: 46.41
s5_dtc: 1.69
s5_pc_vol: 0.625
s5_em_5d_pct: 12.72
s5_div: -0.162
s5_wc_mat: 0.0
s5_updated: "2026-12-18"
tags:
- pillar/semi_subsystems
- etf/qtum
- etf/smh
- etf/xsd
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 9a59004662887c457f9ba4cfaefd4a9147e87b9f1a9d1edb03756902339d91a7
---

# Astera Labs, Inc. Common Stock (ALAB)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 9.90 / 54.95 |
| Market Cap | $42.06B (Sweet Spot $2B-$80B: Yes) |
| Price | 240.62 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.610 / 0.525 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.8047 / 1.4711 / 0.547 |
| Primary 0.45d Spread / OI / DTE | 22.94% / 54 / 60 |
| 25d Skew Norm / 5d Delta | 0.1225 / 0.0681 |
| 25d Call Wing (Spread / OI) | 52.39% / 2.0 |
| 25d Put Wing (Spread / OI) | 40.91% / 7.0 |
| Risk Note |  | convexity_gate: spread 22.9%; OI 54 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-09 (days: 50, tag: CLEAN_WINDOW)
- Constituent ETFs: XSD (2.20%), SMH (0.98%), QTUM (0.96%)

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
## Stage 5: Live Signal Telemetry (2026-12-18)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]] | [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[CRDO]], [[MRVL]], [[RMBS]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 30.74 | 46.41% | 1.69 | 0.6246 | 12.72% | -0.1621 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[CRDO]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $327.66 was 37% above ALAB's recorded price of $237.81 (23 analysts)
- **[medium] `price_sentiment_divergence`:** ALAB price up 14.7% with significantly lower volume (0 vs 4.68M average, 0.0x), weak move that may not be sustainable
- **[medium] `options_pc_ratio_extreme`:** ALAB put/call volume ratio reached the 98th percentile of its 1-year range (1.24): put activity is unusually heavy relative to this stock's own history.
<!-- STAGE5_END -->
