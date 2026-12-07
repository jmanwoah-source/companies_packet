---
ticker: BIDU
name: "Baidu, Inc."
pillar: NEXTGEN_COMPUTE
tier: EMERGING_EDGE
net_score: 73.8
quant_composite_score: 86.9
market_cap: 21241382990.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 20.3
s5_sv_pct: 56.14
s5_dtc: 4.06
s5_pc_vol: 1.918
s5_em_5d_pct: 6.81
s5_div: 0.112
s5_wc_mat: null
s5_updated: "2026-12-07"
tags:
- pillar/nextgen_compute
- etf/qtum
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/emerging_edge
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
wiki_state_hash: 4d4753392a3671c49bd6e1c27b6257605bb4fb23d2e54d91576cbcc00c9917f1
---

# Baidu, Inc. (BIDU)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | EMERGING_EDGE |
| Net Score / Quant Composite | 73.80 / 86.90 |
| Market Cap | $21.24B (Sweet Spot $2B-$80B: Yes) |
| Price | 62.47 |
| Options Gate / Structure | NOTE_LOW_LIQ / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.958 / 0.154 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.4606 / 0.4903 / 0.939 |
| Primary 0.45d Spread / OI / DTE | 95.52% / 0 / 46 |
| 25d Skew Norm / 5d Delta | 0.0758 / N/A |
| 25d Call Wing (Spread / OI) | 148.34% / 0.0 |
| 25d Put Wing (Spread / OI) | 140.30% / 0.0 |
| Risk Note |  | convexity_gate: spread 95.5%; OI 0 < 100 |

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
## Stage 5: Live Signal Telemetry (2026-12-07)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[BABA]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 20.3 | 56.14% | 4.06 | 1.9183 | 6.81% | 0.112 | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $117.39 was 87% above BIDU's recorded price of $62.47 (31 analysts)
- **[medium] `company_kpi_trend`:** BIDU: Baidu App Monthly Active Users down 14.7% year over year, Q3 2025 to Q3 2026 (unfavorable)
- **[high] `company_kpi_trend`:** BIDU: AI Cloud Infra Revenue up 95.2% year over year, Q3 2025 to Q3 2026 (favorable)

### Active Narratives
- US Approves Nearly 900,000 Nvidia and AMD AI Chips for Chinese Firms Including Alibaba and Tencent *(sent=0.4827586206896552)*
- TSMC and Samsung Pause Chip Shipments to China Under New U.S. Export Rules *(sent=-0.5)*
<!-- STAGE5_END -->
