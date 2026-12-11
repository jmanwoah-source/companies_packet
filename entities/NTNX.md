---
ticker: NTNX
name: "Nutanix, Inc."
pillar: AI_INFRA
tier: NEUTRAL
net_score: 78.84
quant_composite_score: 89.42
market_cap: 13103449370.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -1.18
s5_sv_pct: 64.26
s5_dtc: 2.28
s5_pc_vol: 0.081
s5_em_5d_pct: 5.98
s5_div: null
s5_wc_mat: null
s5_updated: "2026-12-11"
tags:
- pillar/ai_infra
- etf/qtum
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/sympathy_lag
wiki_state_hash: 8dfb752a78bc9066b46d0b7a516add12108d816e4b791521625cf14455169ab8
---

# Nutanix, Inc. (NTNX)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 78.84 / 89.42 |
| Market Cap | $13.10B (Sweet Spot $2B-$80B: Yes) |
| Price | 48.07 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.969 / 0.062 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.4571 / 0.7329 / 0.624 |
| Primary 0.45d Spread / OI / DTE | 45.54% / 662 / 35 |
| 25d Skew Norm / 5d Delta | 0.1468 / N/A |
| 25d Call Wing (Spread / OI) | 76.92% / 2203.0 |
| 25d Put Wing (Spread / OI) | 117.24% / 599.0 |
| Risk Note |  | convexity_gate: spread 45.5% |

## Catalyst & Constituent ETFs

- Earnings: 2026-11-24 (days: -17, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-11)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[NTAP]], [[P]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -1.18 | 64.26% | 2.28 | 0.0814 | 5.98% | None | None |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[P]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $70.27 was 51% above NTNX's recorded price of $46.25 (15 analysts)
- **[medium] `price_sentiment_divergence`:** NTNX price down 3.0% with lower than average volume (2.29M vs 4.51M average, 0.5x), weak move that may not be sustainable
- **[high] `short_volume_ratio_spike`:** Short selling pressure on NTNX surged to 267% of volume, well above its 20-day avg of 17%

### Active Narratives
- Nutanix Shares Fall 15% as CEO Rajiv Ramaswami Plans Exit Alongside Fiscal Q1 Beat *(sent=-0.3333333333333333)*
<!-- STAGE5_END -->
