---
ticker: XPEV
name: "XPeng Inc."
pillar: PHYSICAL_AI_ROBOTICS
tier: WATCHLIST
net_score: -81.15
quant_composite_score: 9.42
market_cap: 9148571146.0
execution_sweet_spot: true
options_gate: "NOTE_CONVEXITY"
conv_flag: "NO_DATA"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_PHYSICAL_AI_ROBOTICS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -25.58
s5_sv_pct: 41.02
s5_dtc: 4.45
s5_pc_vol: 0.355
s5_em_5d_pct: 8.18
s5_div: 0.061
s5_wc_mat: null
s5_updated: "2026-12-30"
tags:
- pillar/physical_ai_robotics
- etf/robo
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/watchlist
- gate/note_convexity
wiki_state_hash: 46fa6abd0bbd96451aa9acce12da9e67972af82432b99fd85834b0697cb5f1be
---

# XPeng Inc. (XPEV)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_PHYSICAL_AI_ROBOTICS]] |
| Tier | WATCHLIST |
| Net Score / Quant Composite | -81.15 / 9.42 |
| Market Cap | $9.15B (Sweet Spot $2B-$80B: Yes) |
| Price | 9.63 |
| Options Gate / Structure | NOTE_CONVEXITY / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.050 / 1.012 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / NO_DATA |
| IV 45d / RV 20d / Vol Ratio | N/A / N/A / N/A |
| Primary 0.45d Spread / OI / DTE | N/A / N/A / 51 |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | 37.04% / 598.0 |
| 25d Put Wing (Spread / OI) | 136.84% / 193.0 |
| Risk Note |  | convexity_gate: no quoted contracts in 0.38-0.55 call delta band |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: ROBO (1.75%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-12-30 / PUT |
| Triage / Kill Risk / Score Adj | CAUTION / 42% / -5.0 |
| 10-K Corpus / Degraded | 10331 chars / No |
| Primary Risk | No fortress balance sheet (Z=0.54). Margin improvement is fragile. AI/Robotics narrative is speculative (2027 mass prod), not near-term cash flow. High short interest (41%) creates squeeze risk. |
| Tribunal Summary | PUT thesis supported by severe distress (Z=0.54, F=1). However, bear trap risk exists: 1) Q3 margin expansion (13% vehicle) provides temporary liquidity cushion. 2) Speculative AI/Robotics narrative (IRON, VW partnership) fuels retail/analyst hype (62% target divergence). 3) High short interest (41%) creates short-squeeze vulnerability. No explicit guidance cut, but no raise either. Fragile fundam |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-30)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -25.58 | 41.02% | 4.45 | 0.3552 | 8.18% | 0.0614 | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $15.11 was 62% above XPEV's recorded price of $9.31 (25 analysts)
- **[medium] `mention_anomaly`:** XPEV experiencing significant mention volume spike: 62 mentions (2.5σ above its recent baseline)
- **[medium] `price_sentiment_divergence`:** XPEV price up 2.6% with significantly lower volume (0 vs 10.46M average, 0.0x), weak move that may not be sustainable

### Active Narratives
- Tesla Shareholder Meeting: Musk Eyes EU and China FSD Approval This Month, Floats a Cybercab Every 5 Seconds *(sent=0.1904761904761905)*
- XPeng Unveils Next-Gen IRON Humanoid and Turing Physical AI Architecture at AI Day, Targets January 2027 Mass Production *(sent=0.4166666666666667)*
<!-- STAGE5_END -->
