---
ticker: BIDU
name: "Baidu, Inc."
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: 14.96
quant_composite_score: 57.48
market_cap: 22382619292.0
execution_sweet_spot: true
options_gate: "NOTE_CONVEXITY"
conv_flag: "NO_DATA"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -12.51
s5_sv_pct: 64.67
s5_dtc: 3.0
s5_pc_vol: 2.178
s5_em_5d_pct: 7.08
s5_div: -0.119
s5_wc_mat: null
s5_updated: "2026-12-11"
tags:
- pillar/nextgen_compute
- etf/qtum
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_convexity
- signal/sympathy_lag
wiki_state_hash: cac9c4171632a05547d1ee2c17fd47ffedd0daa12cda573771370c9fb7a96aa5
---

# Baidu, Inc. (BIDU)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 14.96 / 57.48 |
| Market Cap | $22.38B (Sweet Spot $2B-$80B: Yes) |
| Price | 65.84 |
| Options Gate / Structure | NOTE_CONVEXITY / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.531 / 0.403 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / NO_DATA |
| IV 45d / RV 20d / Vol Ratio | N/A / N/A / N/A |
| Primary 0.45d Spread / OI / DTE | N/A / N/A / 35 |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | 40.96% / 2739.0 |
| 25d Put Wing (Spread / OI) | 30.62% / 2944.0 |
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
## Stage 5: Live Signal Telemetry (2026-12-11)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[BABA]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -12.51 | 64.67% | 3.0 | 2.1776 | 7.08% | -0.1189 | None |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[BABA]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $117.01 was 90% above BIDU's recorded price of $61.57 (31 analysts)
- **[medium] `sentiment_price_divergence`:** BIDU sentiment reads bullish (0.38) while the share price fell 3.9% on Dec 10
- **[medium] `price_sentiment_divergence`:** BIDU price down 3.9% with significantly lower volume (0 vs 2.78M average, 0.0x), weak move that may not be sustainable

### Active Narratives
- US Approves Nearly 900,000 Nvidia and AMD AI Chips for Chinese Firms Including Alibaba and Tencent *(sent=0.4827586206896552)*
- TSMC and Samsung Pause Chip Shipments to China Under New U.S. Export Rules *(sent=-0.5)*
<!-- STAGE5_END -->
