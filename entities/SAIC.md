---
ticker: SAIC
name: "Science Applications International Corporation"
pillar: DEFENSE
tier: NEUTRAL
net_score: 83.39
quant_composite_score: 91.69
market_cap: 6397605731.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -4.01
s5_sv_pct: 79.95
s5_dtc: 5.93
s5_pc_vol: null
s5_em_5d_pct: 4.4
s5_div: null
s5_wc_mat: 0.0
s5_updated: "2026-12-24"
tags:
- pillar/defense
- etf/jedi
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
wiki_state_hash: a1e7e4f5dc34c98402a5814a7a85d0259370ebad3e1e95ab7b34779fd2a2ab25
---

# Science Applications International Corporation (SAIC)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 83.39 / 91.69 |
| Market Cap | $6.40B (Sweet Spot $2B-$80B: Yes) |
| Price | 152.44 |
| Options Gate / Structure | NOTE_LOW_LIQ / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 1.052 / 0.031 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.3316 / 0.5623 / 0.590 |
| Primary 0.45d Spread / OI / DTE | 53.85% / 4 / 57 |
| 25d Skew Norm / 5d Delta | -0.0277 / -0.2032 |
| 25d Call Wing (Spread / OI) | 108.26% / 11.0 |
| 25d Put Wing (Spread / OI) | 139.39% / 6.0 |
| Risk Note |  | convexity_gate: spread 53.8%; OI 4 < 100 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: JEDI (1.43%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-12-14 / CALL |
| Triage / Kill Risk / Score Adj | FAIL / 52% / -8.0 |
| 10-K Corpus / Degraded | 13257 chars / No |
| Primary Risk | 98% Gov revenue concentration creates binary risk. CRs and budget delays can stall awards. Margin step-down in Q4 noted by CFO, contradicting 'healthy cash' spin. |
| Tribunal Summary | SAIC is a pure-play Gov contractor (98% rev). Bull trap risk stems from binary budget/CR exposure and high customer concentration. CFO guidance admits margin step-down in Q4, contradicting CEO's 'strong margin performance' spin. No dilution, but execution risk is high. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-24)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[CACI]], [[LDOS]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -4.01 | 79.95% | 5.93 | None | 4.4% | None | 0.0 |

### PRO Anomalies
- **[medium] `short_volume_ratio_spike`:** Short selling pressure on SAIC surged to 36% of volume, well above its 20-day avg of 24%
- **[medium] `volume_drop_anomaly`:** SAIC shows unusual volume drop: 342.13K vs 711.61K average (0.5x normal), indicating decreased interest or consolidation phase
- **[high] `mentions_3std_deviation`:** SAIC Mentions is significantly above, 4.0 standard deviations above baseline (current: 3.00, baseline: 1.25)
<!-- STAGE5_END -->
