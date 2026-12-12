---
ticker: AMAT
name: "Applied Materials, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 52.45
quant_composite_score: 76.22
market_cap: 245912039662.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -38.53
s5_sv_pct: 26.77
s5_dtc: 2.55
s5_pc_vol: 2.01
s5_em_5d_pct: 10.03
s5_div: -0.082
s5_wc_mat: 0.0
s5_updated: "2026-12-11"
tags:
- pillar/semi_subsystems
- etf/qtum
- etf/smh
- mcap/mega_corridor
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: 661bf0101c7e3d7156954667d6805d6d0c87ad3b5a9bd46f878a343a614c52d8
---

# Applied Materials, Inc. (AMAT)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 52.45 / 76.22 |
| Market Cap | $245.91B (Sweet Spot $2B-$80B: No) |
| Price | 309.87 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.665 / 0.170 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.6708 / 0.9132 / 0.735 |
| Primary 0.45d Spread / OI / DTE | 32.17% / 742 / 35 |
| 25d Skew Norm / 5d Delta | 0.1011 / -0.0199 |
| 25d Call Wing (Spread / OI) | 37.08% / 518.0 |
| 25d Put Wing (Spread / OI) | 42.82% / 748.0 |
| Risk Note |  | convexity_gate: spread 32.2% |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: SMH (3.97%), QTUM (0.85%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-12-05 / CALL |
| Triage / Kill Risk / Score Adj | PASS / 15% / +5.0 |
| 10-K Corpus / Degraded | 15500 chars / No |
| Primary Risk | Fortress balance sheet (AltmanZ 9.97), strong AI-driven backlog growth, no customer concentration or inventory stall risks identified in transcript. |
| Tribunal Summary | Thin short wing and low liquidity (IV 63%) pose execution risk, but fundamentals are pristine. Bearish sentiment anomaly (-5.7% move) contradicts strong guidance. No bull traps found. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-11)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[ACLS]], [[KLAC]], [[LRCX]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -38.53 | 26.77% | 2.55 | 2.0103 | 10.03% | -0.082 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $555.57 was 87% above AMAT's recorded price of $296.90 (35 analysts)
- **[medium] `short_interest_spike`:** Short interest in AMAT rose 31% to 21.93M shares (2.8% of float, ~2.6 days to cover)
- **[medium] `options_pc_ratio_extreme`:** AMAT put/call volume ratio reached the 98th percentile of its 1-year range (2.01): put activity is unusually heavy relative to this stock's own history.

### Active Narratives
- Nvidia Investors Urge a Deliberate CEO Search as Petition to Reinstate Huang Grows Ahead of Earnings *(sent=-0.3523809523809524)*
- Applied Materials Beats Q4 Estimates on 53% Revenue Growth, Guides Q1 Above $11 Billion on AI Demand *(sent=0.3928571428571429)*
<!-- STAGE5_END -->
