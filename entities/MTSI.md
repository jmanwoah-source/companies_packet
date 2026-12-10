---
ticker: MTSI
name: "MACOM Technology Solutions Holdings, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 4.18
quant_composite_score: 52.09
market_cap: 17380864659.0
execution_sweet_spot: true
options_gate: "NOTE_CONVEXITY"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -13.56
s5_sv_pct: 41.98
s5_dtc: 1.71
s5_pc_vol: 7.0
s5_em_5d_pct: 10.65
s5_div: null
s5_wc_mat: null
s5_updated: "2026-12-10"
tags:
- pillar/semi_subsystems
- etf/xsd
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_convexity
- liquidity/thin_risk
wiki_state_hash: f4ee49eb86c3a755e1d1f6a3264f38b73715d8e4048e8bd1f81da6c86d7b34a1
---

# MACOM Technology Solutions Holdings, Inc. (MTSI)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 4.18 / 52.09 |
| Market Cap | $17.38B (Sweet Spot $2B-$80B: Yes) |
| Price | 226.35 |
| Options Gate / Structure | NOTE_CONVEXITY / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.457 / 0.421 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.7820 / 1.1828 / 0.661 |
| Primary 0.45d Spread / OI / DTE | 16.31% / 51 / 36 |
| 25d Skew Norm / 5d Delta | 0.0786 / N/A |
| 25d Call Wing (Spread / OI) | 30.07% / 17.0 |
| 25d Put Wing (Spread / OI) | 30.05% / 2.0 |
| Risk Note |  | convexity_gate: OI 51 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-04 (days: 56, tag: CLEAN_WINDOW)
- Constituent ETFs: XSD (2.45%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-09 / N/A |
| Triage / Kill Risk / Score Adj | N/A / 0% / N/A |
| 10-K Corpus / Degraded | 0 chars / No |
| Customer Concentration | unknown% |
| WIP Inventory Stall | Yes — low |
| Primary Risk | none |
| Tribunal Summary | A=73 B=58 C=95 fin=78 mc=16112732482 kill=0% MODERATE_BULL |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-10)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[CRDO]], [[MXL]], [[SMTC]], [[SWKS]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -13.56 | 41.98% | 1.71 | 7.0 | 10.65% | None | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $322.63 was 40% above MTSI's recorded price of $229.32 (16 analysts)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on MTSI surged to 88% of volume, well above its 20-day avg of 12%
- **[medium] `price_sentiment_divergence`:** MTSI price up 4.2% with significantly lower volume (732.70K vs 1.54M average, 0.5x), weak move that may not be sustainable
<!-- STAGE5_END -->
