---
ticker: WOLF
name: "Wolfspeed Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -90.85
quant_composite_score: 4.58
market_cap: 955364885.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -8.03
s5_sv_pct: 51.61
s5_dtc: 10.6
s5_pc_vol: 0.433
s5_em_5d_pct: 13.95
s5_div: -0.467
s5_wc_mat: null
s5_updated: "2026-12-11"
tags:
- pillar/semi_subsystems
- etf/xsd
- mcap/small
- tier/neutral
- gate/note_low_liq
wiki_state_hash: 2a2ca339812ce2b21f2ee3bb767324398037ccfd0fc144bdcf169b7b5b412839
---

# Wolfspeed Inc. (WOLF)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -90.85 / 4.58 |
| Market Cap | $955.4M (Sweet Spot $2B-$80B: No) |
| Price | 17.83 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.025 / 1.316 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.9626 / 1.1356 / 0.848 |
| Primary 0.45d Spread / OI / DTE | 58.74% / 630 / 35 |
| 25d Skew Norm / 5d Delta | 0.0913 / 0.0506 |
| 25d Call Wing (Spread / OI) | 87.50% / 1137.0 |
| 25d Put Wing (Spread / OI) | 66.67% / 1682.0 |
| Risk Note |  | convexity_gate: spread 58.7% |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-03 (days: 53, tag: CLEAN_WINDOW)
- Constituent ETFs: XSD (0.75%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-12-09 / PUT |
| Triage / Kill Risk / Score Adj | CAUTION / 45% / -5.0 |
| 10-K Corpus / Degraded | 14610 chars / No |
| Primary Risk | Conditional $1.5B DoD loan and Ch11 emergence provide liquidity floor. AI/EV demand absorption cited. High short interest (113%) risks squeeze. |
| Tribunal Summary | PUT thesis challenged by Ch11 restructuring completion and massive $1.5B government loan commitment. Management cites AI data center demand absorbing capacity. Short squeeze risk elevated (113% short vol). |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-11)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[NVTS]], [[ON]], [[STM]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -8.03 | 51.61% | 10.6 | 0.4335 | 13.95% | -0.4667 | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $24.00 was 29% above WOLF's recorded price of $18.49 (2 analysts)
- **[medium] `price_sentiment_divergence`:** WOLF price down 5.7% with lower than average volume (1.57M vs 2.64M average, 0.6x), weak move that may not be sustainable
- **[medium] `sentiment_price_divergence`:** WOLF sentiment reads bearish (-1.00) while the share price rose 6.8% on Dec 8
<!-- STAGE5_END -->
