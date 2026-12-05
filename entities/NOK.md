---
ticker: NOK
name: "Nokia Oyj"
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: -21.16
quant_composite_score: 39.42
market_cap: 44818770102.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 3.78
s5_sv_pct: 56.5
s5_dtc: 1.4
s5_pc_vol: 0.342
s5_em_5d_pct: 7.36
s5_div: -0.002
s5_wc_mat: null
s5_updated: "2026-12-04"
tags:
- pillar/nextgen_compute
- etf/qtum
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
- signal/sympathy_lag
wiki_state_hash: 5a24343fc09bb4a8314a6d6ee873f4956541c83588be60c2588a95cef2dc56c0
---

# Nokia Oyj (NOK)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -21.16 / 39.42 |
| Market Cap | $44.82B (Sweet Spot $2B-$80B: Yes) |
| Price | 7.92 |
| Options Gate / Structure | NOTE_LOW_LIQ / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.534 / 0.716 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.5843 / 0.7486 / 0.780 |
| Primary 0.45d Spread / OI / DTE | 57.78% / 6 / 49 |
| 25d Skew Norm / 5d Delta | 0.1925 / 0.1245 |
| 25d Call Wing (Spread / OI) | 77.55% / 9.0 |
| 25d Put Wing (Spread / OI) | 118.75% / 0.0 |
| Risk Note |  | convexity_gate: spread 57.8%; OI 6 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-28 (days: 54, tag: CLEAN_WINDOW)
- Constituent ETFs: QTUM (0.81%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-04)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]] | [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[CIEN]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 3.78 | 56.5% | 1.4 | 0.3421 | 7.36% | -0.0021 | None |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[CIEN]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $14.09 was 71% above NOK's $8.24 price on Dec 4 (12 analysts)
- **[medium] `short_volume_ratio_spike`:** Short selling pressure on NOK surged to 28% of volume, well above its 20-day avg of 19%
- **[medium] `short_volume_ratio_spike`:** Short selling pressure on NOK surged to 29% of volume, well above its 20-day avg of 18%
<!-- STAGE5_END -->
