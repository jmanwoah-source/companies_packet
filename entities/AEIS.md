---
ticker: AEIS
name: "Advanced Energy Industries, Inc."
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: -19.93
quant_composite_score: 40.03
market_cap: 9402752050.0
execution_sweet_spot: true
options_gate: "NOTE_CONVEXITY"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -5.53
s5_sv_pct: 68.39
s5_dtc: 2.8
s5_pc_vol: 1.351
s5_em_5d_pct: 8.73
s5_div: 0.087
s5_wc_mat: 0.0
s5_updated: "2026-12-18"
tags:
- pillar/energy_materials
- etf/grid
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_convexity
- liquidity/thin_risk
- signal/skew_extreme
wiki_state_hash: ba2bf899412e384a6654dbaa9dead1fb3585bed2d49e999c0816572d0eb1fe46
---

# Advanced Energy Industries, Inc. (AEIS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -19.93 / 40.03 |
| Market Cap | $9.40B (Sweet Spot $2B-$80B: Yes) |
| Price | 232.27 |
| Options Gate / Structure | NOTE_CONVEXITY / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.517 / 0.689 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.6165 / 0.8626 / 0.715 |
| Primary 0.45d Spread / OI / DTE | 17.07% / 0 / 60 |
| 25d Skew Norm / 5d Delta | 0.0955 / 0.0560 |
| 25d Call Wing (Spread / OI) | 25.15% / 0.0 |
| 25d Put Wing (Spread / OI) | 16.43% / 0.0 |
| Risk Note |  | convexity_gate: OI 0 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-10 (days: 51, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-18)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[MKSI]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -5.53 | 68.39% | 2.8 | 1.3505 | 8.73% | 0.0875 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $364.42 was 56% above AEIS's recorded price of $232.56 (12 analysts)
- **[medium] `sentiment_price_divergence`:** AEIS sentiment reads bearish (-0.27) while the share price rose 6.1% on Dec 17
- **[medium] `price_sentiment_divergence`:** AEIS price up 6.1% with significantly lower volume (0 vs 522.47K average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
