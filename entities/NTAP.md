---
ticker: NTAP
name: "NetApp, Inc."
pillar: AI_INFRA
tier: NEUTRAL
net_score: 19.5
quant_composite_score: 59.75
market_cap: 32078774212.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 0.64
s5_sv_pct: 65.55
s5_dtc: 4.35
s5_pc_vol: 1.861
s5_em_5d_pct: 7.7
s5_div: -0.295
s5_wc_mat: 0.0
s5_updated: "2026-12-11"
tags:
- pillar/ai_infra
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 98d3d517b3dcb7c9ea402a81993278cf64be995d0a16edc96fc4ad3e93a298ed
---

# NetApp, Inc. (NTAP)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 19.50 / 59.75 |
| Market Cap | $32.08B (Sweet Spot $2B-$80B: Yes) |
| Price | 164.13 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.724 / 0.556 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.5406 / 0.6757 / 0.800 |
| Primary 0.45d Spread / OI / DTE | 35.84% / 144 / 35 |
| 25d Skew Norm / 5d Delta | 0.0087 / N/A |
| 25d Call Wing (Spread / OI) | 32.43% / 522.0 |
| 25d Put Wing (Spread / OI) | 69.77% / 99.0 |
| Risk Note |  | convexity_gate: spread 35.8% |

## Catalyst & Constituent ETFs

- Earnings: 2026-12-01 (days: -11, tag: POST_EARNINGS_DRIFT)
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
## Stage 5: Live Signal Telemetry (2026-12-11)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[DELL]], [[NTNX]], [[P]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 0.64 | 65.55% | 4.35 | 1.8611 | 7.7% | -0.2947 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[P]]

### PRO Anomalies
- **[medium] `price_sentiment_divergence`:** NTAP price down 4.5% with significantly lower volume (0 vs 2.35M average, 0.0x), weak move that may not be sustainable
- **[medium] `sentiment_price_divergence`:** NTAP sentiment reads bullish (0.67) while the share price fell 4.5% on Dec 9
- **[high] `short_volume_ratio_spike`:** Short selling pressure on NTAP surged to 109% of volume, well above its 20-day avg of 23%
<!-- STAGE5_END -->
