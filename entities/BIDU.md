---
ticker: BIDU
name: "Baidu, Inc."
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: 59.35
quant_composite_score: 79.67
market_cap: 21241382990.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 24.18
s5_sv_pct: 52.92
s5_dtc: 4.06
s5_pc_vol: 2.51
s5_em_5d_pct: 6.67
s5_div: -0.025
s5_wc_mat: null
s5_updated: "2026-12-09"
tags:
- pillar/nextgen_compute
- etf/qtum
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
wiki_state_hash: 1061738b4d1cd2c6a77f81cdfd6256411fbdbcbabea7b525d8ebc315a399d0b8
---

# Baidu, Inc. (BIDU)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 59.35 / 79.67 |
| Market Cap | $21.24B (Sweet Spot $2B-$80B: Yes) |
| Price | 62.47 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.801 / 0.221 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.4340 / 0.4759 / 0.912 |
| Primary 0.45d Spread / OI / DTE | 28.40% / 1136 / 37 |
| 25d Skew Norm / 5d Delta | 0.1993 / 0.2081 |
| 25d Call Wing (Spread / OI) | 33.33% / 3384.0 |
| 25d Put Wing (Spread / OI) | 74.16% / 2922.0 |
| Risk Note |  | convexity_gate: spread 28.4% |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: QTUM (0.73%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-30 / CALL |
| Triage / Kill Risk / Score Adj | PASS / 48% / -5.0 |
| 10-K Corpus / Degraded | 10043 chars / No |
| Primary Risk | AltmanZ 1.19 indicates financial distress risk. Near-term margin compression due to ad weakness and heavy AI investment. High execution risk on Kunlunxin IPO. |
| Tribunal Summary | Bullish AI Cloud growth (94% YoY) is offset by AltmanZ 1.19 distress signal and explicit margin pressure from ad headwinds/capex. Thin short wing amplifies downside if AI monetization lags. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-09)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[BABA]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 24.18 | 52.92% | 4.06 | 2.5102 | 6.67% | -0.0248 | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $117.43 was 87% above BIDU's recorded price of $62.67 (31 analysts)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on BIDU surged to 69% of volume, well above its 20-day avg of 18%
- **[medium] `sentiment_price_divergence`:** BIDU sentiment reads bullish (0.75) while the share price fell 1.8% on Dec 7

### Active Narratives
- US Approves Nearly 900,000 Nvidia and AMD AI Chips for Chinese Firms Including Alibaba and Tencent *(sent=0.4827586206896552)*
- TSMC and Samsung Pause Chip Shipments to China Under New U.S. Export Rules *(sent=-0.5)*
<!-- STAGE5_END -->
