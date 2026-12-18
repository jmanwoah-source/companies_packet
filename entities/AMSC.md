---
ticker: AMSC
name: "American Superconductor Corporation"
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: -74.24
quant_composite_score: 12.88
market_cap: 1161709992.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 9.54
s5_sv_pct: 55.16
s5_dtc: 6.02
s5_pc_vol: 0.258
s5_em_5d_pct: 9.21
s5_div: null
s5_wc_mat: 0.0
s5_updated: "2026-12-18"
tags:
- pillar/energy_materials
- etf/grid
- mcap/small
- tier/neutral
- gate/note_low_liq
wiki_state_hash: db5ca43e9d452706811028660561192b308efcd9474e5f9d6817347d23c92e5b
---

# American Superconductor Corporation (AMSC)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -74.24 / 12.88 |
| Market Cap | $1.16B (Sweet Spot $2B-$80B: No) |
| Price | 23.98 |
| Options Gate / Structure | NOTE_LOW_LIQ / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.245 / 1.057 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.5854 / 0.9852 / 0.594 |
| Primary 0.45d Spread / OI / DTE | 63.83% / 75 / 28 |
| 25d Skew Norm / 5d Delta | -0.0533 / -0.0602 |
| 25d Call Wing (Spread / OI) | 66.67% / 491.0 |
| 25d Put Wing (Spread / OI) | 93.33% / 55.0 |
| Risk Note |  | convexity_gate: spread 63.8%; OI 75 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-03 (days: 47, tag: CLEAN_WINDOW)
- Constituent ETFs: GRID (0.15%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-28 / PUT |
| Triage / Kill Risk / Score Adj | PASS / 35% / -2.0 |
| 10-K Corpus / Degraded | 12000 chars / No |
| Primary Risk | Moderate risk: Recent M&A (Comtrafo/Megatran) may provide hidden revenue floor or operational synergy, offsetting weak fundamentals. |
| Tribunal Summary | Weak fundamentals (Piotroski 3/9) support PUT, but recent acquisitions and government contract exposure create potential support levels. Backlog is not guaranteed revenue. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-18)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[HUBB]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 9.54 | 55.16% | 6.02 | 0.2579 | 9.21% | None | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $50.75 was 91% above AMSC's recorded price of $26.54 (4 analysts)
- **[medium] `price_sentiment_divergence`:** AMSC price up 7.0% with significantly lower volume (0 vs 747.60K average, 0.0x), weak move that may not be sustainable
- **[medium] `price_sentiment_divergence`:** AMSC price up 5.9% with significantly lower volume (0 vs 749.98K average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
