---
ticker: PRIM
name: "Primoris Services Corporation"
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: 74.14
quant_composite_score: 87.07
market_cap: 3969068723.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 0.0
s5_sv_pct: 44.88
s5_dtc: 5.18
s5_pc_vol: 1.0
s5_em_5d_pct: 7.91
s5_div: -0.094
s5_wc_mat: 0.0
s5_updated: "2026-12-31"
tags:
- pillar/energy_materials
- etf/grid
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: 6837f3f4e4dff02c9e4353f1b4e47d1735f55a7f3635edbc7a7f3f4144b25223
---

# Primoris Services Corporation (PRIM)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 74.14 / 87.07 |
| Market Cap | $3.97B (Sweet Spot $2B-$80B: Yes) |
| Price | 75.56 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.875 / 0.065 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.5991 / 0.5420 / 1.105 |
| Primary 0.45d Spread / OI / DTE | 61.05% / 6 / 50 |
| 25d Skew Norm / 5d Delta | 0.0537 / N/A |
| 25d Call Wing (Spread / OI) | 95.24% / 4.0 |
| 25d Put Wing (Spread / OI) | 116.83% / 1.0 |
| Risk Note |  | convexity_gate: spread 61.1%; OI 6 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-22 (days: 53, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-31)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[MTZ]], [[MYRG]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 0.0 | 44.88% | 5.18 | 1.0 | 7.91% | -0.0941 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $95.00 was 25% above PRIM's recorded price of $75.70 (15 analysts)
- **[medium] `sentiment_price_divergence`:** PRIM sentiment reads bullish (1.00) while the share price fell 0.3% on Dec 28
- **[medium] `volume_drop_anomaly`:** PRIM shows unusual volume drop: 321.55K vs 893.20K average (0.4x normal), indicating decreased interest or consolidation phase

### Active Narratives
- Primoris Services Corporation Investigated for Securities Fraud *(sent=-1.0)*
- Several Companies See Changes to Price Targets from Analysts *(sent=0.13333333333333333)*
<!-- STAGE5_END -->
