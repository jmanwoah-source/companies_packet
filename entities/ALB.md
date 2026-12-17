---
ticker: ALB
name: "Albemarle Corporation"
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: -78.89
quant_composite_score: 10.55
market_cap: 9276754230.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 32.35
s5_sv_pct: 64.38
s5_dtc: 5.43
s5_pc_vol: 0.64
s5_em_5d_pct: 6.94
s5_div: 0.131
s5_wc_mat: 0.0
s5_updated: "2026-12-17"
tags:
- pillar/energy_materials
- etf/remx
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
wiki_state_hash: ae1f71b7f49e4cc3c925a2b971585d9497dfed70b3a480f59958f92496c17e53
---

# Albemarle Corporation (ALB)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -78.89 / 10.55 |
| Market Cap | $9.28B (Sweet Spot $2B-$80B: Yes) |
| Price | 78.61 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.115 / 1.024 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.4267 / 0.4082 / 1.045 |
| Primary 0.45d Spread / OI / DTE | 42.84% / 5 / 43 |
| 25d Skew Norm / 5d Delta | 0.1619 / 0.0302 |
| 25d Call Wing (Spread / OI) | 58.70% / 2.0 |
| 25d Put Wing (Spread / OI) | 36.68% / 0.0 |
| Risk Note |  | convexity_gate: spread 42.8%; OI 5 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-10 (days: 55, tag: CLEAN_WINDOW)
- Constituent ETFs: REMX (8.39%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-17)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 32.35 | 64.38% | 5.43 | 0.6399 | 6.94% | 0.131 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $127.98 was 63% above ALB's recorded price of $78.25 (21 analysts)
- **[medium] `sentiment_price_divergence`:** ALB sentiment reads bearish (-0.40) while the share price rose 1.9% on Dec 16
- **[medium] `price_sentiment_divergence`:** ALB price down 4.5% with significantly lower volume (0 vs 2.22M average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
