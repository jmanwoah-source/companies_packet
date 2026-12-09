---
ticker: NTNX
name: "Nutanix, Inc."
pillar: AI_INFRA
tier: NEUTRAL
net_score: 81.51
quant_composite_score: 90.75
market_cap: 13103449370.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 5.53
s5_sv_pct: 51.29
s5_dtc: 4.81
s5_pc_vol: 0.363
s5_em_5d_pct: 5.36
s5_div: -0.204
s5_wc_mat: null
s5_updated: "2026-12-09"
tags:
- pillar/ai_infra
- etf/qtum
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
wiki_state_hash: ec21e88a3171ab3383de77da4914fa2367e1b1dee5c91aaa29e1ef44a5b0a1c7
---

# Nutanix, Inc. (NTNX)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 81.51 / 90.75 |
| Market Cap | $13.10B (Sweet Spot $2B-$80B: Yes) |
| Price | 48.07 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 1.063 / 0.093 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.4071 / 0.7363 / 0.553 |
| Primary 0.45d Spread / OI / DTE | 31.25% / 2203 / 37 |
| 25d Skew Norm / 5d Delta | 0.1204 / N/A |
| 25d Call Wing (Spread / OI) | 100.00% / 344.0 |
| 25d Put Wing (Spread / OI) | 103.03% / 85.0 |
| Risk Note |  | convexity_gate: spread 31.2% |

## Catalyst & Constituent ETFs

- Earnings: 2026-11-24 (days: -15, tag: POST_EARNINGS_DRIFT)
- Constituent ETFs: QTUM (1.26%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-28 / CALL |
| Triage / Kill Risk / Score Adj | PASS / 55% / -5.0 |
| 10-K Corpus / Degraded | 7599 chars / No |
| Primary Risk | CEO departure creates leadership vacuum risk; AltmanZ 1.83 indicates borderline solvency; thin liquidity amplifies execution risk for 30-60 DTE call. |
| Tribunal Summary | CEO departure is a major governance red flag coinciding with borderline AltmanZ (1.83). While MFI14 is oversold, the leadership transition introduces significant execution uncertainty for a short-dated call. Thin liquidity exacerbates slippage risk. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-09)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[NTAP]], [[P]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 5.53 | 51.29% | 4.81 | 0.3634 | 5.36% | -0.2042 | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $70.27 was 46% above NTNX's recorded price of $47.94 (15 analysts)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on NTNX surged to 169% of volume, well above its 20-day avg of 17%
- **[medium] `price_sentiment_divergence`:** NTNX price up 4.1% with lower than average volume (2.34M vs 4.41M average, 0.5x), weak move that may not be sustainable

### Active Narratives
- Nutanix Shares Fall 15% as CEO Rajiv Ramaswami Plans Exit Alongside Fiscal Q1 Beat *(sent=-0.3333333333333333)*
<!-- STAGE5_END -->
