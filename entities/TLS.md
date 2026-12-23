---
ticker: TLS
name: "Telos Corporation"
pillar: DEFENSE
tier: NEUTRAL
net_score: 13.51
quant_composite_score: 56.75
market_cap: 850041480.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "RICH_VOL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 0.0
s5_sv_pct: 51.54
s5_dtc: 1.64
s5_pc_vol: 0.556
s5_em_5d_pct: 11.55
s5_div: 0.0
s5_wc_mat: 0.0
s5_updated: "2026-12-23"
tags:
- pillar/defense
- etf/jedi
- mcap/small
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
wiki_state_hash: 0b58d6b17df21972278641228e1033d91c2927d787e96548d503caa15fad8246
---

# Telos Corporation (TLS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 13.51 / 56.75 |
| Market Cap | $850.0M (Sweet Spot $2B-$80B: No) |
| Price | 11.56 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.409 / 0.294 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / RICH_VOL |
| IV 45d / RV 20d / Vol Ratio | 0.8689 / 0.5961 / 1.458 |
| Primary 0.45d Spread / OI / DTE | 82.35% / 99 / 58 |
| 25d Skew Norm / 5d Delta | 0.0987 / N/A |
| 25d Call Wing (Spread / OI) | 176.47% / 44.0 |
| 25d Put Wing (Spread / OI) | 62.07% / 24.0 |
| Risk Note |  | convexity_gate: spread 82.4%; OI 99 < 100 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: JEDI (1.94%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-23)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[CACI]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 0.0 | 51.54% | 1.64 | 0.5556 | 11.55% | 0.0 | 0.0 |

### PRO Anomalies
- **[medium] `sentiment_price_divergence`:** TLS sentiment reads bullish (0.50) while the share price fell 1.9% on Dec 22
- **[medium] `analyst_target_divergence`:** Analyst mean target $8.58 was 25% below TLS's recorded price of $11.59 (6 analysts)
- **[medium] `short_volume_ratio_spike`:** Short selling pressure on TLS surged to 21% of volume, well above its 20-day avg of 13%
<!-- STAGE5_END -->
