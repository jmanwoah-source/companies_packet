---
ticker: WOLF
name: "Wolfspeed Inc."
pillar: SEMI_SUBSYSTEMS
tier: MIRAGE_SHORT
net_score: -90.78
quant_composite_score: 4.61
market_cap: 1098428499.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "CLEAN_SHORT"
s5_d30: -13.56
s5_sv_pct: 61.32
s5_dtc: 9.72
s5_pc_vol: 0.315
s5_em_5d_pct: 14.91
s5_div: -0.338
s5_wc_mat: null
s5_updated: "2026-12-09"
tags:
- pillar/semi_subsystems
- etf/xsd
- mcap/small
- tier/mirage_short
- gate/note_low_liq
- action/clean_short
wiki_state_hash: fee13eedd977a9675cf21087f135cfc13d64c9a52a5b201accb01b4f2e29c54a
---

# Wolfspeed Inc. (WOLF)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | MIRAGE_SHORT |
| Net Score / Quant Composite | -90.78 / 4.61 |
| Market Cap | $1.10B (Sweet Spot $2B-$80B: No) |
| Price | 20.50 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.029 / 1.317 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.9398 / 1.1186 / 0.840 |
| Primary 0.45d Spread / OI / DTE | 34.33% / 929 / 37 |
| 25d Skew Norm / 5d Delta | 0.1006 / 0.1065 |
| 25d Call Wing (Spread / OI) | 31.35% / 839.0 |
| 25d Put Wing (Spread / OI) | 25.39% / 635.0 |
| Risk Note |  | convexity_gate: spread 34.3% |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-03 (days: 56, tag: CLEAN_WINDOW)
- Constituent ETFs: XSD (0.80%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-12-09 / PUT |
| Triage / Kill Risk / Score Adj | CAUTION / 45% / -5.0 |
| 10-K Corpus / Degraded | 14610 chars / No |
| Primary Risk | Conditional $1.5B DoD loan and Ch11 emergence provide liquidity floor. AI/EV demand absorption cited. High short interest (113%) risks squeeze. |
| Tribunal Summary | PUT thesis challenged by Ch11 restructuring completion and massive $1.5B government loan commitment. Management cites AI data center demand absorbing capacity. Short squeeze risk elevated (113% short vol). |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-09)
- **Action:** `CLEAN_SHORT` | **Signal Hubs:** [[HUB_SIGNAL_CLEAN_SHORT]]
- **Sympathy Peers:** [[NVTS]], [[ON]], [[STM]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -13.56 | 61.32% | 9.72 | 0.3146 | 14.91% | -0.3375 | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $24.00 was 30% above WOLF's recorded price of $18.36 (2 analysts)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on WOLF surged to 113% of volume, well above its 20-day avg of 21%
- **[medium] `price_sentiment_divergence`:** WOLF price down 3.3% with significantly lower volume (1.19M vs 2.67M average, 0.4x), weak move that may not be sustainable
<!-- STAGE5_END -->
