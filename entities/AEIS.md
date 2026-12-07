---
ticker: AEIS
name: "Advanced Energy Industries, Inc."
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: 66.75
quant_composite_score: 83.38
market_cap: 8972428485.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 7.71
s5_sv_pct: 52.82
s5_dtc: 1.77
s5_pc_vol: 0.16
s5_em_5d_pct: 9.35
s5_div: null
s5_wc_mat: 0.0
s5_updated: "2026-12-07"
tags:
- pillar/energy_materials
- etf/grid
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: 4515706c6d40120254f0f38cae9698f0efd495601e0566105a60e2bc4b8639bf
---

# Advanced Energy Industries, Inc. (AEIS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 66.75 / 83.38 |
| Market Cap | $8.97B (Sweet Spot $2B-$80B: Yes) |
| Price | 221.64 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 1.018 / 0.332 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.7032 / 0.9446 / 0.744 |
| Primary 0.45d Spread / OI / DTE | 18.75% / 28 / 39 |
| 25d Skew Norm / 5d Delta | 0.0657 / -0.0664 |
| 25d Call Wing (Spread / OI) | 57.58% / 51.0 |
| 25d Put Wing (Spread / OI) | 40.00% / 23.0 |
| Risk Note |  | convexity_gate: spread 18.8%; OI 28 < 100 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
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
## Stage 5: Live Signal Telemetry (2026-12-07)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[MKSI]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 7.71 | 52.82% | 1.77 | 0.1604 | 9.35% | None | 0.0 |

### PRO Anomalies
- **[medium] `sentiment_price_divergence`:** AEIS sentiment reads bullish (0.50) while the share price fell 6.2% on Dec 4
- **[medium] `analyst_target_divergence`:** Analyst mean target $383.58 was 73% above AEIS's recorded price of $221.64 (12 analysts)
- **[medium] `sentiment_price_divergence`:** AEIS sentiment reads bullish (0.17) while the share price fell 2.4% on Dec 2
<!-- STAGE5_END -->
