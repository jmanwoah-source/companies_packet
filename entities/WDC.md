---
ticker: WDC
name: "Western Digital Corporation"
pillar: AI_INFRA
tier: NEUTRAL
net_score: 64.53
quant_composite_score: 82.27
market_cap: 134670185710.0
execution_sweet_spot: false
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: "NORMAL"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -3.49
s5_sv_pct: 61.02
s5_dtc: 1.96
s5_pc_vol: 0.856
s5_em_5d_pct: 8.39
s5_div: -0.044
s5_wc_mat: 0.0
s5_updated: "2026-12-25"
tags:
- pillar/ai_infra
- mcap/mega_corridor
- tier/neutral
- gate/approved
- liquidity/normal
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: f1ea77ce99681657dafd0b480cb85a6a04baacd6ef39f30dd228fbbf959f7b05
---

# Western Digital Corporation (WDC)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 64.53 / 82.27 |
| Market Cap | $134.67B (Sweet Spot $2B-$80B: No) |
| Price | 359.77 |
| Options Gate / Structure | APPROVED / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | NORMAL / THIN_SHORT_WING |
| Bull / Bear Edge | 0.867 / 0.215 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.6376 / 0.8244 / 0.773 |
| Primary 0.45d Spread / OI / DTE | 11.11% / 265 / 57 |
| 25d Skew Norm / 5d Delta | 0.0662 / 0.0758 |
| 25d Call Wing (Spread / OI) | 11.70% / 1417.0 |
| 25d Put Wing (Spread / OI) | 12.27% / 44.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-04 (days: 40, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-25)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[SNDK]], [[STX]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -3.49 | 61.02% | 1.96 | 0.8563 | 8.39% | -0.0441 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[STX]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $569.50 was 58% above WDC's recorded price of $359.77 (24 analysts)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on WDC surged to 44% of volume, well above its 20-day avg of 18%
- **[medium] `volume_drop_anomaly`:** WDC shows unusual volume drop: 2.78M vs 6.20M average (0.4x normal), indicating decreased interest or consolidation phase

### Active Narratives
- Micron, Sandisk and Western Digital Slide About 7% as Election and Memory-Demand Worries Hit Storage Stocks *(sent=-0.4230769230769231)*
<!-- STAGE5_END -->
