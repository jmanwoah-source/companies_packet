---
ticker: ALB
name: "Albemarle Corporation"
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: -46.4
quant_composite_score: 26.8
market_cap: 9591840527.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "RICH_VOL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "NORMAL"
short_wing_warning: "OK"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 21.34
s5_sv_pct: 61.76
s5_dtc: 5.43
s5_pc_vol: 5.551
s5_em_5d_pct: 6.6
s5_div: -0.029
s5_wc_mat: 0.0
s5_updated: "2026-12-24"
tags:
- pillar/energy_materials
- etf/remx
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/approved
- liquidity/normal
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
wiki_state_hash: 2ea37397f1b6195c05501b75473e9c67eb8ab319140de7be26e50c95e489fde2
---

# Albemarle Corporation (ALB)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -46.40 / 26.80 |
| Market Cap | $9.59B (Sweet Spot $2B-$80B: Yes) |
| Price | 81.28 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | NORMAL / OK |
| Bull / Bear Edge | 0.208 / 0.635 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / RICH_VOL |
| IV 45d / RV 20d / Vol Ratio | 0.5200 / 0.4021 / 1.293 |
| Primary 0.45d Spread / OI / DTE | 11.86% / 349 / 57 |
| 25d Skew Norm / 5d Delta | 0.0002 / -0.0241 |
| 25d Call Wing (Spread / OI) | 18.18% / 204.0 |
| 25d Put Wing (Spread / OI) | 10.35% / 763.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-10 (days: 48, tag: CLEAN_WINDOW)
- Constituent ETFs: REMX (8.47%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-24)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 21.34 | 61.76% | 5.43 | 5.5512 | 6.6% | -0.0291 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $123.84 was 50% above ALB's recorded price of $82.54 (21 analysts)
- **[high] `options_pc_ratio_extreme`:** ALB put/call volume ratio reached the 100th percentile of its 1-year range (5.55): put activity is unusually heavy relative to this stock's own history.
- **[medium] `sentiment_price_divergence`:** ALB sentiment reads bearish (-0.13) while the share price rose 3.6% on Dec 21
<!-- STAGE5_END -->
