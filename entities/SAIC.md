---
ticker: SAIC
name: "Science Applications International Corporation"
pillar: DEFENSE
tier: NEUTRAL
net_score: 84.84
quant_composite_score: 92.42
market_cap: 6205392177.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -4.01
s5_sv_pct: 61.69
s5_dtc: 3.05
s5_pc_vol: 0.0
s5_em_5d_pct: 5.16
s5_div: null
s5_wc_mat: 0.0
s5_updated: "2026-12-29"
tags:
- pillar/defense
- etf/jedi
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
wiki_state_hash: e3b083e68be62a697f6bd9a5c1ff945687e7355db2f2b8d9d07fa2e0ced0f3bb
---

# Science Applications International Corporation (SAIC)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 84.84 / 92.42 |
| Market Cap | $6.21B (Sweet Spot $2B-$80B: Yes) |
| Price | 147.86 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 1.123 / 0.060 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.3286 / 0.5528 / 0.594 |
| Primary 0.45d Spread / OI / DTE | 59.26% / 4 / 52 |
| 25d Skew Norm / 5d Delta | 0.0073 / 0.0350 |
| 25d Call Wing (Spread / OI) | 151.40% / 11.0 |
| 25d Put Wing (Spread / OI) | 118.70% / 7.0 |
| Risk Note |  | convexity_gate: spread 59.3%; OI 4 < 100 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: JEDI (1.38%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-12-14 / CALL |
| Triage / Kill Risk / Score Adj | FAIL / 52% / -8.0 |
| 10-K Corpus / Degraded | 13257 chars / No |
| Primary Risk | 98% Gov revenue concentration creates binary risk. CRs and budget delays can stall awards. Margin step-down in Q4 noted by CFO, contradicting 'healthy cash' spin. |
| Tribunal Summary | SAIC is a pure-play Gov contractor (98% rev). Bull trap risk stems from binary budget/CR exposure and high customer concentration. CFO guidance admits margin step-down in Q4, contradicting CEO's 'strong margin performance' spin. No dilution, but execution risk is high. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-29)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[CACI]], [[LDOS]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -4.01 | 61.69% | 3.05 | 0.0 | 5.16% | None | 0.0 |

### PRO Anomalies
- **[medium] `volume_drop_anomaly`:** SAIC shows unusual volume drop: 232.96K vs 517.13K average (0.5x normal), indicating decreased interest or consolidation phase
- **[medium] `short_volume_ratio_spike`:** Short selling pressure on SAIC surged to 36% of volume, well above its 20-day avg of 24%
- **[high] `volume_drop_anomaly`:** SAIC shows unusual volume drop: 130.37K vs 603.69K average (0.2x normal), indicating decreased interest or consolidation phase
<!-- STAGE5_END -->
