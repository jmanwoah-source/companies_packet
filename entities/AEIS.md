---
ticker: AEIS
name: "Advanced Energy Industries, Inc."
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: -10.15
quant_composite_score: 44.92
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
s5_d30: -5.47
s5_sv_pct: 63.26
s5_dtc: 3.28
s5_pc_vol: 0.151
s5_em_5d_pct: 8.32
s5_div: -0.042
s5_wc_mat: 0.0
s5_updated: "2026-12-31"
tags:
- pillar/energy_materials
- etf/grid
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: d0348140a67a092a6beaf21da5be88b1f47d91fffd1be92599b3f913aa50579d
---

# Advanced Energy Industries, Inc. (AEIS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -10.15 / 44.92 |
| Market Cap | $8.86B (Sweet Spot $2B-$80B: Yes) |
| Price | 218.76 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.327 / 0.413 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / RICH_VOL |
| IV 45d / RV 20d / Vol Ratio | 0.6513 / 0.4859 / 1.341 |
| Primary 0.45d Spread / OI / DTE | 20.00% / 2 / 50 |
| 25d Skew Norm / 5d Delta | 0.0986 / N/A |
| 25d Call Wing (Spread / OI) | 40.00% / 27.0 |
| 25d Put Wing (Spread / OI) | 24.15% / 11.0 |
| Risk Note |  | convexity_gate: spread 20.0%; OI 2 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-10 (days: 41, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-31)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[MKSI]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -5.47 | 63.26% | 3.28 | 0.1515 | 8.32% | -0.0424 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $361.92 was 68% above AEIS's recorded price of $214.95 (12 analysts)
- **[medium] `options_pc_ratio_extreme`:** AEIS put/call volume ratio fell to the 2nd percentile of its 1-year range (0.02): call activity is unusually dominant relative to this stock's own history.
- **[high] `volume_drop_anomaly`:** AEIS shows unusual volume drop: 111.23K vs 500.91K average (0.2x normal), indicating decreased interest or consolidation phase
<!-- STAGE5_END -->
