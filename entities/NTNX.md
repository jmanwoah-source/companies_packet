---
ticker: NTNX
name: "Nutanix, Inc."
pillar: AI_INFRA
tier: NEUTRAL
net_score: 71.18
quant_composite_score: 85.59
market_cap: 13705875480.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 0.0
s5_sv_pct: 68.2
s5_dtc: 3.62
s5_pc_vol: 0.822
s5_em_5d_pct: 5.23
s5_div: null
s5_wc_mat: 0.0
s5_updated: "2026-12-28"
tags:
- pillar/ai_infra
- etf/qtum
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
wiki_state_hash: 04bcf694eafb35b2d2e29c7e56b271857105d730c0599662fa3bca05165e6631
---

# Nutanix, Inc. (NTNX)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 71.18 / 85.59 |
| Market Cap | $13.71B (Sweet Spot $2B-$80B: Yes) |
| Price | 50.28 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.834 / 0.077 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.3781 / 0.3478 / 1.087 |
| Primary 0.45d Spread / OI / DTE | 29.27% / 0 / 53 |
| 25d Skew Norm / 5d Delta | 0.0942 / N/A |
| 25d Call Wing (Spread / OI) | 45.61% / 257.0 |
| 25d Put Wing (Spread / OI) | 75.56% / 8.0 |
| Risk Note |  | convexity_gate: spread 29.3%; OI 0 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-24 (days: 58, tag: CLEAN_WINDOW)
- Constituent ETFs: QTUM (1.17%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-28 / CALL |
| Triage / Kill Risk / Score Adj | PASS / 55% / -5.0 |
| 10-K Corpus / Degraded | 7599 chars / No |
| Primary Risk | CEO departure creates leadership vacuum risk; AltmanZ 1.83 indicates borderline solvency; thin liquidity amplifies execution risk for 30-60 DTE call. |
| Tribunal Summary | CEO departure is a major governance red flag coinciding with borderline AltmanZ (1.83). While MFI14 is oversold, the leadership transition introduces significant execution uncertainty for a short-dated call. Thin liquidity exacerbates slippage risk. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-28)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[NTAP]], [[P]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 0.0 | 68.2% | 3.62 | 0.8224 | 5.23% | None | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $70.27 was 39% above NTNX's recorded price of $50.28 (15 analysts)
- **[medium] `sentiment_price_divergence`:** NTNX sentiment reads bullish (1.00) while the share price fell 0.3% on Dec 24
- **[high] `volume_drop_anomaly`:** NTNX shows unusual volume drop: 883.07K vs 3.40M average (0.3x normal), indicating decreased interest or consolidation phase

### Active Narratives
- Nutanix Shares Fall 15% as CEO Rajiv Ramaswami Plans Exit Alongside Fiscal Q1 Beat *(sent=-0.3333333333333333)*
<!-- STAGE5_END -->
