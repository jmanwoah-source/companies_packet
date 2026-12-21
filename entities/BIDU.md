---
ticker: BIDU
name: "Baidu, Inc."
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: 45.07
quant_composite_score: 72.53
market_cap: 21115228008.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 19.39
s5_sv_pct: 52.86
s5_dtc: 3.0
s5_pc_vol: 1.536
s5_em_5d_pct: 6.81
s5_div: -0.087
s5_wc_mat: null
s5_updated: "2026-12-18"
tags:
- pillar/nextgen_compute
- etf/qtum
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
wiki_state_hash: 63ca3bc0b841b42fc8d3b14c68dc723b215557a7dd3237c47a71769511fb614a
---

# Baidu, Inc. (BIDU)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 45.07 / 72.53 |
| Market Cap | $21.12B (Sweet Spot $2B-$80B: Yes) |
| Price | 62.15 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.765 / 0.352 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.4346 / 0.5214 / 0.834 |
| Primary 0.45d Spread / OI / DTE | 43.14% / 666 / 60 |
| 25d Skew Norm / 5d Delta | 0.1473 / 0.0165 |
| 25d Call Wing (Spread / OI) | 80.00% / 376.0 |
| 25d Put Wing (Spread / OI) | 64.43% / 455.0 |
| Risk Note |  | convexity_gate: spread 43.1% |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: QTUM (0.70%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-30 / CALL |
| Triage / Kill Risk / Score Adj | PASS / 48% / -5.0 |
| 10-K Corpus / Degraded | 10043 chars / No |
| Primary Risk | AltmanZ 1.19 indicates financial distress risk. Near-term margin compression due to ad weakness and heavy AI investment. High execution risk on Kunlunxin IPO. |
| Tribunal Summary | Bullish AI Cloud growth (94% YoY) is offset by AltmanZ 1.19 distress signal and explicit margin pressure from ad headwinds/capex. Thin short wing amplifies downside if AI monetization lags. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-18)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[BABA]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 19.39 | 52.86% | 3.0 | 1.5358 | 6.81% | -0.0871 | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $115.18 was 86% above BIDU's recorded price of $61.90 (31 analysts)
- **[medium] `sentiment_price_divergence`:** BIDU sentiment reads bullish (0.42) while the share price fell 1.4% on Dec 16
- **[medium] `sentiment_price_divergence`:** BIDU sentiment reads bullish (0.36) while the share price fell 1.4% on Dec 16

### Active Narratives
- US Approves Nearly 900,000 Nvidia and AMD AI Chips for Chinese Firms Including Alibaba and Tencent *(sent=0.4827586206896552)*
- TSMC and Samsung Pause Chip Shipments to China Under New U.S. Export Rules *(sent=-0.5)*
<!-- STAGE5_END -->
