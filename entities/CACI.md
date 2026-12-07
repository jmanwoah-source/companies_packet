---
ticker: CACI
name: "CACI International Inc"
pillar: DEFENSE
tier: NEUTRAL
net_score: 59.24
quant_composite_score: 79.62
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
s5_d30: -4.01
s5_sv_pct: 52.39
s5_dtc: 4.36
s5_pc_vol: 0.106
s5_em_5d_pct: 5.36
s5_div: -0.023
s5_wc_mat: null
s5_updated: "2026-12-07"
tags:
- pillar/defense
- etf/jedi
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
wiki_state_hash: 646674fefe5cdaaf3da12b4b768cf0b80e5e27446ed070700d266981524e3d0d
---

# CACI International Inc (CACI)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 59.24 / 79.62 |
| Market Cap | $15.85B (Sweet Spot $2B-$80B: Yes) |
| Price | 713.57 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.880 / 0.301 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.3917 / 0.3947 / 0.993 |
| Primary 0.45d Spread / OI / DTE | 19.24% / 2 / 39 |
| 25d Skew Norm / 5d Delta | 0.0406 / -0.0207 |
| 25d Call Wing (Spread / OI) | 23.73% / 3.0 |
| 25d Put Wing (Spread / OI) | 35.15% / 0.0 |
| Risk Note |  | convexity_gate: spread 19.2%; OI 2 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-20 (days: 44, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-07)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[LDOS]], [[TLS]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -4.01 | 52.39% | 4.36 | 0.1062 | 5.36% | -0.0234 | None |

### PRO Anomalies
- **[medium] `sentiment_price_divergence`:** CACI sentiment reads bearish (-1.00) while the share price rose 0.3% on Dec 6
- **[medium] `sentisense_score_3std_deviation`:** CACI SentiSense Score is significantly below, 3.1 standard deviations below baseline (current: -14.00, baseline: 3.91)
- **[medium] `volume_spike_anomaly`:** CACI shows unusual volume spike: 424.18K vs 178.23K average (2.4x normal), indicating increased interest or potential news catalyst
<!-- STAGE5_END -->
