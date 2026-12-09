---
ticker: PENG
name: "Penguin Solutions, Inc."
pillar: AI_INFRA
tier: NEUTRAL
net_score: -34.96
quant_composite_score: 32.52
market_cap: 2638573320.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 0.0
s5_sv_pct: 49.18
s5_dtc: 2.36
s5_pc_vol: 0.735
s5_em_5d_pct: 14.98
s5_div: 0.356
s5_wc_mat: null
s5_updated: "2026-12-09"
tags:
- pillar/ai_infra
- etf/xsd
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
wiki_state_hash: 847176f935ee998562299766e5be13d14930212d9a0b116d5492054c875f8fdc
---

# Penguin Solutions, Inc. (PENG)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -34.96 / 32.52 |
| Market Cap | $2.64B (Sweet Spot $2B-$80B: Yes) |
| Price | 43.80 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.463 / 0.773 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.9522 / 1.1887 / 0.801 |
| Primary 0.45d Spread / OI / DTE | 33.58% / 406 / 37 |
| 25d Skew Norm / 5d Delta | 0.1188 / N/A |
| 25d Call Wing (Spread / OI) | 9.09% / 1176.0 |
| 25d Put Wing (Spread / OI) | 37.04% / 679.0 |
| Risk Note |  | convexity_gate: spread 33.6% |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-05 (days: 27, tag: PRE_EARNINGS_RUNUP)
- Constituent ETFs: XSD (2.36%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-09)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[SMCI]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 0.0 | 49.18% | 2.36 | 0.7353 | 14.98% | 0.3557 | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $85.63 was 114% above PENG's recorded price of $39.92 (8 analysts)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on PENG surged to 122% of volume, well above its 20-day avg of 16%
- **[medium] `sentiment_price_divergence`:** PENG sentiment reads bearish (-1.00) while the share price rose 2.3% on Dec 8
<!-- STAGE5_END -->
