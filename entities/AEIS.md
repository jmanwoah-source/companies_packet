---
ticker: AEIS
name: "Advanced Energy Industries, Inc."
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: -15.46
quant_composite_score: 42.27
market_cap: 8855840351.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "RICH_VOL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -28.1
s5_sv_pct: 49.27
s5_dtc: 3.28
s5_pc_vol: 0.58
s5_em_5d_pct: 7.84
s5_div: -0.007
s5_wc_mat: 0.0
s5_updated: "2026-12-30"
tags:
- pillar/energy_materials
- etf/grid
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: d166ee9f1db023faea945d71cd43f1a1eb053e0ac2c225538775427a52876aef
---

# Advanced Energy Industries, Inc. (AEIS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -15.46 / 42.27 |
| Market Cap | $8.86B (Sweet Spot $2B-$80B: Yes) |
| Price | 218.76 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.297 / 0.430 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / RICH_VOL |
| IV 45d / RV 20d / Vol Ratio | 0.6438 / 0.5404 / 1.191 |
| Primary 0.45d Spread / OI / DTE | 21.78% / 2 / 51 |
| 25d Skew Norm / 5d Delta | 0.0638 / 0.0173 |
| 25d Call Wing (Spread / OI) | 44.44% / 0.0 |
| 25d Put Wing (Spread / OI) | 26.00% / 11.0 |
| Risk Note |  | convexity_gate: spread 21.8%; OI 2 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-10 (days: 42, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-30)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[MKSI]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -28.1 | 49.27% | 3.28 | 0.5804 | 7.84% | -0.0074 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $361.92 was 66% above AEIS's recorded price of $217.90 (12 analysts)
- **[medium] `options_pc_ratio_extreme`:** AEIS put/call volume ratio fell to the 2nd percentile of its 1-year range (0.02): call activity is unusually dominant relative to this stock's own history.
- **[high] `volume_drop_anomaly`:** AEIS shows unusual volume drop: 111.23K vs 500.91K average (0.2x normal), indicating decreased interest or consolidation phase
<!-- STAGE5_END -->
