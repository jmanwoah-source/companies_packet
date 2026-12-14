---
ticker: CACI
name: "CACI International Inc"
pillar: DEFENSE
tier: NEUTRAL
net_score: 37.99
quant_composite_score: 69.0
market_cap: 16056910220.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -4.01
s5_sv_pct: 51.23
s5_dtc: 7.03
s5_pc_vol: 0.769
s5_em_5d_pct: 5.43
s5_div: null
s5_wc_mat: 0.0
s5_updated: "2026-12-14"
tags:
- pillar/defense
- etf/jedi
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
wiki_state_hash: 9164be7a905f6d1878a4ded97ba03eb35b2d534f6842a194fdc61dbfa8355f52
---

# CACI International Inc (CACI)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 37.99 / 69.00 |
| Market Cap | $16.06B (Sweet Spot $2B-$80B: Yes) |
| Price | 722.90 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.715 / 0.375 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.3934 / 0.3792 / 1.038 |
| Primary 0.45d Spread / OI / DTE | 23.20% / 6 / 32 |
| 25d Skew Norm / 5d Delta | -0.0297 / -0.0508 |
| 25d Call Wing (Spread / OI) | 55.93% / 18.0 |
| 25d Put Wing (Spread / OI) | 48.38% / 2.0 |
| Risk Note |  | convexity_gate: spread 23.2%; OI 6 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-20 (days: 37, tag: CLEAN_WINDOW)
- Constituent ETFs: JEDI (1.41%)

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
## Stage 5: Live Signal Telemetry (2026-12-14)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[LDOS]], [[TLS]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -4.01 | 51.23% | 7.03 | 0.7692 | 5.43% | None | 0.0 |

### PRO Anomalies
- **[medium] `sentiment_price_divergence`:** CACI sentiment reads bullish (0.67) while the share price fell 1.3% on Dec 9
- **[high] `short_volume_ratio_spike`:** Short selling pressure on CACI surged to 455% of volume, well above its 20-day avg of 27%
- **[medium] `sentiment_price_divergence`:** CACI sentiment reads bullish (0.67) while the share price fell 1.1% on Dec 9
<!-- STAGE5_END -->
