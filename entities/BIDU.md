---
ticker: BIDU
name: "Baidu, Inc."
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: 24.15
quant_composite_score: 62.07
market_cap: 22382619292.0
execution_sweet_spot: true
options_gate: "NOTE_CONVEXITY"
conv_flag: "NO_DATA"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "OK"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 39.6
s5_sv_pct: 51.8
s5_dtc: 3.0
s5_pc_vol: 0.439
s5_em_5d_pct: 6.74
s5_div: -0.105
s5_wc_mat: null
s5_updated: "2026-12-16"
tags:
- pillar/nextgen_compute
- etf/qtum
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_convexity
- action/veto_squeeze
- signal/squeeze_veto
wiki_state_hash: 4546dec13084d7086ab928a8a37e0caeea5c2c1ce8a9fc1a5236c0c57383eb13
---

# Baidu, Inc. (BIDU)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 24.15 / 62.07 |
| Market Cap | $22.38B (Sweet Spot $2B-$80B: Yes) |
| Price | 65.84 |
| Options Gate / Structure | NOTE_CONVEXITY / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / OK |
| Bull / Bear Edge | 0.594 / 0.384 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / NO_DATA |
| IV 45d / RV 20d / Vol Ratio | N/A / N/A / N/A |
| Primary 0.45d Spread / OI / DTE | N/A / N/A / 30 |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | N/A / N/A |
| 25d Put Wing (Spread / OI) | 16.59% / 1545.0 |
| Risk Note |  | convexity_gate: no quoted contracts in 0.38-0.55 call delta band |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: QTUM (0.74%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-30 / CALL |
| Triage / Kill Risk / Score Adj | PASS / 48% / -5.0 |
| 10-K Corpus / Degraded | 10043 chars / No |
| Primary Risk | AltmanZ 1.19 indicates financial distress risk. Near-term margin compression due to ad weakness and heavy AI investment. High execution risk on Kunlunxin IPO. |
| Tribunal Summary | Bullish AI Cloud growth (94% YoY) is offset by AltmanZ 1.19 distress signal and explicit margin pressure from ad headwinds/capex. Thin short wing amplifies downside if AI monetization lags. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-16)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[BABA]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 39.6 | 51.8% | 3.0 | 0.4389 | 6.74% | -0.1049 | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $114.84 was 84% above BIDU's recorded price of $62.31 (31 analysts)
- **[medium] `price_sentiment_divergence`:** BIDU price down 2.7% with significantly lower volume (0 vs 2.62M average, 0.0x), weak move that may not be sustainable
- **[medium] `price_sentiment_divergence`:** BIDU price down 2.8% with significantly lower volume (0 vs 2.63M average, 0.0x), weak move that may not be sustainable

### Active Narratives
- US Approves Nearly 900,000 Nvidia and AMD AI Chips for Chinese Firms Including Alibaba and Tencent *(sent=0.4827586206896552)*
- TSMC and Samsung Pause Chip Shipments to China Under New U.S. Export Rules *(sent=-0.5)*
<!-- STAGE5_END -->
