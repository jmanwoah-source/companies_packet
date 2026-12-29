---
ticker: NTAP
name: "NetApp, Inc."
pillar: AI_INFRA
tier: NEUTRAL
net_score: -4.75
quant_composite_score: 47.63
market_cap: 40297335448.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -19.69
s5_sv_pct: 63.48
s5_dtc: 3.78
s5_pc_vol: 0.642
s5_em_5d_pct: 6.53
s5_div: -0.259
s5_wc_mat: 0.0
s5_updated: "2026-12-29"
tags:
- pillar/ai_infra
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: 8b5d945581eea3ebb2712e66e7faba77fee8568cd8260ceee514eecbeb09b420
---

# NetApp, Inc. (NTAP)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -4.75 / 47.63 |
| Market Cap | $40.30B (Sweet Spot $2B-$80B: Yes) |
| Price | 206.18 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.580 / 0.620 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.4720 / 0.5938 / 0.795 |
| Primary 0.45d Spread / OI / DTE | 34.23% / 24 / 52 |
| 25d Skew Norm / 5d Delta | 0.1049 / 0.0436 |
| 25d Call Wing (Spread / OI) | 12.77% / 65.0 |
| 25d Put Wing (Spread / OI) | 52.63% / 22.0 |
| Risk Note |  | convexity_gate: spread 34.2%; OI 24 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-25 (days: 58, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-29)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[DELL]], [[NTNX]], [[P]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -19.69 | 63.48% | 3.78 | 0.6423 | 6.53% | -0.2593 | 0.0 |

### PRO Anomalies
- **[medium] `price_sentiment_divergence`:** NTAP price down 2.6% with lower than average volume (954.18K vs 1.70M average, 0.6x), weak move that may not be sustainable
- **[medium] `volume_drop_anomaly`:** NTAP shows unusual volume drop: 687.32K vs 1.81M average (0.4x normal), indicating decreased interest or consolidation phase
- **[medium] `analyst_called_it`:** NTAP rose 20.7% over the 5 sessions to Dec 18. Ananda Baruah at Loop Capital raised its price target to $260 on Oct 2, 70 days before the move began. Of the 5 firms that published a price target on NTAP in the 90 days before the move, 4 had revised upward, 0 had revised downward and 1 left targets unchanged.
<!-- STAGE5_END -->
