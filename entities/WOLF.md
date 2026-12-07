---
ticker: WOLF
name: "Wolfspeed Inc."
pillar: SEMI_SUBSYSTEMS
tier: MIRAGE_SHORT
net_score: -79.77
quant_composite_score: 10.12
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
s5_d30: -3.32
s5_sv_pct: 46.17
s5_dtc: 9.72
s5_pc_vol: 0.787
s5_em_5d_pct: 13.95
s5_div: -0.155
s5_wc_mat: null
s5_updated: "2026-12-07"
tags:
- pillar/semi_subsystems
- etf/xsd
- mcap/small
- tier/mirage_short
- gate/note_low_liq
- action/clean_short
wiki_state_hash: 4bbbc35723c55b74da41c8439b84360b0094f01a5519d55d579f0d3383f330f4
---

# Wolfspeed Inc. (WOLF)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | MIRAGE_SHORT |
| Net Score / Quant Composite | -79.77 / 10.12 |
| Market Cap | $1.10B (Sweet Spot $2B-$80B: No) |
| Price | 20.50 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.101 / 1.029 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.9982 / 1.3032 / 0.766 |
| Primary 0.45d Spread / OI / DTE | 24.16% / 0 / 46 |
| 25d Skew Norm / 5d Delta | 0.0407 / -0.0112 |
| 25d Call Wing (Spread / OI) | 54.34% / 0.0 |
| 25d Put Wing (Spread / OI) | 31.97% / 0.0 |
| Risk Note |  | convexity_gate: spread 24.2%; OI 0 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-03 (days: 58, tag: CLEAN_WINDOW)
- Constituent ETFs: XSD (0.80%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-12-05 / PUT |
| Triage / Kill Risk / Score Adj | PASS / 35% / -5.0 |
| 10-K Corpus / Degraded | 14859 chars / No |
| Primary Risk | Post-bankruptcy restructuring provides a 'clean slate' balance sheet floor. $1.5B DoD backstop and emerging from Chapter 11 significantly reduce immediate insolvency risk, acting as a structural put floor despite low AltmanZ. |
| Tribunal Summary | PUT thesis supported by AltmanZ 0.36 and margin pressure, but thesis_kill_prob rises due to post-Ch11 restructuring floor and $1.5B government loan commitment which mitigates bankruptcy risk. Stock is a 'zombie' with state backing, not a free-fall. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-07)
- **Action:** `CLEAN_SHORT` | **Signal Hubs:** [[HUB_SIGNAL_CLEAN_SHORT]]
- **Sympathy Peers:** [[NVTS]], [[ON]], [[STM]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -3.32 | 46.17% | 9.72 | 0.7874 | 13.95% | -0.155 | None |

### PRO Anomalies
- **[medium] `analyst_called_it`:** WOLF rose 23.3% over the 5 sessions to Dec 3. Christopher Rolland at Susquehanna raised its price target to $25 on Oct 21, 35 days before the move began. Of the 1 firm that published a price target on WOLF in the 90 days before the move, 1 had revised upward, 0 had revised downward and 0 left targets unchanged.
- **[medium] `price_sentiment_divergence`:** WOLF price up 3.6% with lower than average volume (1.62M vs 2.80M average, 0.6x), weak move that may not be sustainable
- **[medium] `price_sentiment_divergence`:** WOLF price down 4.2% with lower than average volume (1.96M vs 2.77M average, 0.7x), weak move that may not be sustainable
<!-- STAGE5_END -->
