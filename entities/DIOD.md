---
ticker: DIOD
name: "Diodes Incorporated"
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 1.65
quant_composite_score: 50.82
market_cap: 3677046379.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -26.25
s5_sv_pct: 54.41
s5_dtc: 4.86
s5_pc_vol: 0.333
s5_em_5d_pct: 9.28
s5_div: null
s5_wc_mat: 0.0
s5_updated: "2026-12-25"
tags:
- pillar/semi_subsystems
- etf/xsd
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: fc4b6f413840981d506ed18d5a969771a2cb41fbb9a0305ca0c7c5e49129368f
---

# Diodes Incorporated (DIOD)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 1.65 / 50.82 |
| Market Cap | $3.68B (Sweet Spot $2B-$80B: Yes) |
| Price | 80.46 |
| Options Gate / Structure | NOTE_LOW_LIQ / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.448 / 0.434 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.6996 / 0.7562 / 0.925 |
| Primary 0.45d Spread / OI / DTE | 38.36% / 500 / 57 |
| 25d Skew Norm / 5d Delta | 0.0536 / -0.0129 |
| 25d Call Wing (Spread / OI) | 88.29% / 5.0 |
| 25d Put Wing (Spread / OI) | 84.21% / 0.0 |
| Risk Note |  | convexity_gate: spread 38.4% |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-09 (days: 45, tag: CLEAN_WINDOW)
- Constituent ETFs: XSD (2.39%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-25)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[ALGM]], [[LFUS]], [[ON]], [[POWI]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -26.25 | 54.41% | 4.86 | 0.3333 | 9.28% | None | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $115.17 was 43% above DIOD's recorded price of $80.46 (6 analysts)
- **[high] `volume_drop_anomaly`:** DIOD shows unusual volume drop: 127.81K vs 461.25K average (0.3x normal), indicating decreased interest or consolidation phase
- **[medium] `price_sentiment_divergence`:** DIOD price down 5.7% with lower than average volume (320.05K vs 521.16K average, 0.6x), weak move that may not be sustainable
<!-- STAGE5_END -->
