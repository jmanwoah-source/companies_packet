---
ticker: CACI
name: "CACI International Inc"
pillar: DEFENSE
tier: EMERGING_EDGE
net_score: 49.5
quant_composite_score: 74.75
market_cap: 14022753576.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 0.0
s5_sv_pct: 58.71
s5_dtc: 4.36
s5_pc_vol: 2.0
s5_em_5d_pct: 5.84
s5_div: null
s5_wc_mat: null
s5_updated: "2026-12-01"
tags:
- pillar/defense
- etf/jedi
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/emerging_edge
- gate/note_low_liq
wiki_state_hash: 48391cf0d3b13f7c90914b8312315bc8a0e002ee77f5b20be4fc51d4fd30bee8
---

# CACI International Inc (CACI)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | EMERGING_EDGE |
| Net Score / Quant Composite | 49.50 / 74.75 |
| Market Cap | $14.02B (Sweet Spot $2B-$80B: Yes) |
| Price | 631.32 |
| Options Gate / Structure | NOTE_LOW_LIQ / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.698 / 0.236 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.3850 / 0.4171 / 0.923 |
| Primary 0.45d Spread / OI / DTE | 24.50% / 2 / 45 |
| 25d Skew Norm / 5d Delta | 0.0613 / N/A |
| 25d Call Wing (Spread / OI) | 45.45% / 2.0 |
| 25d Put Wing (Spread / OI) | 55.12% / 2.0 |
| Risk Note |  | convexity_gate: spread 24.5%; OI 2 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-20 (days: 50, tag: CLEAN_WINDOW)
- Constituent ETFs: JEDI (1.32%)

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
## Stage 5: Live Signal Telemetry (2026-12-01)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[LDOS]], [[TLS]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 0.0 | 58.71% | 4.36 | 2.0 | 5.84% | None | None |

### PRO Anomalies
- **[medium] `volume_drop_anomaly`:** CACI shows unusual volume drop: 68.37K vs 169.29K average (0.4x normal), indicating decreased interest or consolidation phase
- **[medium] `sentiment_price_divergence`:** CACI sentiment reads bearish (-0.25) while the share price rose 2.7% on Nov 25
- **[medium] `sentiment_anomaly`:** CACI showing significant sentiment anomaly: -1.00 (2.6σ below its recent baseline)
<!-- STAGE5_END -->
