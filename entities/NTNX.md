---
ticker: NTNX
name: "Nutanix, Inc."
pillar: AI_INFRA
tier: NEUTRAL
net_score: 71.87
quant_composite_score: 85.93
market_cap: 13580483620.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 51.35
s5_sv_pct: 67.2
s5_dtc: 2.28
s5_pc_vol: 0.314
s5_em_5d_pct: 4.95
s5_div: null
s5_wc_mat: 0.0
s5_updated: "2026-12-24"
tags:
- pillar/ai_infra
- etf/qtum
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
wiki_state_hash: f9ed2994011f2487d492f7a263050d45b40d4f6917f38b47ac92c9bec7a6e8d8
---

# Nutanix, Inc. (NTNX)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 71.87 / 85.93 |
| Market Cap | $13.58B (Sweet Spot $2B-$80B: Yes) |
| Price | 49.82 |
| Options Gate / Structure | NOTE_LOW_LIQ / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.891 / 0.122 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.3934 / 0.6935 / 0.567 |
| Primary 0.45d Spread / OI / DTE | 21.28% / 0 / 57 |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | N/A / N/A |
| 25d Put Wing (Spread / OI) | 53.06% / 8.0 |
| Risk Note |  | convexity_gate: spread 21.3%; OI 0 < 100 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: QTUM (1.32%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-28 / CALL |
| Triage / Kill Risk / Score Adj | PASS / 55% / -5.0 |
| 10-K Corpus / Degraded | 7599 chars / No |
| Primary Risk | CEO departure creates leadership vacuum risk; AltmanZ 1.83 indicates borderline solvency; thin liquidity amplifies execution risk for 30-60 DTE call. |
| Tribunal Summary | CEO departure is a major governance red flag coinciding with borderline AltmanZ (1.83). While MFI14 is oversold, the leadership transition introduces significant execution uncertainty for a short-dated call. Thin liquidity exacerbates slippage risk. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-24)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[NTAP]], [[P]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 51.35 | 67.2% | 2.28 | 0.3143 | 4.95% | None | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $70.27 was 39% above NTNX's recorded price of $50.44 (15 analysts)
- **[medium] `sentiment_price_divergence`:** NTNX sentiment reads bearish (-0.50) while the share price rose 2.0% on Dec 18
- **[medium] `price_sentiment_divergence`:** NTNX price up 2.3% with significantly lower volume (0 vs 3.59M average, 0.0x), weak move that may not be sustainable

### Active Narratives
- Nutanix Shares Fall 15% as CEO Rajiv Ramaswami Plans Exit Alongside Fiscal Q1 Beat *(sent=-0.3333333333333333)*
<!-- STAGE5_END -->
