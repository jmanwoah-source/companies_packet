---
ticker: NTAP
name: "NetApp, Inc."
pillar: AI_INFRA
tier: NEUTRAL
net_score: -13.15
quant_composite_score: 43.42
market_cap: 40297335448.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -9.54
s5_sv_pct: 64.5
s5_dtc: 3.78
s5_pc_vol: 0.194
s5_em_5d_pct: 6.05
s5_div: 0.191
s5_wc_mat: 0.0
s5_updated: "2026-12-25"
tags:
- pillar/ai_infra
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 9dc7da42380dc347331ac6ebd38f3f40cd43387bcca57ad153b6e6f891191b29
---

# NetApp, Inc. (NTAP)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -13.15 / 43.42 |
| Market Cap | $40.30B (Sweet Spot $2B-$80B: Yes) |
| Price | 206.18 |
| Options Gate / Structure | NOTE_LOW_LIQ / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.530 / 0.643 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.4485 / 0.5935 / 0.756 |
| Primary 0.45d Spread / OI / DTE | 31.58% / 138 / 57 |
| 25d Skew Norm / 5d Delta | 0.0613 / 0.0365 |
| 25d Call Wing (Spread / OI) | 23.81% / 48.0 |
| 25d Put Wing (Spread / OI) | 20.69% / 21.0 |
| Risk Note |  | convexity_gate: spread 31.6% |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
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
## Stage 5: Live Signal Telemetry (2026-12-25)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[DELL]], [[NTNX]], [[P]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -9.54 | 64.5% | 3.78 | 0.1937 | 6.05% | 0.1908 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[NTNX]]

### PRO Anomalies
- **[medium] `volume_drop_anomaly`:** NTAP shows unusual volume drop: 687.32K vs 1.81M average (0.4x normal), indicating decreased interest or consolidation phase
- **[medium] `analyst_called_it`:** NTAP rose 20.7% over the 5 sessions to Dec 18. Ananda Baruah at Loop Capital raised its price target to $260 on Oct 2, 70 days before the move began. Of the 5 firms that published a price target on NTAP in the 90 days before the move, 4 had revised upward, 0 had revised downward and 1 left targets unchanged.
- **[medium] `price_sentiment_divergence`:** NTAP price up 7.4% with significantly lower volume (0 vs 2.22M average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
