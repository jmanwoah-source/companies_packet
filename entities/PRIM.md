---
ticker: PRIM
name: "Primoris Services Corporation"
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: 76.16
quant_composite_score: 88.08
market_cap: 3969068723.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 4.01
s5_sv_pct: 35.55
s5_dtc: 5.18
s5_pc_vol: 2.0
s5_em_5d_pct: 7.01
s5_div: -0.234
s5_wc_mat: 0.0
s5_updated: "2026-12-29"
tags:
- pillar/energy_materials
- etf/grid
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 5d1e4306ed73a2c476e0693672d5ebccdb3c301d300e08105be6b26c24b6e1fa
---

# Primoris Services Corporation (PRIM)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 76.16 / 88.08 |
| Market Cap | $3.97B (Sweet Spot $2B-$80B: Yes) |
| Price | 75.56 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.977 / 0.127 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.5413 / 0.6609 / 0.819 |
| Primary 0.45d Spread / OI / DTE | 81.82% / 6 / 52 |
| 25d Skew Norm / 5d Delta | 0.2195 / -0.0911 |
| 25d Call Wing (Spread / OI) | 140.00% / 1.0 |
| 25d Put Wing (Spread / OI) | 93.33% / 1.0 |
| Risk Note |  | convexity_gate: spread 81.8%; OI 6 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-22 (days: 55, tag: CLEAN_WINDOW)
- Constituent ETFs: GRID (0.02%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-30 / CALL |
| Triage / Kill Risk / Score Adj | PASS / 35% / -2.0 |
| 10-K Corpus / Degraded | 14413 chars / No |
| Primary Risk | Moderate risk: Regulatory delays deferring $450M rev to 2027; thin short wing in options structure increases gamma risk. |
| Tribunal Summary | Thesis relies on 2027 realization of deferred 2026 revenue. Regulatory headwinds in renewables create execution risk. Thin options liquidity exacerbates volatility risk. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-29)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[MTZ]], [[MYRG]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 4.01 | 35.55% | 5.18 | 2.0 | 7.01% | -0.2341 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[MYRG]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $95.00 was 26% above PRIM's recorded price of $75.35 (15 analysts)
- **[medium] `sentiment_price_divergence`:** PRIM sentiment reads bullish (1.00) while the share price fell 0.3% on Dec 28
- **[medium] `volume_drop_anomaly`:** PRIM shows unusual volume drop: 321.55K vs 893.20K average (0.4x normal), indicating decreased interest or consolidation phase

### Active Narratives
- Primoris Services Corporation Investigated for Securities Fraud *(sent=-1.0)*
- Several Companies See Changes to Price Targets from Analysts *(sent=0.13333333333333333)*
<!-- STAGE5_END -->
