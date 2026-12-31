---
ticker: WDC
name: "Western Digital Corporation"
pillar: AI_INFRA
tier: NEUTRAL
net_score: 71.81
quant_composite_score: 85.91
market_cap: 134670185710.0
execution_sweet_spot: false
options_gate: "APPROVED"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "NORMAL"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 13.79
s5_sv_pct: 62.08
s5_dtc: 1.96
s5_pc_vol: 0.663
s5_em_5d_pct: 9.69
s5_div: 0.171
s5_wc_mat: 0.0
s5_updated: "2026-12-31"
tags:
- pillar/ai_infra
- mcap/mega_corridor
- tier/neutral
- gate/approved
- liquidity/normal
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 65895a79cb55559d7cf7b193199e841548c5dec76faad841632d2d74c83356c7
---

# Western Digital Corporation (WDC)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 71.81 / 85.91 |
| Market Cap | $134.67B (Sweet Spot $2B-$80B: No) |
| Price | 359.77 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | NORMAL / THIN_SHORT_WING |
| Bull / Bear Edge | 0.894 / 0.126 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.7141 / 0.7215 / 0.990 |
| Primary 0.45d Spread / OI / DTE | 9.09% / 146 / 50 |
| 25d Skew Norm / 5d Delta | 0.0613 / N/A |
| 25d Call Wing (Spread / OI) | 60.79% / 158.0 |
| 25d Put Wing (Spread / OI) | 12.46% / 179.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-04 (days: 35, tag: PRE_EARNINGS_RUNUP)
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
## Stage 5: Live Signal Telemetry (2026-12-31)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]] | [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[SNDK]], [[STX]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 13.79 | 62.08% | 1.96 | 0.6627 | 9.69% | 0.1708 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[SNDK]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $569.50 was 61% above WDC's recorded price of $352.82 (24 analysts)
- **[medium] `short_volume_ratio_spike`:** Short selling pressure on WDC surged to 39% of volume, well above its 20-day avg of 23%
- **[medium] `short_volume_ratio_spike`:** Short selling pressure on WDC surged to 36% of volume, well above its 20-day avg of 21%

### Active Narratives
- Micron, Sandisk and Western Digital Slide About 7% as Election and Memory-Demand Worries Hit Storage Stocks *(sent=-0.4230769230769231)*
<!-- STAGE5_END -->
