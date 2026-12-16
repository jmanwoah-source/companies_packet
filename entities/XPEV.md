---
ticker: XPEV
name: "XPeng Inc."
pillar: PHYSICAL_AI_ROBOTICS
tier: WATCHLIST
net_score: -80.25
quant_composite_score: 9.87
market_cap: 8464565827.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_PHYSICAL_AI_ROBOTICS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 1.58
s5_sv_pct: 31.0
s5_dtc: 4.09
s5_pc_vol: 0.188
s5_em_5d_pct: 7.97
s5_div: 0.072
s5_wc_mat: null
s5_updated: "2026-12-16"
tags:
- pillar/physical_ai_robotics
- etf/robo
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/watchlist
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
wiki_state_hash: f470bed67af4b9745ce851a0606788350f44ad049bf88ae4bd1c1cef0a73696a
---

# XPeng Inc. (XPEV)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_PHYSICAL_AI_ROBOTICS]] |
| Tier | WATCHLIST |
| Net Score / Quant Composite | -80.25 / 9.87 |
| Market Cap | $8.46B (Sweet Spot $2B-$80B: Yes) |
| Price | 8.91 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.170 / 1.109 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.5302 / 0.7935 / 0.668 |
| Primary 0.45d Spread / OI / DTE | 24.00% / 6681 / 30 |
| 25d Skew Norm / 5d Delta | -0.0562 / -0.2725 |
| 25d Call Wing (Spread / OI) | 13.33% / 9164.0 |
| 25d Put Wing (Spread / OI) | 53.06% / 5649.0 |
| Risk Note |  | convexity_gate: spread 24.0% |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: ROBO (1.40%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-12-15 / PUT |
| Triage / Kill Risk / Score Adj | CAUTION / 37% / -2.0 |
| 10-K Corpus / Degraded | 10361 chars / No |
| Primary Risk | No severe bear trap floor. Margin improvement and VW partnership provide moderate support, but high distress metrics (Z=0.51) confirm fragility. |
| Tribunal Summary | XPeng shows operational improvement (13% veh margin, >2B RMB OCF) and strategic VW partnership, creating a MODERATE bear trap floor. However, AltmanZ=0.51 and PiotroskiF=2 signal severe financial distress. No fortress cash or backlog inflection to offset fundamental weakness. PUT thesis supported by distress, not short squeeze. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-16)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 1.58 | 31.0% | 4.09 | 0.1881 | 7.97% | 0.0719 | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $15.00 was 68% above XPEV's recorded price of $8.91 (25 analysts)
- **[medium] `price_sentiment_divergence`:** XPEV price down 3.4% with significantly lower volume (0 vs 9.52M average, 0.0x), weak move that may not be sustainable
- **[medium] `price_sentiment_divergence`:** XPEV price up 3.5% with significantly lower volume (0 vs 9.44M average, 0.0x), weak move that may not be sustainable

### Active Narratives
- Tesla Shareholder Meeting: Musk Eyes EU and China FSD Approval This Month, Floats a Cybercab Every 5 Seconds *(sent=0.1904761904761905)*
- XPeng Unveils Next-Gen IRON Humanoid and Turing Physical AI Architecture at AI Day, Targets January 2027 Mass Production *(sent=0.4166666666666667)*
<!-- STAGE5_END -->
