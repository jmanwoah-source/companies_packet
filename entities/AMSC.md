---
ticker: AMSC
name: "American Superconductor Corporation"
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: -71.82
quant_composite_score: 14.09
market_cap: 1161709992.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 0.0
s5_sv_pct: 63.63
s5_dtc: 6.02
s5_pc_vol: 0.53
s5_em_5d_pct: 9.97
s5_div: null
s5_wc_mat: 0.0
s5_updated: "2026-12-14"
tags:
- pillar/energy_materials
- etf/grid
- mcap/small
- tier/neutral
- gate/note_low_liq
wiki_state_hash: ad3d05f25e83cb2b917eb89e9216878d28198f5b77e8366758eb4f79f51bd505
---

# American Superconductor Corporation (AMSC)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -71.82 / 14.09 |
| Market Cap | $1.16B (Sweet Spot $2B-$80B: No) |
| Price | 23.98 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.262 / 1.030 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.7371 / 0.9772 / 0.754 |
| Primary 0.45d Spread / OI / DTE | 53.33% / 515 / 32 |
| 25d Skew Norm / 5d Delta | 0.0069 / -0.0387 |
| 25d Call Wing (Spread / OI) | 120.00% / 72.0 |
| 25d Put Wing (Spread / OI) | 78.79% / 76.0 |
| Risk Note |  | convexity_gate: spread 53.3% |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-03 (days: 51, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-14)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[HUBB]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 0.0 | 63.63% | 6.02 | 0.5301 | 9.97% | None | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $50.75 was 111% above AMSC's recorded price of $23.98 (4 analysts)
- **[medium] `sentiment_price_divergence`:** AMSC sentiment reads bearish (-0.33) while the share price rose 3.8% on Dec 9
- **[medium] `price_sentiment_divergence`:** AMSC price down 8.1% with lower than average volume (565.87K vs 839.34K average, 0.7x), weak move that may not be sustainable
<!-- STAGE5_END -->
