---
ticker: WDC
name: "Western Digital Corporation"
pillar: AI_INFRA
tier: NEUTRAL
net_score: 71.44
quant_composite_score: 85.72
market_cap: 118151311720.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -48.01
s5_sv_pct: 38.27
s5_dtc: 1.56
s5_pc_vol: 0.616
s5_em_5d_pct: 10.79
s5_div: 0.145
s5_wc_mat: 0.0
s5_updated: "2026-12-10"
tags:
- pillar/ai_infra
- mcap/mega_corridor
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: d84e778a378bd96af3fa1eb15f6671852c3249f7fd2a0919f2ec7e4f74cebac8
---

# Western Digital Corporation (WDC)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 71.44 / 85.72 |
| Market Cap | $118.15B (Sweet Spot $2B-$80B: No) |
| Price | 315.64 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.891 / 0.129 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.8111 / 1.0231 / 0.793 |
| Primary 0.45d Spread / OI / DTE | 41.60% / 540 / 36 |
| 25d Skew Norm / 5d Delta | 0.0112 / -0.0505 |
| 25d Call Wing (Spread / OI) | 23.83% / 1184.0 |
| 25d Put Wing (Spread / OI) | 44.76% / 1118.0 |
| Risk Note |  | convexity_gate: spread 41.6% |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-04 (days: 56, tag: CLEAN_WINDOW)
- Constituent ETFs: None

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-12-07 / CALL |
| Triage / Kill Risk / Score Adj | PASS / 15% / +5.0 |
| 10-K Corpus / Degraded | 15107 chars / No |
| Primary Risk | Fortress balance sheet (AltmanZ 18.67), strong margin expansion, clear HAMR catalyst, no dilution/churn risks identified in transcript. |
| Tribunal Summary | Bull trap risk is low. Strong execution, expanding margins, and clear AI/HAMR catalyst support CALL thesis. Thin short wing and low liquidity are structural risks but not fundamental killers. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-10)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[SNDK]], [[STX]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -48.01 | 38.27% | 1.56 | 0.6156 | 10.79% | 0.1452 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $569.50 was 80% above WDC's recorded price of $315.12 (24 analysts)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on WDC surged to 89% of volume, well above its 20-day avg of 16%
- **[medium] `options_skew_extreme`:** WDC 25-delta skew steepened to the 98th percentile of its 1-year range: demand for downside protection is unusually strong.

### Active Narratives
- Micron, Sandisk and Western Digital Slide About 7% as Election and Memory-Demand Worries Hit Storage Stocks *(sent=-0.4230769230769231)*
<!-- STAGE5_END -->
