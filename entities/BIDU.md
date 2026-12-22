---
ticker: BIDU
name: "Baidu, Inc."
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: 37.1
quant_composite_score: 68.55
market_cap: 21115228008.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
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
wiki_state_hash: 3bcf651f179598b059607b4b0378886e37b37d36c1cc6fadfae8093ef98eb56f
---

# Baidu, Inc. (BIDU)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 37.10 / 68.55 |
| Market Cap | $21.12B (Sweet Spot $2B-$80B: Yes) |
| Price | 62.15 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.637 / 0.306 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.4259 / 0.4616 / 0.923 |
| Primary 0.45d Spread / OI / DTE | 25.85% / 670 / 59 |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | N/A / N/A |
| 25d Put Wing (Spread / OI) | 35.66% / 451.0 |
| Risk Note |  | convexity_gate: spread 25.9% |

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
