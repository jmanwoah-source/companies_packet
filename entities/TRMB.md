---
ticker: TRMB
name: "Trimble Inc."
pillar: AI_INFRA
tier: NEUTRAL
net_score: -55.1
quant_composite_score: 22.45
market_cap: 12927012826.0
execution_sweet_spot: true
options_gate: "NOTE_CONVEXITY"
conv_flag: "NO_DATA"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -10.65
s5_sv_pct: 50.55
s5_dtc: 3.3
s5_pc_vol: 0.146
s5_em_5d_pct: 5.57
s5_div: -0.057
s5_wc_mat: 0.0
s5_updated: "2026-12-23"
tags:
- pillar/ai_infra
- etf/grid
- etf/robo
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_convexity
- signal/skew_extreme
wiki_state_hash: f4532fb082e7c97c0a5a123546c96a7ecb88b03dce39e7fe52ba2f3876e5320d
---

# Trimble Inc. (TRMB)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -55.10 / 22.45 |
| Market Cap | $12.93B (Sweet Spot $2B-$80B: Yes) |
| Price | 56.39 |
| Options Gate / Structure | NOTE_CONVEXITY / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.241 / 0.768 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / NO_DATA |
| IV 45d / RV 20d / Vol Ratio | N/A / N/A / N/A |
| Primary 0.45d Spread / OI / DTE | N/A / N/A / N/A |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | 117.95% / 21.0 |
| 25d Put Wing (Spread / OI) | 156.76% / 541.0 |
| Risk Note |  | convexity_gate: no quoted contracts in 0.38-0.55 call delta band |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-09 (days: 48, tag: CLEAN_WINDOW)
- Constituent ETFs: ROBO (1.33%), GRID (0.06%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-23)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[ADSK]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -10.65 | 50.55% | 3.3 | 0.1456 | 5.57% | -0.057 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $74.64 was 31% above TRMB's recorded price of $56.67 (11 analysts)
- **[medium] `short_volume_ratio_spike`:** Short selling pressure on TRMB surged to 26% of volume, well above its 20-day avg of 14%
- **[medium] `mention_anomaly`:** TRMB experiencing significant mention volume spike: 60 mentions (2.5σ above its recent baseline)
<!-- STAGE5_END -->
