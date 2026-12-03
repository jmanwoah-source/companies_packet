---
ticker: SNDK
name: "Sandisk Corporation"
pillar: AI_INFRA
tier: GOLDEN
net_score: 85.4
quant_composite_score: 92.7
market_cap: 97166568400.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 29.24
s5_sv_pct: 45.2
s5_dtc: 1.0
s5_pc_vol: 0.411
s5_em_5d_pct: 13.2
s5_div: 0.13
s5_wc_mat: null
s5_updated: "2026-12-03"
tags:
- pillar/ai_infra
- mcap/mega_corridor
- tier/golden
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
wiki_state_hash: 3483652215fb311ced21916e7d8a8db328f1fd9a4db6189ddb408f9fbb34e87d
---

# Sandisk Corporation (SNDK)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | GOLDEN |
| Net Score / Quant Composite | 85.40 / 92.70 |
| Market Cap | $97.17B (Sweet Spot $2B-$80B: No) |
| Price | 85.36 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 1.080 / 0.000 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.9629 / 1.5638 / 0.616 |
| Primary 0.45d Spread / OI / DTE | 23.16% / 0 / 50 |
| 25d Skew Norm / 5d Delta | 0.0856 / 0.0021 |
| 25d Call Wing (Spread / OI) | 50.00% / 0.0 |
| 25d Put Wing (Spread / OI) | 43.75% / 0.0 |
| Risk Note |  | convexity_gate: spread 23.2%; OI 0 < 100 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: None

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-28 / CALL |
| Triage / Kill Risk / Score Adj | PASS / 15% / +5.0 |
| 10-K Corpus / Degraded | 7958 chars / No |
| Primary Risk | No bull traps found. Fortress balance sheet (Z=12.91), strong margins, AI tailwinds, and post-spin operational clarity support CALL thesis. |
| Tribunal Summary | Risk is low. Post-spin integration is complete. High margins and strong cash flow support valuation. No dilution or customer concentration risks identified in the provided materials. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-03)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[STX]], [[WDC]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 29.24 | 45.2% | 1.0 | 0.4108 | 13.2% | 0.1298 | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $238.92 sat 165% above SNDK's price of $90.07 when this signal was computed (24 analysts)
- **[medium] `short_volume_ratio_spike`:** Short selling pressure on SNDK surged to 23% of volume, well above its 20-day avg of 15%
- **[high] `options_pc_ratio_extreme`:** SNDK put/call volume ratio fell to the 1st percentile of its 1-year range (0.41): call activity is unusually dominant relative to this stock's own history.

### Active Narratives
- DOJ Subpoenas Nvidia in China Chip-Smuggling Probes; SanDisk, Micron and Seagate Slip *(sent=-1.0)*
- US Stock Futures Rise as Tech Extends Rebound; Tesla and SpaceX in Focus on Merger Report *(sent=0.8)*
<!-- STAGE5_END -->
