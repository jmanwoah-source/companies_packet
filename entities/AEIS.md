---
ticker: AEIS
name: "Advanced Energy Industries, Inc."
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: 27.61
quant_composite_score: 63.81
market_cap: 8972428485.0
execution_sweet_spot: true
options_gate: "NOTE_CONVEXITY"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -31.78
s5_sv_pct: 42.38
s5_dtc: 1.77
s5_pc_vol: 0.222
s5_em_5d_pct: 9.83
s5_div: null
s5_wc_mat: 0.0
s5_updated: "2026-12-08"
tags:
- pillar/energy_materials
- etf/grid
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_convexity
- liquidity/thin_risk
- signal/skew_extreme
wiki_state_hash: f6cae28ad828c7b26ae33fced57d196986138ec2b8abc46e4ff4cfc76fd91417
---

# Advanced Energy Industries, Inc. (AEIS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 27.61 / 63.81 |
| Market Cap | $8.97B (Sweet Spot $2B-$80B: Yes) |
| Price | 221.64 |
| Options Gate / Structure | NOTE_CONVEXITY / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.667 / 0.426 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.7080 / 0.9446 / 0.750 |
| Primary 0.45d Spread / OI / DTE | 14.05% / 28 / 38 |
| 25d Skew Norm / 5d Delta | 0.1000 / -0.0321 |
| 25d Call Wing (Spread / OI) | 64.29% / 51.0 |
| 25d Put Wing (Spread / OI) | 47.06% / 23.0 |
| Risk Note |  | convexity_gate: OI 28 < 100 |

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
## Stage 5: Live Signal Telemetry (2026-12-08)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[MKSI]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -31.78 | 42.38% | 1.77 | 0.2215 | 9.83% | None | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $383.58 was 81% above AEIS's recorded price of $211.20 (12 analysts)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on AEIS surged to 71% of volume, well above its 20-day avg of 22%
- **[medium] `price_sentiment_divergence`:** AEIS price down 4.7% with lower than average volume (354.68K vs 579.56K average, 0.6x), weak move that may not be sustainable
<!-- STAGE5_END -->
