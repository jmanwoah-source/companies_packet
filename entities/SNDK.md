---
ticker: SNDK
name: "Sandisk Corporation"
pillar: AI_INFRA
tier: GOLDEN
net_score: 93.6
quant_composite_score: 96.8
market_cap: 116631754900.0
execution_sweet_spot: false
options_gate: "NOTE_CONVEXITY"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "TIGHT"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 2.56
s5_sv_pct: 44.61
s5_dtc: 1.0
s5_pc_vol: 0.543
s5_em_5d_pct: 15.05
s5_div: 0.028
s5_wc_mat: null
s5_updated: "2026-12-07"
tags:
- pillar/ai_infra
- mcap/mega_corridor
- tier/golden
- gate/note_convexity
- liquidity/tight
- signal/skew_extreme
wiki_state_hash: 232a892f6000334628a06b8b974e843290f12950ad23ba69987cd7b628995572
---

# Sandisk Corporation (SNDK)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | GOLDEN |
| Net Score / Quant Composite | 93.60 / 96.80 |
| Market Cap | $116.63B (Sweet Spot $2B-$80B: No) |
| Price | 102.46 |
| Options Gate / Structure | NOTE_CONVEXITY / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | TIGHT / THIN_SHORT_WING |
| Bull / Bear Edge | 1.449 / 0.000 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.9924 / 1.3477 / 0.736 |
| Primary 0.45d Spread / OI / DTE | 4.26% / 84 / 46 |
| 25d Skew Norm / 5d Delta | 0.0503 / -0.0353 |
| 25d Call Wing (Spread / OI) | 13.04% / 143.0 |
| 25d Put Wing (Spread / OI) | 7.02% / 30.0 |
| Risk Note |  | convexity_gate: OI 84 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-04 (days: 59, tag: CLEAN_WINDOW)
- Constituent ETFs: None

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-12-05 / CALL |
| Triage / Kill Risk / Score Adj | PASS / 15% / +5.0 |
| 10-K Corpus / Degraded | 9330 chars / No |
| Primary Risk | Fortress balance sheet (Z=14.43), high margins (85.1%), strong FCF. No dilution or inventory stall. MFI 70.6 is overbought but not a kill signal. |
| Tribunal Summary | MFI 70.6 indicates overbought conditions, but fortress balance sheet and strong AI-driven demand narrative support the call thesis. Thin short wing is a risk, but fundamentals are pristine. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-07)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[STX]], [[WDC]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 2.56 | 44.61% | 1.0 | 0.5429 | 15.05% | 0.0278 | None |

### PRO Anomalies
- **[medium] `options_pc_ratio_extreme`:** SNDK put/call volume ratio fell to the 3rd percentile of its 1-year range (0.54): call activity is unusually dominant relative to this stock's own history.
- **[medium] `short_volume_ratio_spike`:** Short selling pressure on SNDK surged to 23% of volume, well above its 20-day avg of 15%
- **[medium] `sentiment_price_divergence`:** SNDK sentiment reads bullish (0.30) while the share price fell 10.9% on Dec 6

### Active Narratives
- Micron Shifts NAND Production From Mobile Phones to Data-Center SSDs *(sent=-0.07142857142857142)*
- US Stock Futures Rise as Tech Extends Rebound; Tesla and SpaceX in Focus on Merger Report *(sent=0.8)*
<!-- STAGE5_END -->
