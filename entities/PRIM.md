---
ticker: PRIM
name: "Primoris Services Corporation"
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: 69.99
quant_composite_score: 85.0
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
s5_sv_pct: 54.41
s5_dtc: 5.18
s5_pc_vol: 0.178
s5_em_5d_pct: 8.39
s5_div: -0.234
s5_wc_mat: 0.0
s5_updated: "2026-12-28"
tags:
- pillar/energy_materials
- etf/grid
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: ec75bdc470da3c135a477c71ced66a5000cc23d1c22c695a1b9cbed4a9d7199d
---

# Primoris Services Corporation (PRIM)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 69.99 / 85.00 |
| Market Cap | $3.97B (Sweet Spot $2B-$80B: Yes) |
| Price | 75.56 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.926 / 0.189 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.5976 / 0.6644 / 0.899 |
| Primary 0.45d Spread / OI / DTE | 66.67% / 6 / 53 |
| 25d Skew Norm / 5d Delta | 0.1916 / 0.0963 |
| 25d Call Wing (Spread / OI) | 140.00% / 1.0 |
| 25d Put Wing (Spread / OI) | 77.97% / 1.0 |
| Risk Note |  | convexity_gate: spread 66.7%; OI 6 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-22 (days: 56, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-28)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[MTZ]], [[MYRG]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 4.01 | 54.41% | 5.18 | 0.1778 | 8.39% | -0.2341 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $95.00 was 25% above PRIM's recorded price of $75.56 (15 analysts)
- **[medium] `volume_drop_anomaly`:** PRIM shows unusual volume drop: 321.55K vs 893.20K average (0.4x normal), indicating decreased interest or consolidation phase
- **[medium] `price_sentiment_divergence`:** PRIM price up 2.9% with lower than average volume (542.30K vs 930.62K average, 0.6x), weak move that may not be sustainable

### Active Narratives
- Primoris Services Corporation Investigated for Securities Fraud *(sent=-1.0)*
- Several Companies See Changes to Price Targets from Analysts *(sent=0.13333333333333333)*
<!-- STAGE5_END -->
