---
ticker: ALB
name: "Albemarle Corporation"
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: -57.56
quant_composite_score: 21.22
market_cap: 9276754230.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "RICH_VOL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 29.4
s5_sv_pct: 52.65
s5_dtc: 5.43
s5_pc_vol: 0.498
s5_em_5d_pct: 6.67
s5_div: 0.145
s5_wc_mat: 0.0
s5_updated: "2026-12-15"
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
wiki_state_hash: 323b2e7d893ce3ee79b3a00a78544740f94be65ce1520319eff9795b44e38357
---

# Albemarle Corporation (ALB)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -57.56 / 21.22 |
| Market Cap | $9.28B (Sweet Spot $2B-$80B: Yes) |
| Price | 78.61 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.141 / 0.699 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / RICH_VOL |
| IV 45d / RV 20d / Vol Ratio | 0.5253 / 0.4375 / 1.201 |
| Primary 0.45d Spread / OI / DTE | 34.07% / 1397 / 31 |
| 25d Skew Norm / 5d Delta | 0.0596 / -0.0475 |
| 25d Call Wing (Spread / OI) | 33.33% / 822.0 |
| 25d Put Wing (Spread / OI) | 18.49% / 4600.0 |
| Risk Note |  | convexity_gate: spread 34.1% |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-10 (days: 57, tag: CLEAN_WINDOW)
- Constituent ETFs: REMX (8.39%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-15)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 29.4 | 52.65% | 5.43 | 0.4985 | 6.67% | 0.1455 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $128.60 was 64% above ALB's recorded price of $78.18 (21 analysts)
- **[medium] `price_sentiment_divergence`:** ALB price down 4.5% with significantly lower volume (0 vs 2.22M average, 0.0x), weak move that may not be sustainable
- **[medium] `sentiment_price_divergence`:** ALB sentiment reads bearish (-0.33) while the share price rose 2.7% on Dec 9
<!-- STAGE5_END -->
