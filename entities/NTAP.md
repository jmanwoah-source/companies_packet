---
ticker: NTAP
name: "NetApp, Inc."
pillar: AI_INFRA
tier: NEUTRAL
net_score: 8.68
quant_composite_score: 54.34
market_cap: 40297335448.0
execution_sweet_spot: true
options_gate: "NOTE_CONVEXITY"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "NORMAL"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -4.01
s5_sv_pct: 64.5
s5_dtc: 3.78
s5_pc_vol: 0.194
s5_em_5d_pct: 6.05
s5_div: -0.119
s5_wc_mat: 0.0
s5_updated: "2026-12-28"
tags:
- pillar/ai_infra
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_convexity
- liquidity/normal
- signal/skew_extreme
wiki_state_hash: 036d9ffab7e192b99c488d9716b9ab23cbfd4b9db1ccf55be3bdef171c3c2cec
---

# NetApp, Inc. (NTAP)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 8.68 / 54.34 |
| Market Cap | $40.30B (Sweet Spot $2B-$80B: Yes) |
| Price | 206.18 |
| Options Gate / Structure | NOTE_CONVEXITY / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | NORMAL / THIN_SHORT_WING |
| Bull / Bear Edge | 0.633 / 0.560 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.4570 / 0.5938 / 0.770 |
| Primary 0.45d Spread / OI / DTE | 11.54% / 23 / 53 |
| 25d Skew Norm / 5d Delta | 0.0790 / -0.1396 |
| 25d Call Wing (Spread / OI) | 22.68% / 58.0 |
| 25d Put Wing (Spread / OI) | 68.91% / 22.0 |
| Risk Note |  | convexity_gate: OI 23 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-25 (days: 59, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-28)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[DELL]], [[NTNX]], [[P]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -4.01 | 64.5% | 3.78 | 0.1937 | 6.05% | -0.1193 | 0.0 |

### PRO Anomalies
- **[medium] `volume_drop_anomaly`:** NTAP shows unusual volume drop: 687.32K vs 1.81M average (0.4x normal), indicating decreased interest or consolidation phase
- **[medium] `analyst_called_it`:** NTAP rose 20.7% over the 5 sessions to Dec 18. Ananda Baruah at Loop Capital raised its price target to $260 on Oct 2, 70 days before the move began. Of the 5 firms that published a price target on NTAP in the 90 days before the move, 4 had revised upward, 0 had revised downward and 1 left targets unchanged.
- **[medium] `price_sentiment_divergence`:** NTAP price up 7.4% with significantly lower volume (0 vs 2.22M average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
