---
ticker: BIDU
name: "Baidu, Inc."
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: 49.33
quant_composite_score: 74.67
market_cap: 21241382990.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -1.98
s5_sv_pct: 51.6
s5_dtc: 3.0
s5_pc_vol: 0.422
s5_em_5d_pct: 6.46
s5_div: -0.002
s5_wc_mat: null
s5_updated: "2026-12-10"
tags:
- pillar/nextgen_compute
- etf/qtum
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/approved
- liquidity/thin_risk
- signal/retail_crowded
wiki_state_hash: ece1097dc23c2fc035052c9ddf157dcb799a3606d5a5a68c865834c41b192afe
---

# Baidu, Inc. (BIDU)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 49.33 / 74.67 |
| Market Cap | $21.24B (Sweet Spot $2B-$80B: Yes) |
| Price | 62.47 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.656 / 0.197 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.4577 / 0.4918 / 0.931 |
| Primary 0.45d Spread / OI / DTE | 12.03% / 1137 / 36 |
| 25d Skew Norm / 5d Delta | 0.0841 / 0.0929 |
| 25d Call Wing (Spread / OI) | 28.83% / 3238.0 |
| 25d Put Wing (Spread / OI) | 95.31% / 1499.0 |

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
## Stage 5: Live Signal Telemetry (2026-12-10)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[BABA]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -1.98 | 51.6% | 3.0 | 0.4223 | 6.46% | -0.0016 | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $117.45 was 83% above BIDU's recorded price of $64.10 (31 analysts)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on BIDU surged to 38% of volume, well above its 20-day avg of 17%
- **[medium] `sentiment_price_divergence`:** BIDU sentiment reads bullish (0.50) while the share price fell 1.3% on Dec 9

### Active Narratives
- US Approves Nearly 900,000 Nvidia and AMD AI Chips for Chinese Firms Including Alibaba and Tencent *(sent=0.4827586206896552)*
- TSMC and Samsung Pause Chip Shipments to China Under New U.S. Export Rules *(sent=-0.5)*
<!-- STAGE5_END -->
