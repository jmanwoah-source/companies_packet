---
ticker: ARM
name: "Arm Holdings plc American Depositary Shares"
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 21.06
quant_composite_score: 60.53
market_cap: 208917499414.0
execution_sweet_spot: false
options_gate: "NOTE_CONVEXITY"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: "NORMAL"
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
- gate/note_convexity
- liquidity/normal
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
wiki_state_hash: e9e37cfef48b0c126951619c59b51065161eb32be1f488301a33049caf0784da
---

# Arm Holdings plc American Depositary Shares (ARM)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 21.06 / 60.53 |
| Market Cap | $208.92B (Sweet Spot $2B-$80B: No) |
| Price | 195.25 |
| Options Gate / Structure | NOTE_CONVEXITY / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | NORMAL / THIN_SHORT_WING |
| Bull / Bear Edge | 0.582 / 0.400 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.6631 / 1.1890 / 0.558 |
| Primary 0.45d Spread / OI / DTE | 9.87% / 14 / 42 |
| 25d Skew Norm / 5d Delta | 0.0658 / 0.0015 |
| 25d Call Wing (Spread / OI) | 9.95% / 47.0 |
| 25d Put Wing (Spread / OI) | 13.79% / 31.0 |
| Risk Note |  | convexity_gate: OI 14 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-03 (days: 46, tag: CLEAN_WINDOW)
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
