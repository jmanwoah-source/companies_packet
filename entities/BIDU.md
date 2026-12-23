---
ticker: BIDU
name: "Baidu, Inc."
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: 29.9
quant_composite_score: 64.95
market_cap: 21115228008.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 5.8
s5_sv_pct: 46.72
s5_dtc: 3.0
s5_pc_vol: 0.385
s5_em_5d_pct: 5.84
s5_div: 0.111
s5_wc_mat: null
s5_updated: "2026-12-23"
tags:
- pillar/nextgen_compute
- etf/qtum
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/sympathy_lag
wiki_state_hash: ca96c9ceda37b4de291441852fc9671f6e0d59a194ead009f9cfaebc48bbc73e
---

# Baidu, Inc. (BIDU)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 29.90 / 64.95 |
| Market Cap | $21.12B (Sweet Spot $2B-$80B: Yes) |
| Price | 62.15 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.611 / 0.348 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.3779 / 0.4171 / 0.906 |
| Primary 0.45d Spread / OI / DTE | 38.02% / 686 / 58 |
| 25d Skew Norm / 5d Delta | 0.1789 / -0.0061 |
| 25d Call Wing (Spread / OI) | 70.77% / 163.0 |
| 25d Put Wing (Spread / OI) | 69.09% / 530.0 |
| Risk Note |  | convexity_gate: spread 38.0% |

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
## Stage 5: Live Signal Telemetry (2026-12-23)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[BABA]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 5.8 | 46.72% | 3.0 | 0.3851 | 5.84% | 0.1112 | None |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[BABA]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $113.36 was 79% above BIDU's recorded price of $63.14 (31 analysts)
- **[medium] `sentiment_price_divergence`:** BIDU sentiment reads bullish (0.42) while the share price fell 1.4% on Dec 16
- **[medium] `sentiment_price_divergence`:** BIDU sentiment reads bullish (0.36) while the share price fell 1.4% on Dec 16

### Active Narratives
- US Approves Nearly 900,000 Nvidia and AMD AI Chips for Chinese Firms Including Alibaba and Tencent *(sent=0.4827586206896552)*
- TSMC and Samsung Pause Chip Shipments to China Under New U.S. Export Rules *(sent=-0.5)*
<!-- STAGE5_END -->
