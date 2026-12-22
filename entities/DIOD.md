---
ticker: DIOD
name: "Diodes Incorporated"
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 24.64
quant_composite_score: 62.32
market_cap: 3892751810.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 8.03
s5_sv_pct: 58.35
s5_dtc: 4.43
s5_pc_vol: 0.353
s5_em_5d_pct: 8.73
s5_div: 0.02
s5_wc_mat: 0.0
s5_updated: "2026-12-18"
tags:
- pillar/semi_subsystems
- etf/xsd
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: b1e3e4888bcc9dca965f93d998a4b84898148a90e822fa7bf247b043b877bbc9
---

# Diodes Incorporated (DIOD)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 24.64 / 62.32 |
| Market Cap | $3.89B (Sweet Spot $2B-$80B: Yes) |
| Price | 85.18 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.645 / 0.431 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.6805 / 0.9702 / 0.701 |
| Primary 0.45d Spread / OI / DTE | 46.15% / 0 / 59 |
| 25d Skew Norm / 5d Delta | 0.0697 / -0.0973 |
| 25d Call Wing (Spread / OI) | 93.75% / 5.0 |
| 25d Put Wing (Spread / OI) | 72.73% / 0.0 |
| Risk Note |  | convexity_gate: spread 46.2%; OI 0 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-09 (days: 49, tag: CLEAN_WINDOW)
- Constituent ETFs: XSD (2.68%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-18)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[ALGM]], [[LFUS]], [[ON]], [[POWI]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 8.03 | 58.35% | 4.43 | 0.3529 | 8.73% | 0.0197 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $115.17 was 33% above DIOD's recorded price of $86.53 (6 analysts)
- **[medium] `price_sentiment_divergence`:** DIOD price up 7.7% with significantly lower volume (0 vs 464.87K average, 0.0x), weak move that may not be sustainable
- **[medium] `short_volume_ratio_spike`:** Short selling pressure on DIOD surged to 28% of volume, well above its 20-day avg of 19%
<!-- STAGE5_END -->
