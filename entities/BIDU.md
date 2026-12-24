---
ticker: BIDU
name: "Baidu, Inc."
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: 34.59
quant_composite_score: 67.29
market_cap: 21115228008.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "NORMAL"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 15.54
s5_sv_pct: 42.95
s5_dtc: 3.0
s5_pc_vol: 0.488
s5_em_5d_pct: 5.64
s5_div: 0.089
s5_wc_mat: null
s5_updated: "2026-12-24"
tags:
- pillar/nextgen_compute
- etf/qtum
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/approved
- liquidity/normal
- action/veto_squeeze
- signal/squeeze_veto
wiki_state_hash: bb3e97ff61947a305f29d185d0cfd0d1e0864df7e64ad4f03169f9582640f5d4
---

# Baidu, Inc. (BIDU)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 34.59 / 67.29 |
| Market Cap | $21.12B (Sweet Spot $2B-$80B: Yes) |
| Price | 62.15 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | NORMAL / THIN_SHORT_WING |
| Bull / Bear Edge | 0.624 / 0.318 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.4173 / 0.4054 / 1.029 |
| Primary 0.45d Spread / OI / DTE | 8.22% / 765 / 57 |
| 25d Skew Norm / 5d Delta | 0.0959 / -0.0891 |
| 25d Call Wing (Spread / OI) | 16.11% / 402.0 |
| 25d Put Wing (Spread / OI) | 20.16% / 530.0 |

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
## Stage 5: Live Signal Telemetry (2026-12-24)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[BABA]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 15.54 | 42.95% | 3.0 | 0.488 | 5.64% | 0.0894 | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $113.78 was 81% above BIDU's recorded price of $62.84 (31 analysts)
- **[medium] `sentiment_price_divergence`:** BIDU sentiment reads bullish (0.42) while the share price fell 1.4% on Dec 16
- **[medium] `sentiment_price_divergence`:** BIDU sentiment reads bullish (0.36) while the share price fell 1.4% on Dec 16

### Active Narratives
- US Approves Nearly 900,000 Nvidia and AMD AI Chips for Chinese Firms Including Alibaba and Tencent *(sent=0.4827586206896552)*
- TSMC and Samsung Pause Chip Shipments to China Under New U.S. Export Rules *(sent=-0.5)*
<!-- STAGE5_END -->
