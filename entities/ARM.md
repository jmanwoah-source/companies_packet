---
ticker: ARM
name: "Arm Holdings plc American Depositary Shares"
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 41.5
quant_composite_score: 70.75
market_cap: 208917499414.0
execution_sweet_spot: false
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "NORMAL"
short_wing_warning: "OK"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 18.51
s5_sv_pct: 56.84
s5_dtc: 3.29
s5_pc_vol: 0.82
s5_em_5d_pct: 9.42
s5_div: -0.099
s5_wc_mat: null
s5_updated: "2026-12-23"
tags:
- pillar/semi_subsystems
- etf/qtum
- etf/smh
- mcap/mega_corridor
- tier/neutral
- gate/approved
- liquidity/normal
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
wiki_state_hash: 157f62a0cd3067c4d7595f2ac08142e2160316e93a4d47cae88c8462da06d4bf
---

# Arm Holdings plc American Depositary Shares (ARM)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 41.50 / 70.75 |
| Market Cap | $208.92B (Sweet Spot $2B-$80B: No) |
| Price | 195.25 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | NORMAL / OK |
| Bull / Bear Edge | 0.757 / 0.382 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.7027 / 0.9164 / 0.767 |
| Primary 0.45d Spread / OI / DTE | 11.26% / 1343 / 58 |
| 25d Skew Norm / 5d Delta | 0.0418 / -0.0240 |
| 25d Call Wing (Spread / OI) | 6.90% / 283.0 |
| 25d Put Wing (Spread / OI) | 5.78% / 1072.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-03 (days: 42, tag: CLEAN_WINDOW)
- Constituent ETFs: SMH (0.97%), QTUM (0.84%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-23)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[CEVA]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 18.51 | 56.84% | 3.29 | 0.8198 | 9.42% | -0.0992 | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $264.91 was 41% above ARM's recorded price of $187.13 (40 analysts)
- **[medium] `price_sentiment_divergence`:** ARM price down 5.1% with significantly lower volume (0 vs 6.09M average, 0.0x), weak move that may not be sustainable
- **[medium] `analyst_called_it`:** ARM rose 26.6% over the 5 sessions to Dec 17. Srini Pajjuri at RBC Capital raised its price target to $300 on Nov 5, 35 days before the move began. Of the 8 firms that published a price target on ARM in the 90 days before the move, 2 had revised upward, 4 had revised downward and 2 left targets unchanged.
<!-- STAGE5_END -->
