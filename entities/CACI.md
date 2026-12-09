---
ticker: CACI
name: "CACI International Inc"
pillar: DEFENSE
tier: NEUTRAL
net_score: 38.44
quant_composite_score: 69.22
market_cap: 15849674126.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 4.01
s5_sv_pct: 51.62
s5_dtc: 4.36
s5_pc_vol: 0.209
s5_em_5d_pct: 5.64
s5_div: -0.105
s5_wc_mat: null
s5_updated: "2026-12-09"
tags:
- pillar/defense
- etf/jedi
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
wiki_state_hash: 92e5ab889039ae5c7157bbf1635b0ba65e34c228bd57d11e4862b353c7a7e628
---

# CACI International Inc (CACI)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 38.44 / 69.22 |
| Market Cap | $15.85B (Sweet Spot $2B-$80B: Yes) |
| Price | 713.57 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.678 / 0.333 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.4023 / 0.3734 / 1.077 |
| Primary 0.45d Spread / OI / DTE | 21.09% / 9 / 37 |
| 25d Skew Norm / 5d Delta | 0.0211 / N/A |
| 25d Call Wing (Spread / OI) | 48.56% / 7.0 |
| 25d Put Wing (Spread / OI) | 48.28% / 2.0 |
| Risk Note |  | convexity_gate: spread 21.1%; OI 9 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-20 (days: 42, tag: CLEAN_WINDOW)
- Constituent ETFs: JEDI (1.30%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-04T13:02Z / NONE |
| Triage / Kill Risk / Score Adj | N/A / 65% / N/A |
| 10-K Corpus / Degraded | 14000 chars / No |
| Customer Concentration | 95.6% |
| Primary Risk | Extreme structural dependency on a single sovereign customer (95.6% federal) with 53.6% concentrated in the Department of War, creating a binary kill vector if budgetary reallocation or debarment occurs, which cannot be de-risked by backlog due to the lack of commercial diversification. |
| Tribunal Summary | CACI is not a diversified tech firm but a leveraged bet on the U.S. federal defense budget, with 95.6% of revenue derived from the government and over half tied to the Department of War. The 10-K explicitly flags that changes in budgetary priorities, continuing resolutions, or debarment would materially and adversely affect the business, creating a single-point-of-failure risk that no amount of backlog can mitigate if the sovereign customer shifts spending. While the GFY27 PBR proposes increased defense spending, the reliance on annual appropriations and reconciliation bills introduces signifi |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-09)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[LDOS]], [[TLS]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 4.01 | 51.62% | 4.36 | 0.209 | 5.64% | -0.1054 | None |

### PRO Anomalies
- **[medium] `sentiment_price_divergence`:** CACI sentiment reads bullish (0.60) while the share price fell 0.5% on Dec 8
- **[high] `short_volume_ratio_spike`:** Short selling pressure on CACI surged to 353% of volume, well above its 20-day avg of 26%
- **[medium] `price_sentiment_divergence`:** CACI price up 2.3% with significantly lower volume (0 vs 201.67K average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
