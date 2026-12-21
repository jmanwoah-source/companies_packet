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
s5_d30: -4.58
s5_sv_pct: 71.67
s5_dtc: 4.35
s5_pc_vol: 0.497
s5_em_5d_pct: 6.81
s5_div: -0.179
s5_wc_mat: 0.0
s5_updated: "2026-12-18"
tags:
- pillar/ai_infra
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: 04dafa11ad894bd96cbb01b16ce10f48060e0e93511ae32332a4c76f80a0ac64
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
| IV 45d / RV 20d / Vol Ratio | 0.4726 / 0.7577 / 0.624 |
| Primary 0.45d Spread / OI / DTE | 30.41% / 24 / 60 |
| 25d Skew Norm / 5d Delta | 0.1693 / 0.0231 |
| 25d Call Wing (Spread / OI) | 76.92% / 31.0 |
| 25d Put Wing (Spread / OI) | 44.44% / 67.0 |
| Risk Note |  | convexity_gate: spread 30.4%; OI 24 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2026-12-01 (days: -20, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-18)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[DELL]], [[NTNX]], [[P]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -4.58 | 71.67% | 4.35 | 0.4966 | 6.81% | -0.1786 | 0.0 |

### PRO Anomalies
- **[medium] `price_sentiment_divergence`:** NTAP price up 7.4% with significantly lower volume (0 vs 2.22M average, 0.0x), weak move that may not be sustainable
- **[medium] `price_sentiment_divergence`:** NTAP price up 4.7% with lower than average volume (1.64M vs 2.19M average, 0.8x), weak move that may not be sustainable
- **[medium] `price_sentiment_divergence`:** NTAP price up 2.9% with lower than average volume (1.49M vs 2.20M average, 0.7x), weak move that may not be sustainable
<!-- STAGE5_END -->
