---
ticker: ARM
name: "Arm Holdings plc American Depositary Shares"
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 35.9
quant_composite_score: 67.95
market_cap: 208917499414.0
execution_sweet_spot: false
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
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
- liquidity/thin_risk
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
wiki_state_hash: 51a9f6be5a6143289c666d60722e1b422990048bdeb547304b730f1e748eb0d6
---

# Arm Holdings plc American Depositary Shares (ARM)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 35.90 / 67.95 |
| Market Cap | $208.92B (Sweet Spot $2B-$80B: No) |
| Price | 195.25 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.710 / 0.390 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.7160 / 1.0275 / 0.697 |
| Primary 0.45d Spread / OI / DTE | 14.33% / 1148 / 59 |
| 25d Skew Norm / 5d Delta | 0.0462 / -0.0390 |
| 25d Call Wing (Spread / OI) | 39.10% / 525.0 |
| 25d Put Wing (Spread / OI) | 12.83% / 696.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-03 (days: 43, tag: CLEAN_WINDOW)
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
