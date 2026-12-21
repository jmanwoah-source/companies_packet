---
ticker: ARM
name: "Arm Holdings plc American Depositary Shares"
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 32.74
quant_composite_score: 66.37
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
s5_d30: 28.92
s5_sv_pct: 56.47
s5_dtc: 3.29
s5_pc_vol: 0.878
s5_em_5d_pct: 10.31
s5_div: -0.086
s5_wc_mat: null
s5_updated: "2026-12-18"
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
wiki_state_hash: 46bcb76a83392a49ecb2ff90def34cbdc2fb5c24f97bd6a9caf461691ca2cede
---

# Arm Holdings plc American Depositary Shares (ARM)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 32.74 / 66.37 |
| Market Cap | $208.92B (Sweet Spot $2B-$80B: No) |
| Price | 195.25 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | NORMAL / OK |
| Bull / Bear Edge | 0.670 / 0.382 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.6749 / 1.1827 / 0.571 |
| Primary 0.45d Spread / OI / DTE | 11.85% / 589 / 60 |
| 25d Skew Norm / 5d Delta | 0.0824 / 0.0159 |
| 25d Call Wing (Spread / OI) | 10.05% / 513.0 |
| 25d Put Wing (Spread / OI) | 11.97% / 258.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-03 (days: 44, tag: CLEAN_WINDOW)
- Constituent ETFs: SMH (0.97%), QTUM (0.84%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-18)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 28.92 | 56.47% | 3.29 | 0.8781 | 10.31% | -0.0856 | None |

### PRO Anomalies
- **[medium] `analyst_called_it`:** ARM rose 26.6% over the 5 sessions to Dec 17. Srini Pajjuri at RBC Capital raised its price target to $300 on Nov 5, 35 days before the move began. Of the 8 firms that published a price target on ARM in the 90 days before the move, 2 had revised upward, 4 had revised downward and 2 left targets unchanged.
- **[medium] `analyst_target_divergence`:** Analyst mean target $267.73 was 39% above ARM's recorded price of $192.60 (40 analysts)
- **[medium] `price_sentiment_divergence`:** ARM price up 12.8% with significantly lower volume (0 vs 5.85M average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
