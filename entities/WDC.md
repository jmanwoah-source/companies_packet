---
ticker: WDC
name: "Western Digital Corporation"
pillar: AI_INFRA
tier: NEUTRAL
net_score: 69.59
quant_composite_score: 84.79
market_cap: 118151311720.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "OK"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -7.6
s5_sv_pct: 44.34
s5_dtc: 2.25
s5_pc_vol: 0.599
s5_em_5d_pct: 10.86
s5_div: 0.149
s5_wc_mat: 0.0
s5_updated: "2026-12-09"
tags:
- pillar/ai_infra
- mcap/mega_corridor
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 2099c43018c3dd79602196e580fcb9c23ae4c0d4284a1f297533dfdb73e463fd
---

# Western Digital Corporation (WDC)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 69.59 / 84.79 |
| Market Cap | $118.15B (Sweet Spot $2B-$80B: No) |
| Price | 315.64 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / OK |
| Bull / Bear Edge | 0.916 / 0.186 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.7362 / 1.0058 / 0.732 |
| Primary 0.45d Spread / OI / DTE | 44.63% / 701 / 37 |
| 25d Skew Norm / 5d Delta | 0.1122 / 0.0505 |
| 25d Call Wing (Spread / OI) | 14.56% / 3575.0 |
| 25d Put Wing (Spread / OI) | 17.53% / 1738.0 |
| Risk Note |  | convexity_gate: spread 44.6% |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-04 (days: 57, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-09)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[SNDK]], [[STX]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -7.6 | 44.34% | 2.25 | 0.5987 | 10.86% | 0.149 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[SNDK]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $569.50 was 90% above WDC's recorded price of $298.52 (24 analysts)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on WDC surged to 82% of volume, well above its 20-day avg of 16%
- **[high] `short_volume_ratio_spike`:** Short selling pressure on WDC surged to 115% of volume, well above its 20-day avg of 16%

### Active Narratives
- Micron, Sandisk and Western Digital Slide About 7% as Election and Memory-Demand Worries Hit Storage Stocks *(sent=-0.4230769230769231)*
<!-- STAGE5_END -->
