---
ticker: AMSC
name: "American Superconductor Corporation"
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: -78.16
quant_composite_score: 10.92
market_cap: 1223974740.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -8.03
s5_sv_pct: 60.38
s5_dtc: 6.02
s5_pc_vol: 4.685
s5_em_5d_pct: 9.83
s5_div: null
s5_wc_mat: null
s5_updated: "2026-12-10"
tags:
- pillar/energy_materials
- etf/grid
- mcap/small
- tier/neutral
- gate/note_low_liq
wiki_state_hash: 82612108cc85c1509e59bb6b65605343abbd16f74d1e4c35a4935f83e79b3869
---

# American Superconductor Corporation (AMSC)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -78.16 / 10.92 |
| Market Cap | $1.22B (Sweet Spot $2B-$80B: No) |
| Price | 25.26 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.186 / 1.078 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.7078 / 0.9303 / 0.761 |
| Primary 0.45d Spread / OI / DTE | 20.69% / 502 / 36 |
| 25d Skew Norm / 5d Delta | -0.0260 / N/A |
| 25d Call Wing (Spread / OI) | 103.45% / 69.0 |
| 25d Put Wing (Spread / OI) | 56.41% / 76.0 |
| Risk Note |  | convexity_gate: spread 20.7% |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-03 (days: 55, tag: CLEAN_WINDOW)
- Constituent ETFs: GRID (0.16%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-28 / PUT |
| Triage / Kill Risk / Score Adj | PASS / 35% / -2.0 |
| 10-K Corpus / Degraded | 12000 chars / No |
| Primary Risk | Moderate risk: Recent M&A (Comtrafo/Megatran) may provide hidden revenue floor or operational synergy, offsetting weak fundamentals. |
| Tribunal Summary | Weak fundamentals (Piotroski 3/9) support PUT, but recent acquisitions and government contract exposure create potential support levels. Backlog is not guaranteed revenue. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-10)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[HUBB]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -8.03 | 60.38% | 6.02 | 4.6852 | 9.83% | None | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $50.75 was 99% above AMSC's recorded price of $25.41 (4 analysts)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on AMSC surged to 158% of volume, well above its 20-day avg of 20%
- **[medium] `price_sentiment_divergence`:** AMSC price up 3.8% with significantly lower volume (0 vs 846.15K average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
