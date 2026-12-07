---
ticker: CACI
name: "CACI International Inc"
pillar: DEFENSE
tier: EMERGING_EDGE
net_score: 55.15
quant_composite_score: 77.58
market_cap: 15849674126.0
execution_sweet_spot: true
options_gate: "NOTE_CONVEXITY"
conv_flag: "NO_DATA"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "UNKNOWN"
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
- tier/emerging_edge
- gate/note_convexity
wiki_state_hash: e51c14853118998431f94592277e2a544eaec9faa24eab18b3722bae14dc5744
---

# CACI International Inc (CACI)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | EMERGING_EDGE |
| Net Score / Quant Composite | 55.15 / 77.58 |
| Market Cap | $15.85B (Sweet Spot $2B-$80B: Yes) |
| Price | 713.57 |
| Options Gate / Structure | NOTE_CONVEXITY / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / UNKNOWN |
| Bull / Bear Edge | 0.805 / 0.278 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / NO_DATA |
| IV 45d / RV 20d / Vol Ratio | N/A / N/A / N/A |
| Primary 0.45d Spread / OI / DTE | N/A / N/A / N/A |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | N/A / N/A |
| 25d Put Wing (Spread / OI) | N/A / N/A |
| Risk Note |  | convexity_gate: empty option chain |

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
