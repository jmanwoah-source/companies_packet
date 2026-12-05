---
ticker: PL
name: "Planet Labs PBC"
pillar: DEFENSE
tier: NEUTRAL
net_score: -34.18
quant_composite_score: 32.91
market_cap: 3849403740.0
execution_sweet_spot: true
options_gate: "NOTE_EARNINGS"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 20.5
s5_sv_pct: 54.25
s5_dtc: 4.55
s5_pc_vol: 0.281
s5_em_5d_pct: 14.85
s5_div: -0.051
s5_wc_mat: 0.182
s5_updated: "2026-12-04"
tags:
- pillar/defense
- etf/jedi
- etf/shld
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_earnings
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
wiki_state_hash: 4609b49530d472d40aaaf8ccf6fd246c41683fd9763696999db8d157a028f474
---

# Planet Labs PBC (PL)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -34.18 / 32.91 |
| Market Cap | $3.85B (Sweet Spot $2B-$80B: Yes) |
| Price | 11.31 |
| Options Gate / Structure | NOTE_EARNINGS / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.391 / 0.694 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 1.0196 / 0.9835 / 1.037 |
| Primary 0.45d Spread / OI / DTE | 80.00% / 0 / 49 |
| 25d Skew Norm / 5d Delta | -0.3036 / -0.4391 |
| 25d Call Wing (Spread / OI) | 184.00% / 0.0 |
| 25d Put Wing (Spread / OI) | 153.85% / 0.0 |
| Risk Note |  | convexity_gate: spread 80.0%; OI 0 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2026-12-10 (days: 5, tag: EARNINGS_BINARY_AVOID)
- Constituent ETFs: JEDI (2.99%), SHLD (0.59%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-04)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 20.5 | 54.25% | 4.55 | 0.2811 | 14.85% | -0.0506 | 0.182 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $29.23 was 139% above PL's $12.19 price on Dec 4 (12 analysts)
- **[medium] `mention_anomaly`:** PL experiencing significant mention volume spike: 42 mentions (2.2σ above its recent baseline)
- **[medium] `earnings_upcoming`:** Planet Labs PBC (PL) reports earnings on 2026-12-10 (after close). Estimated EPS: $-0.03 (Q3 2027)
<!-- STAGE5_END -->
