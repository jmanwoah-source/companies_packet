---
ticker: NTAP
name: "NetApp, Inc."
pillar: AI_INFRA
tier: NEUTRAL
net_score: -10.24
quant_composite_score: 44.88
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
s5_d30: -43.31
s5_sv_pct: 54.63
s5_dtc: 3.78
s5_pc_vol: 0.364
s5_em_5d_pct: 6.74
s5_div: 0.021
s5_wc_mat: 0.0
s5_updated: "2026-12-30"
tags:
- pillar/ai_infra
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: 4f92594d5fbababe2b27f76140a468e16ac87943e8ae310c5b314e4913fa4fec
---

# NetApp, Inc. (NTAP)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -10.24 / 44.88 |
| Market Cap | $40.30B (Sweet Spot $2B-$80B: Yes) |
| Price | 206.18 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.547 / 0.635 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.4672 / 0.5849 / 0.799 |
| Primary 0.45d Spread / OI / DTE | 31.35% / 149 / 51 |
| 25d Skew Norm / 5d Delta | 0.1092 / 0.0479 |
| 25d Call Wing (Spread / OI) | 45.00% / 57.0 |
| 25d Put Wing (Spread / OI) | 63.41% / 24.0 |
| Risk Note |  | convexity_gate: spread 31.4% |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-25 (days: 57, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-30)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[DELL]], [[NTNX]], [[P]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -43.31 | 54.63% | 3.78 | 0.3642 | 6.74% | 0.0207 | 0.0 |

### PRO Anomalies
- **[medium] `price_sentiment_divergence`:** NTAP price down 2.6% with lower than average volume (954.18K vs 1.70M average, 0.6x), weak move that may not be sustainable
- **[medium] `volume_drop_anomaly`:** NTAP shows unusual volume drop: 687.32K vs 1.81M average (0.4x normal), indicating decreased interest or consolidation phase
- **[medium] `analyst_called_it`:** NTAP rose 20.7% over the 5 sessions to Dec 18. Ananda Baruah at Loop Capital raised its price target to $260 on Oct 2, 70 days before the move began. Of the 5 firms that published a price target on NTAP in the 90 days before the move, 4 had revised upward, 0 had revised downward and 1 left targets unchanged.
<!-- STAGE5_END -->
