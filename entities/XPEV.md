---
ticker: XPEV
name: "XPeng Inc."
pillar: PHYSICAL_AI_ROBOTICS
tier: NEUTRAL
net_score: -80.06
quant_composite_score: 9.97
market_cap: 9148571146.0
execution_sweet_spot: true
options_gate: "NOTE_CONVEXITY"
conv_flag: "NO_DATA"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_PHYSICAL_AI_ROBOTICS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 13.65
s5_sv_pct: 35.72
s5_dtc: 4.45
s5_pc_vol: 0.141
s5_em_5d_pct: 6.87
s5_div: 0.101
s5_wc_mat: null
s5_updated: "2026-12-28"
tags:
- pillar/physical_ai_robotics
- etf/robo
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_convexity
- action/veto_squeeze
- signal/squeeze_veto
wiki_state_hash: d0b658509bf219e6aa8e0ea5a9048dca881aaa363df3eaba0c270c8927edcef1
---

# XPeng Inc. (XPEV)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_PHYSICAL_AI_ROBOTICS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -80.06 / 9.97 |
| Market Cap | $9.15B (Sweet Spot $2B-$80B: Yes) |
| Price | 9.63 |
| Options Gate / Structure | NOTE_CONVEXITY / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.053 / 0.988 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / NO_DATA |
| IV 45d / RV 20d / Vol Ratio | N/A / N/A / N/A |
| Primary 0.45d Spread / OI / DTE | N/A / N/A / 53 |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | 87.18% / 463.0 |
| 25d Put Wing (Spread / OI) | 24.56% / 165.0 |
| Risk Note |  | convexity_gate: no quoted contracts in 0.38-0.55 call delta band |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: ROBO (1.75%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-12-26 / PUT |
| Triage / Kill Risk / Score Adj | PASS / 15% / +5.0 |
| 10-K Corpus / Degraded | 10319 chars / No |
| Primary Risk | No bear trap signals. High distress (Z=0.54) and weak fundamentals (F=1) confirm PUT thesis. No liquidity cushion or turnaround inflection detected. |
| Tribunal Summary | Transcript highlights 'demand and cost front' challenges despite delivery growth. AltmanZ=0.54 confirms severe distress risk. No fortress balance sheet or hidden backlog inflection to support a rebound floor. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-28)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 13.65 | 35.72% | 4.45 | 0.1408 | 6.87% | 0.1011 | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $15.07 was 56% above XPEV's recorded price of $9.63 (25 analysts)
- **[medium] `volume_drop_anomaly`:** XPEV shows unusual volume drop: 4.15M vs 9.87M average (0.4x normal), indicating decreased interest or consolidation phase
- **[medium] `sentiment_price_divergence`:** XPEV sentiment reads bullish (0.31) while the share price fell 4.3% on Dec 23

### Active Narratives
- Tesla Shareholder Meeting: Musk Eyes EU and China FSD Approval This Month, Floats a Cybercab Every 5 Seconds *(sent=0.1904761904761905)*
- XPeng Unveils Next-Gen IRON Humanoid and Turing Physical AI Architecture at AI Day, Targets January 2027 Mass Production *(sent=0.4166666666666667)*
<!-- STAGE5_END -->
