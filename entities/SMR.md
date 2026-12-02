---
ticker: SMR
name: "NuScale Power Corporation"
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: -8.8
quant_composite_score: 45.6
market_cap: 1037659224.0
execution_sweet_spot: false
options_gate: "NOTE_CONVEXITY"
conv_flag: "NO_DATA"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "UNKNOWN"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 34.9
s5_sv_pct: 43.54
s5_dtc: 2.88
s5_pc_vol: 0.178
s5_em_5d_pct: 12.78
s5_div: -0.12
s5_wc_mat: 0.0
s5_updated: "2026-12-02"
tags:
- pillar/energy_materials
- etf/ura
- mcap/small
- tier/neutral
- gate/note_convexity
- action/veto_squeeze
- signal/squeeze_veto
wiki_state_hash: 8550483ef55a5d83c634dec677b0ddc9e5bcbdf48d45e5692f0b84605e5a9aab
---

# NuScale Power Corporation (SMR)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -8.80 / 45.60 |
| Market Cap | $1.04B (Sweet Spot $2B-$80B: No) |
| Price | 3.48 |
| Options Gate / Structure | NOTE_CONVEXITY / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / UNKNOWN |
| Bull / Bear Edge | 0.450 / 0.525 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / NO_DATA |
| IV 45d / RV 20d / Vol Ratio | N/A / N/A / N/A |
| Primary 0.45d Spread / OI / DTE | N/A / N/A / N/A |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | N/A / N/A |
| 25d Put Wing (Spread / OI) | N/A / N/A |
| Risk Note |  | convexity_gate: empty option chain |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: URA (1.68%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-02)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[OKLO]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 34.9 | 43.54% | 2.88 | 0.1785 | 12.78% | -0.12 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $8.09 sits 110% above current price $3.85 for SMR (16 analysts)
- **[medium] `options_oi_wall_concentration`:** SMR has a large put open-interest wall at the $2.50 strike for 2026-12-11: 22,409 contracts, 18% of all put open interest. Large walls often act as reference levels into expiry.
- **[medium] `sentiment_price_divergence`:** SMR sentiment reads bearish (-0.22) while the share price rose 7.1% on Nov 27
<!-- STAGE5_END -->
