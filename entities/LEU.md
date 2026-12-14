---
ticker: LEU
name: "Centrus Energy Corp."
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: -35.0
quant_composite_score: 32.5
market_cap: 1411649248.0
execution_sweet_spot: false
options_gate: "NOTE_CONVEXITY"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -9.54
s5_sv_pct: 47.41
s5_dtc: 9.33
s5_pc_vol: 0.72
s5_em_5d_pct: 12.78
s5_div: 0.063
s5_wc_mat: 0.0
s5_updated: "2026-12-14"
tags:
- pillar/energy_materials
- etf/ura
- mcap/small
- tier/neutral
- gate/note_convexity
- liquidity/thin_risk
- signal/skew_extreme
wiki_state_hash: fccd3a05fac3511c1276bfef87bc9e8f134c9ee7d0f683b90308da1815b71001
---

# Centrus Energy Corp. (LEU)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -35.00 / 32.50 |
| Market Cap | $1.41B (Sweet Spot $2B-$80B: No) |
| Price | 70.94 |
| Options Gate / Structure | NOTE_CONVEXITY / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.361 / 0.672 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.9254 / 0.8093 / 1.143 |
| Primary 0.45d Spread / OI / DTE | 12.50% / 74 / 32 |
| 25d Skew Norm / 5d Delta | 0.0628 / -0.0428 |
| 25d Call Wing (Spread / OI) | 22.22% / 259.0 |
| 25d Put Wing (Spread / OI) | 13.79% / 97.0 |
| Risk Note |  | convexity_gate: OI 74 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-10 (days: 58, tag: CLEAN_WINDOW)
- Constituent ETFs: URA (1.98%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-14)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -9.54 | 47.41% | 9.33 | 0.7202 | 12.78% | 0.063 | 0.0 |

### PRO Anomalies
- **[medium] `options_skew_extreme`:** LEU 25-delta skew steepened to the 98th percentile of its 1-year range: demand for downside protection is unusually strong.
- **[medium] `analyst_target_divergence`:** Analyst mean target $158.35 was 123% above LEU's recorded price of $70.94 (20 analysts)
- **[medium] `options_skew_extreme`:** LEU 25-delta skew steepened to the 98th percentile of its 1-year range: demand for downside protection is unusually strong.
<!-- STAGE5_END -->
