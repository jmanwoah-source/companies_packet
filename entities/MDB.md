---
ticker: MDB
name: "MongoDB, Inc."
pillar: NEXTGEN_COMPUTE
tier: GOLDEN
net_score: 86.51
quant_composite_score: 93.25
market_cap: 25747868471.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -14.42
s5_sv_pct: 55.71
s5_dtc: 2.29
s5_pc_vol: 0.864
s5_em_5d_pct: 8.04
s5_div: 0.049
s5_wc_mat: null
s5_updated: "2026-12-03"
tags:
- pillar/nextgen_compute
- etf/qtum
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/golden
- gate/note_low_liq
- signal/sympathy_lag
wiki_state_hash: f932f929f1a9c61bcbf23bfd64b30fd44bd1c38fef9124dd9a4d94d167117ae2
---

# MongoDB, Inc. (MDB)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | GOLDEN |
| Net Score / Quant Composite | 86.51 / 93.25 |
| Market Cap | $25.75B (Sweet Spot $2B-$80B: Yes) |
| Price | 320.12 |
| Options Gate / Structure | NOTE_LOW_LIQ / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 1.217 / 0.101 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.5555 / 0.9940 / 0.559 |
| Primary 0.45d Spread / OI / DTE | 50.56% / 0 / 50 |
| 25d Skew Norm / 5d Delta | 0.0430 / -0.1046 |
| 25d Call Wing (Spread / OI) | 112.33% / 0.0 |
| 25d Put Wing (Spread / OI) | 95.91% / 0.0 |
| Risk Note |  | convexity_gate: spread 50.6%; OI 0 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2026-12-01 (days: -2, tag: POST_EARNINGS_DRIFT)
- Constituent ETFs: QTUM (1.36%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-12-02 / CALL |
| Triage / Kill Risk / Score Adj | PASS / 15% / +5.0 |
| 10-K Corpus / Degraded | 9982 chars / No |
| Primary Risk | Strong fundamentals (AltmanZ 20.27, +30.8% OpInc). No dilution, churn, or inventory stall. Clean CALL setup with accelerating growth and fortress balance sheet. |
| Tribunal Summary | Risk: AI adoption uncertainty and potential guidance misses. However, current momentum (Atlas +28.7%) and strong balance sheet (AltmanZ 20.27) outweigh binary risks for 30-60 DTE horizon. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-03)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[ESTC]], [[SNOW]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -14.42 | 55.71% | 2.29 | 0.8642 | 8.04% | 0.0485 | None |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[SNOW]]

### PRO Anomalies
- **[medium] `analyst_reaction`:** After the Dec 1 print (after close), 7 of 35 covering firms have moved so far: 4 published a price target (B of A Securities's Koji Ikeda to $450, Citizens's Patrick Walravens to $519, 2 others), 3 lowered their target (Bernstein's Firoz Valliji to $464, Needham's Mike Cikos to $390, one other). 28 firms have not published since.
- **[high] `analyst_rating_acceleration`:** 5 analyst rating actions on MDB in the last 7 days (reiterating only)
- **[medium] `analyst_target_divergence`:** Analyst mean target $417.86 sat 54% above MDB's price of $270.88 when this signal was computed (36 analysts)

### Active Narratives
- MongoDB Beats Q3 Estimates, Raises FY27 Guidance as Atlas Growth Slows *(sent=-0.02631578947368421)*
- Salesforce Heads Into Dec. 2 Earnings With Options Pricing a Move of About 11% as Analysts Trim Targets *(sent=0.06451612903225806)*
<!-- STAGE5_END -->
