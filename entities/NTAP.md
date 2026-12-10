---
ticker: NTAP
name: "NetApp, Inc."
pillar: AI_INFRA
tier: NEUTRAL
net_score: -6.21
quant_composite_score: 46.89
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
s5_d30: 10.28
s5_sv_pct: 52.05
s5_dtc: 4.35
s5_pc_vol: 0.322
s5_em_5d_pct: 7.63
s5_div: -0.098
s5_wc_mat: 0.0
s5_updated: "2026-12-10"
tags:
- pillar/ai_infra
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: 82c308f78a20645b54ffa7136f1007ea60e29f527d019159e227ad039597fc9f
---

# NetApp, Inc. (NTAP)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -6.21 / 46.89 |
| Market Cap | $33.70B (Sweet Spot $2B-$80B: Yes) |
| Price | 172.42 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.594 / 0.647 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.5332 / 0.6724 / 0.793 |
| Primary 0.45d Spread / OI / DTE | 31.21% / 531 / 36 |
| 25d Skew Norm / 5d Delta | 0.0429 / N/A |
| 25d Call Wing (Spread / OI) | 50.00% / 175.0 |
| 25d Put Wing (Spread / OI) | 66.67% / 55.0 |
| Risk Note |  | convexity_gate: spread 31.2% |

## Catalyst & Constituent ETFs

- Earnings: 2026-12-01 (days: -9, tag: POST_EARNINGS_DRIFT)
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
## Stage 5: Live Signal Telemetry (2026-12-10)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[DELL]], [[NTNX]], [[P]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 10.28 | 52.05% | 4.35 | 0.3221 | 7.63% | -0.0976 | 0.0 |

### PRO Anomalies
- **[high] `short_volume_ratio_spike`:** Short selling pressure on NTAP surged to 109% of volume, well above its 20-day avg of 23%
- **[medium] `sentiment_price_divergence`:** NTAP sentiment reads bullish (0.67) while the share price fell 0.3% on Dec 9
- **[medium] `price_sentiment_divergence`:** NTAP price up 2.6% with lower than average volume (1.39M vs 2.34M average, 0.6x), weak move that may not be sustainable
<!-- STAGE5_END -->
