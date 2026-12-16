---
ticker: AEIS
name: "Advanced Energy Industries, Inc."
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: 15.34
quant_composite_score: 57.67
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
s5_d30: -17.59
s5_sv_pct: 43.01
s5_dtc: 2.8
s5_pc_vol: 0.312
s5_em_5d_pct: 9.49
s5_div: 0.066
s5_wc_mat: 0.0
s5_updated: "2026-12-16"
tags:
- pillar/energy_materials
- etf/grid
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: 8c75e60920150f15180e4ed2977eb1745e4f555f7738b49322dd897824e1f667
---

# Advanced Energy Industries, Inc. (AEIS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 15.34 / 57.67 |
| Market Cap | $8.50B (Sweet Spot $2B-$80B: Yes) |
| Price | 209.96 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.696 / 0.565 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.6650 / 0.8244 / 0.807 |
| Primary 0.45d Spread / OI / DTE | 32.00% / 64 / 30 |
| 25d Skew Norm / 5d Delta | 0.0395 / -0.0394 |
| 25d Call Wing (Spread / OI) | 68.80% / 55.0 |
| 25d Put Wing (Spread / OI) | 56.25% / 31.0 |
| Risk Note |  | convexity_gate: spread 32.0%; OI 64 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-10 (days: 56, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-16)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[MKSI]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -17.59 | 43.01% | 2.8 | 0.3117 | 9.49% | 0.0656 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $375.25 was 79% above AEIS's recorded price of $208.54 (12 analysts)
- **[medium] `options_skew_extreme`:** AEIS 25-delta skew steepened to the 97th percentile of its 1-year range: demand for downside protection is unusually strong.
- **[high] `options_pc_ratio_extreme`:** AEIS put/call volume ratio fell to the 1st percentile of its 1-year range (0.01): call activity is unusually dominant relative to this stock's own history.
<!-- STAGE5_END -->
