---
ticker: ALAB
name: "Astera Labs, Inc. Common Stock"
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 22.62
quant_composite_score: 61.31
market_cap: 42056061683.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 6.88
s5_sv_pct: 54.38
s5_dtc: 1.69
s5_pc_vol: 1.137
s5_em_5d_pct: 11.48
s5_div: 0.014
s5_wc_mat: 0.0
s5_updated: "2026-12-23"
tags:
- pillar/semi_subsystems
- etf/qtum
- etf/smh
- etf/xsd
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 68b1b543c37c5d880de9ca139f3b18cce855963ed0f21cf544b264a1e6365ea0
---

# Astera Labs, Inc. Common Stock (ALAB)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 22.62 / 61.31 |
| Market Cap | $42.06B (Sweet Spot $2B-$80B: Yes) |
| Price | 240.62 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.657 / 0.462 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.8417 / 1.1814 / 0.713 |
| Primary 0.45d Spread / OI / DTE | 37.84% / 30 / 58 |
| 25d Skew Norm / 5d Delta | 0.0522 / -0.0285 |
| 25d Call Wing (Spread / OI) | 40.43% / 70.0 |
| 25d Put Wing (Spread / OI) | 26.18% / 109.0 |
| Risk Note |  | convexity_gate: spread 37.8%; OI 30 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-09 (days: 48, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-23)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[CRDO]], [[MRVL]], [[RMBS]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 6.88 | 54.38% | 1.69 | 1.1365 | 11.48% | 0.0139 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[RMBS]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $326.30 was 56% above ALAB's recorded price of $208.36 (24 analysts)
- **[medium] `price_sentiment_divergence`:** ALAB price down 7.2% with significantly lower volume (0 vs 4.84M average, 0.0x), weak move that may not be sustainable
- **[medium] `short_volume_ratio_spike`:** Short selling pressure on ALAB surged to 27% of volume, well above its 20-day avg of 15%
<!-- STAGE5_END -->
