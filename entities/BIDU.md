---
ticker: BIDU
name: "Baidu, Inc."
pillar: NEXTGEN_COMPUTE
tier: EMERGING_EDGE
net_score: 78.86
quant_composite_score: 89.43
market_cap: 21241382990.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 2.45
s5_sv_pct: 52.19
s5_dtc: 4.06
s5_pc_vol: 3.633
s5_em_5d_pct: 5.78
s5_div: 0.015
s5_wc_mat: null
s5_updated: "2026-12-04"
tags:
- pillar/nextgen_compute
- etf/qtum
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/emerging_edge
- gate/note_low_liq
- signal/sympathy_lag
wiki_state_hash: 0fc04fbceeae2b1791ff3491336553bd640db3ae896601984728495a26edcc29
---

# Baidu, Inc. (BIDU)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | EMERGING_EDGE |
| Net Score / Quant Composite | 78.86 / 89.43 |
| Market Cap | $21.24B (Sweet Spot $2B-$80B: Yes) |
| Price | 62.47 |
| Options Gate / Structure | NOTE_LOW_LIQ / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 1.062 / 0.154 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.4301 / 0.4654 / 0.924 |
| Primary 0.45d Spread / OI / DTE | 28.57% / 10 / 49 |
| 25d Skew Norm / 5d Delta | -0.0088 / -0.0943 |
| 25d Call Wing (Spread / OI) | 194.74% / 0.0 |
| 25d Put Wing (Spread / OI) | 197.98% / 0.0 |
| Risk Note |  | convexity_gate: spread 28.6%; OI 10 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2026-11-16 (days: -19, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-04)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[BABA]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 2.45 | 52.19% | 4.06 | 3.6333 | 5.78% | 0.0153 | None |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[BABA]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $117.42 was 79% above BIDU's $65.54 price on Dec 4 (31 analysts)
- **[medium] `company_kpi_trend`:** BIDU: Baidu App Monthly Active Users down 14.7% year over year, Q3 2025 to Q3 2026 (unfavorable)
- **[high] `company_kpi_trend`:** BIDU: AI Cloud Infra Revenue up 95.2% year over year, Q3 2025 to Q3 2026 (favorable)

### Active Narratives
- US Approves Nearly 900,000 Nvidia and AMD AI Chips for Chinese Firms Including Alibaba and Tencent *(sent=0.4827586206896552)*
- TSMC and Samsung Pause Chip Shipments to China Under New U.S. Export Rules *(sent=-0.5)*
<!-- STAGE5_END -->
