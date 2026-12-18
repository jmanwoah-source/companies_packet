---
ticker: PRIM
name: "Primoris Services Corporation"
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: 73.89
quant_composite_score: 86.95
market_cap: 3374969104.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 3.5
s5_sv_pct: 56.69
s5_dtc: 3.67
s5_pc_vol: 2.391
s5_em_5d_pct: 9.21
s5_div: -0.525
s5_wc_mat: 0.0
s5_updated: "2026-12-18"
tags:
- pillar/energy_materials
- etf/grid
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 0441a6aec3b8c865841cf5a8294096b97a675e6506b0c0786f22c06f528d6dfb
---

# Primoris Services Corporation (PRIM)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 73.89 / 86.95 |
| Market Cap | $3.37B (Sweet Spot $2B-$80B: Yes) |
| Price | 64.25 |
| Options Gate / Structure | NOTE_LOW_LIQ / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.911 / 0.106 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.6389 / 0.9738 / 0.656 |
| Primary 0.45d Spread / OI / DTE | 50.60% / 1539 / 28 |
| 25d Skew Norm / 5d Delta | -0.0720 / N/A |
| 25d Call Wing (Spread / OI) | 158.21% / 2.0 |
| 25d Put Wing (Spread / OI) | 66.67% / 2.0 |
| Risk Note |  | convexity_gate: spread 50.6% |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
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
## Stage 5: Live Signal Telemetry (2026-12-18)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[MTZ]], [[MYRG]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 3.5 | 56.69% | 3.67 | 2.3908 | 9.21% | -0.525 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[MTZ]], [[MYRG]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $96.33 was 38% above PRIM's recorded price of $69.65 (15 analysts)
- **[medium] `price_sentiment_divergence`:** PRIM price up 3.8% with significantly lower volume (0 vs 939.99K average, 0.0x), weak move that may not be sustainable
- **[medium] `options_skew_extreme`:** PRIM 25-delta skew steepened to the 99th percentile of its 1-year range: demand for downside protection is unusually strong.

### Active Narratives
- Primoris Services Corporation Investigated for Securities Fraud *(sent=-1.0)*
- Several Companies See Changes to Price Targets from Analysts *(sent=0.13333333333333333)*
<!-- STAGE5_END -->
