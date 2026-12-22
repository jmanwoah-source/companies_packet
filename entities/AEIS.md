---
ticker: AEIS
name: "Advanced Energy Industries, Inc."
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: -13.02
quant_composite_score: 43.49
market_cap: 9402752050.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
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
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: 1efcbb74a4f639d23cdfe388c19fa23b652660a499c4fab5e934d4e7b98466ad
---

# Advanced Energy Industries, Inc. (AEIS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -13.02 / 43.49 |
| Market Cap | $9.40B (Sweet Spot $2B-$80B: Yes) |
| Price | 232.27 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.517 / 0.629 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.6357 / 0.7512 / 0.846 |
| Primary 0.45d Spread / OI / DTE | 21.66% / 3 / 59 |
| 25d Skew Norm / 5d Delta | 0.0882 / -0.0078 |
| 25d Call Wing (Spread / OI) | 32.26% / 0.0 |
| 25d Put Wing (Spread / OI) | 21.54% / 0.0 |
| Risk Note |  | convexity_gate: spread 21.7%; OI 3 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-10 (days: 50, tag: CLEAN_WINDOW)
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
