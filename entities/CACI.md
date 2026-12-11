---
ticker: CACI
name: "CACI International Inc"
pillar: DEFENSE
tier: NEUTRAL
net_score: 42.91
quant_composite_score: 71.46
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
s5_d30: 7.03
s5_sv_pct: 51.25
s5_dtc: 7.03
s5_pc_vol: 2.177
s5_em_5d_pct: 5.43
s5_div: -0.054
s5_wc_mat: null
s5_updated: "2026-12-11"
tags:
- pillar/defense
- etf/jedi
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
wiki_state_hash: ce439f173e7c4d2d1c5905dca654052272682ee8fe10cbcf6fe5f521ea9cab9e
---

# CACI International Inc (CACI)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 42.91 / 71.46 |
| Market Cap | $15.85B (Sweet Spot $2B-$80B: Yes) |
| Price | 713.57 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.715 / 0.325 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.3885 / 0.3803 / 1.022 |
| Primary 0.45d Spread / OI / DTE | 23.32% / 6 / 35 |
| 25d Skew Norm / 5d Delta | -0.0448 / N/A |
| 25d Call Wing (Spread / OI) | 64.66% / 18.0 |
| 25d Put Wing (Spread / OI) | 51.85% / 2.0 |
| Risk Note |  | convexity_gate: spread 23.3%; OI 6 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-20 (days: 40, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-11)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[LDOS]], [[TLS]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 7.03 | 51.25% | 7.03 | 2.1774 | 5.43% | -0.0544 | None |

### PRO Anomalies
- **[medium] `sentiment_price_divergence`:** CACI sentiment reads bullish (0.67) while the share price fell 1.3% on Dec 9
- **[high] `short_volume_ratio_spike`:** Short selling pressure on CACI surged to 455% of volume, well above its 20-day avg of 27%
- **[medium] `sentiment_price_divergence`:** CACI sentiment reads bullish (0.67) while the share price fell 1.1% on Dec 9
<!-- STAGE5_END -->
