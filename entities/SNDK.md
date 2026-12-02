---
ticker: SNDK
name: "Sandisk Corporation"
pillar: AI_INFRA
tier: GOLDEN
net_score: 78.52
quant_composite_score: 89.26
market_cap: 97166568400.0
execution_sweet_spot: false
options_gate: "NOTE_CONVEXITY"
conv_flag: "NO_DATA"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "UNKNOWN"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -12.57
s5_sv_pct: 36.2
s5_dtc: 1.0
s5_pc_vol: 0.397
s5_em_5d_pct: 13.81
s5_div: 0.039
s5_wc_mat: null
s5_updated: "2026-12-02"
tags:
- pillar/ai_infra
- mcap/mega_corridor
- tier/golden
- gate/note_convexity
- signal/skew_extreme
wiki_state_hash: 29ddc2da9b87cc861e475834f0edfdbcc366a3ad57906bf9f68a31b3229525f1
---

# Sandisk Corporation (SNDK)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | GOLDEN |
| Net Score / Quant Composite | 78.52 / 89.26 |
| Market Cap | $97.17B (Sweet Spot $2B-$80B: No) |
| Price | 85.36 |
| Options Gate / Structure | NOTE_CONVEXITY / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / UNKNOWN |
| Bull / Bear Edge | 0.900 / 0.000 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / NO_DATA |
| IV 45d / RV 20d / Vol Ratio | N/A / N/A / N/A |
| Primary 0.45d Spread / OI / DTE | N/A / N/A / N/A |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | N/A / N/A |
| 25d Put Wing (Spread / OI) | N/A / N/A |
| Risk Note |  | convexity_gate: empty option chain |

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
## Stage 5: Live Signal Telemetry (2026-12-02)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[STX]], [[WDC]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -12.57 | 36.2% | 1.0 | 0.3969 | 13.81% | 0.0391 | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $238.92 sits 154% above current price $93.87 for SNDK (24 analysts)
- **[high] `options_pc_ratio_extreme`:** SNDK put/call volume ratio fell to the 0th percentile of its 1-year range (0.40): call activity is unusually dominant relative to this stock's own history.
- **[medium] `options_skew_extreme`:** SNDK 25-delta skew steepened to the 98th percentile of its 1-year range: demand for downside protection is unusually strong.

### Active Narratives
- DOJ Subpoenas Nvidia in China Chip-Smuggling Probes; SanDisk, Micron and Seagate Slip *(sent=-1.0)*
- US Stock Futures Rise as Tech Extends Rebound; Tesla and SpaceX in Focus on Merger Report *(sent=0.8)*
<!-- STAGE5_END -->
