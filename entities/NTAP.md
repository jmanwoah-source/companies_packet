---
ticker: NTAP
name: "NetApp, Inc."
pillar: AI_INFRA
tier: NEUTRAL
net_score: -14.15
quant_composite_score: 42.92
market_cap: 38712257407.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 7.38
s5_sv_pct: 70.5
s5_dtc: 4.35
s5_pc_vol: 0.246
s5_em_5d_pct: 6.32
s5_div: -0.134
s5_wc_mat: 0.0
s5_updated: "2026-12-23"
tags:
- pillar/ai_infra
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: c87705bcd9e0005509fd19b75b58d57eb2da6ba8523cc3b6aa07f764da63c470
---

# NetApp, Inc. (NTAP)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -14.15 / 42.92 |
| Market Cap | $38.71B (Sweet Spot $2B-$80B: Yes) |
| Price | 198.07 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.547 / 0.668 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.4515 / 0.6336 / 0.713 |
| Primary 0.45d Spread / OI / DTE | 23.53% / 24 / 58 |
| 25d Skew Norm / 5d Delta | 0.2186 / 0.1938 |
| 25d Call Wing (Spread / OI) | 53.76% / 45.0 |
| 25d Put Wing (Spread / OI) | 56.00% / 22.0 |
| Risk Note |  | convexity_gate: spread 23.5%; OI 24 < 100 |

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
## Stage 5: Live Signal Telemetry (2026-12-23)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[DELL]], [[NTNX]], [[P]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 7.38 | 70.5% | 4.35 | 0.2456 | 6.32% | -0.1338 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_called_it`:** NTAP rose 20.7% over the 5 sessions to Dec 18. Ananda Baruah at Loop Capital raised its price target to $260 on Oct 2, 70 days before the move began. Of the 5 firms that published a price target on NTAP in the 90 days before the move, 4 had revised upward, 0 had revised downward and 1 left targets unchanged.
- **[medium] `price_sentiment_divergence`:** NTAP price up 7.4% with significantly lower volume (0 vs 2.22M average, 0.0x), weak move that may not be sustainable
- **[medium] `price_sentiment_divergence`:** NTAP price up 4.7% with lower than average volume (1.64M vs 2.19M average, 0.8x), weak move that may not be sustainable
<!-- STAGE5_END -->
