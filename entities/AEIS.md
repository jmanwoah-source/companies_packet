---
ticker: AEIS
name: "Advanced Energy Industries, Inc."
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: 4.35
quant_composite_score: 52.17
market_cap: 8499598830.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 4.01
s5_sv_pct: 46.07
s5_dtc: 2.8
s5_pc_vol: 0.009
s5_em_5d_pct: 9.35
s5_div: 0.058
s5_wc_mat: 0.0
s5_updated: "2026-12-14"
tags:
- pillar/energy_materials
- etf/grid
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: a8afbd366ba0448a130b70604b3e8b049615d0fa12efaf736e44f3d33b432056
---

# Advanced Energy Industries, Inc. (AEIS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 4.35 / 52.17 |
| Market Cap | $8.50B (Sweet Spot $2B-$80B: Yes) |
| Price | 209.96 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.604 / 0.567 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.6749 / 0.8503 / 0.794 |
| Primary 0.45d Spread / OI / DTE | 27.35% / 28 / 32 |
| 25d Skew Norm / 5d Delta | 0.0530 / -0.0470 |
| 25d Call Wing (Spread / OI) | 59.83% / 32.0 |
| 25d Put Wing (Spread / OI) | 43.97% / 23.0 |
| Risk Note |  | convexity_gate: spread 27.4%; OI 28 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-10 (days: 58, tag: CLEAN_WINDOW)
- Constituent ETFs: GRID (0.04%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-07T02:09Z / NONE |
| Triage / Kill Risk / Score Adj | N/A / 35% / N/A |
| 10-K Corpus / Degraded | 415 chars / No |
| Customer Concentration | 10.0% |
| Primary Risk | The primary structural risk is the absence of explicit customer concentration or backlog data in the provided corpus, which prevents verification of the 'qualification ramp' de-risking rule (Rule b), leaving the thesis exposed to unverified customer dependency despite strong financial fortress metri |
| Tribunal Summary | The bear case relies on the opacity of the customer base, as the sliced 10-K contains no Item 8 notes on major customers or concentration, forcing a default assumption of low concentration that may mask hidden dependencies. While the engine signals show a robust financial fortress with an Altman Z of 4.88 and positive gross margin momentum (+38.83 bps QoQ), the lack of backlog or deferred revenue growth evidence (only +6.43% QoQ) in the text prevents confirming the S-curve ramp narrative. The 4.76% YoY share count growth is manageable and not flagged as a dilution kill, but without visible RPO |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-14)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[MKSI]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 4.01 | 46.07% | 2.8 | 0.0087 | 9.35% | 0.0583 | 0.0 |

### PRO Anomalies
- **[high] `options_pc_ratio_extreme`:** AEIS put/call volume ratio fell to the 1st percentile of its 1-year range (0.01): call activity is unusually dominant relative to this stock's own history.
- **[medium] `analyst_target_divergence`:** Analyst mean target $380.67 was 81% above AEIS's recorded price of $209.96 (12 analysts)
- **[high] `options_pc_ratio_extreme`:** AEIS put/call volume ratio fell to the 1st percentile of its 1-year range (0.01): call activity is unusually dominant relative to this stock's own history.
<!-- STAGE5_END -->
