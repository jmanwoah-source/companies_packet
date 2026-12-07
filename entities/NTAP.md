---
ticker: NTAP
name: "NetApp, Inc."
pillar: AI_INFRA
tier: NEUTRAL
net_score: 21.61
quant_composite_score: 60.8
market_cap: 33699032777.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -4.01
s5_sv_pct: 66.06
s5_dtc: 4.68
s5_pc_vol: 0.463
s5_em_5d_pct: 7.42
s5_div: 0.091
s5_wc_mat: 0.0
s5_updated: "2026-12-07"
tags:
- pillar/ai_infra
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: c17929079bfa80f6d022bc2b1d6bbb80b679f9b56a38ff9d2632ac45f5bb3c29
---

# NetApp, Inc. (NTAP)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 21.61 / 60.80 |
| Market Cap | $33.70B (Sweet Spot $2B-$80B: Yes) |
| Price | 172.42 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.814 / 0.628 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.5104 / 0.6770 / 0.754 |
| Primary 0.45d Spread / OI / DTE | 35.29% / 449 / 39 |
| 25d Skew Norm / 5d Delta | 0.1865 / 0.1447 |
| 25d Call Wing (Spread / OI) | 53.16% / 175.0 |
| 25d Put Wing (Spread / OI) | 48.65% / 51.0 |
| Risk Note |  | convexity_gate: spread 35.3% |

## Catalyst & Constituent ETFs

- Earnings: 2026-12-01 (days: -6, tag: POST_EARNINGS_DRIFT)
- Constituent ETFs: None

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-01T06:13Z / NONE |
| Triage / Kill Risk / Score Adj | N/A / 45% / N/A |
| 10-K Corpus / Degraded | 14000 chars / No |
| Customer Concentration | 10.0% |
| Primary Risk | Supply chain constraints and inflationary pressures on memory components are eroding gross margins and threatening the ability to meet customer demand, creating a structural headwind to revenue growth and profitability. |
| Tribunal Summary | NetApp is facing a direct margin squeeze from rising memory and component costs, which management admits has already impacted gross margins and is expected to persist. While the company has raised prices, the lag in customer acceptance and the tight supply environment for specific products create a risk of lost revenue if demand cannot be met. The lack of disclosed customer concentration suggests a diversified base, but the operational friction from supply chain issues poses a significant threat to the execution of the long thesis. The negative share count growth is a positive signal, but it d |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-07)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[DELL]], [[NTNX]], [[P]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -4.01 | 66.06% | 4.68 | 0.4632 | 7.42% | 0.0912 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[DELL]], [[QMCO]]

### PRO Anomalies
- **[medium] `analyst_rating_acceleration`:** 3 analyst rating actions on NTAP in the last 7 days (reiterating only)
- **[medium] `mentions_3std_deviation`:** NTAP Mentions is significantly above, 3.7 standard deviations above baseline (current: 68.00, baseline: 13.45)
- **[medium] `mention_anomaly`:** NTAP experiencing significant mention volume spike: 68 mentions (3.0σ above its recent baseline)
<!-- STAGE5_END -->
