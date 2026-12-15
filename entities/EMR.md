---
ticker: EMR
name: "Emerson Electric Co."
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: -12.18
quant_composite_score: 43.91
market_cap: 84692868000.0
execution_sweet_spot: false
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 16.77
s5_sv_pct: 45.12
s5_dtc: 3.77
s5_pc_vol: 0.36
s5_em_5d_pct: 4.54
s5_div: 0.124
s5_wc_mat: 0.123
s5_updated: "2026-12-15"
tags:
- pillar/energy_materials
- etf/grid
- etf/robo
- mcap/mega_corridor
- tier/neutral
- gate/approved
- liquidity/thin_risk
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: acfb0bb702d5e7081cdb44d5bd9338672c09fd487cd6386891f7f9759a711be0
---

# Emerson Electric Co. (EMR)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -12.18 / 43.91 |
| Market Cap | $84.69B (Sweet Spot $2B-$80B: No) |
| Price | 154.38 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.540 / 0.644 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.3678 / 0.4250 / 0.866 |
| Primary 0.45d Spread / OI / DTE | 17.91% / 1316 / 31 |
| 25d Skew Norm / 5d Delta | 0.0506 / -0.0301 |
| 25d Call Wing (Spread / OI) | 43.81% / 592.0 |
| 25d Put Wing (Spread / OI) | 29.21% / 252.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-02 (days: 49, tag: CLEAN_WINDOW)
- Constituent ETFs: ROBO (1.73%), GRID (0.45%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-15)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]] | [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[ETN]], [[HON]], [[ROK]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 16.77 | 45.12% | 3.77 | 0.3605 | 4.54% | 0.1236 | 0.123 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[HON]]

### PRO Anomalies
- **[medium] `price_sentiment_divergence`:** EMR price down 5.3% with significantly lower volume (0 vs 3.01M average, 0.0x), weak move that may not be sustainable
- **[medium] `sentiment_price_divergence`:** EMR sentiment reads bullish (0.22) while the share price fell 5.3% on Dec 9
- **[high] `short_volume_ratio_spike`:** Short selling pressure on EMR surged to 151% of volume, well above its 20-day avg of 16%
<!-- STAGE5_END -->
