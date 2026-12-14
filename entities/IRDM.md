---
ticker: IRDM
name: "Iridium Communications Inc."
pillar: DEFENSE
tier: NEUTRAL
net_score: 48.49
quant_composite_score: 74.25
market_cap: 4841237295.0
execution_sweet_spot: true
options_gate: "NOTE_CONVEXITY"
conv_flag: "NO_DATA"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "UNKNOWN"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 0.0
s5_sv_pct: 50.12
s5_dtc: 3.63
s5_pc_vol: 0.007
s5_em_5d_pct: 7.15
s5_div: -0.05
s5_wc_mat: 0.0
s5_updated: "2026-12-14"
tags:
- pillar/defense
- etf/jedi
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_convexity
- action/veto_squeeze
- signal/squeeze_veto
- signal/sympathy_lag
wiki_state_hash: 97eff6b814d81980e35f4ad30764aaae736b4ce711775be4b787dd88e3954e5b
---

# Iridium Communications Inc. (IRDM)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 48.49 / 74.25 |
| Market Cap | $4.84B (Sweet Spot $2B-$80B: Yes) |
| Price | 45.68 |
| Options Gate / Structure | NOTE_CONVEXITY / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / UNKNOWN |
| Bull / Bear Edge | 0.725 / 0.275 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / NO_DATA |
| IV 45d / RV 20d / Vol Ratio | N/A / N/A / N/A |
| Primary 0.45d Spread / OI / DTE | N/A / N/A / 32 |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | N/A / N/A |
| 25d Put Wing (Spread / OI) | N/A / N/A |
| Risk Note |  | convexity_gate: no quoted contracts in 0.38-0.55 call delta band |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-11 (days: 59, tag: CLEAN_WINDOW)
- Constituent ETFs: JEDI (2.04%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-14)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]] | [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[ASTS]], [[VSAT]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 0.0 | 50.12% | 3.63 | 0.0071 | 7.15% | -0.05 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[ASTS]], [[VSAT]]

### PRO Anomalies
- **[medium] `sentiment_price_divergence`:** IRDM sentiment reads bullish (0.57) while the share price fell 0.5% on Dec 11
- **[medium] `sentiment_price_divergence`:** IRDM sentiment reads bullish (0.50) while the share price fell 0.8% on Dec 10
- **[high] `short_volume_ratio_spike`:** Short selling pressure on IRDM surged to 228% of volume, well above its 20-day avg of 19%
<!-- STAGE5_END -->
