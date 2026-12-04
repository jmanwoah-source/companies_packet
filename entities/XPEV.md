---
ticker: XPEV
name: "XPeng Inc."
pillar: PHYSICAL_AI_ROBOTICS
tier: WATCHLIST
net_score: -73.35
quant_composite_score: 13.32
market_cap: 8816068561.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_PHYSICAL_AI_ROBOTICS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 8.09
s5_sv_pct: 46.09
s5_dtc: 5.11
s5_pc_vol: 0.22
s5_em_5d_pct: 7.91
s5_div: 0.003
s5_wc_mat: null
s5_updated: "2026-12-04"
tags:
- pillar/physical_ai_robotics
- etf/robo
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/watchlist
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
wiki_state_hash: 75b825b2dc0487fd7b289981e9072d694aabaa6886109fa92b5e9817c7e99023
---

# XPeng Inc. (XPEV)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_PHYSICAL_AI_ROBOTICS]] |
| Tier | WATCHLIST |
| Net Score / Quant Composite | -73.35 / 13.32 |
| Market Cap | $8.82B (Sweet Spot $2B-$80B: Yes) |
| Price | 9.28 |
| Options Gate / Structure | NOTE_LOW_LIQ / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.205 / 1.001 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.4620 / 0.7722 / 0.598 |
| Primary 0.45d Spread / OI / DTE | 93.67% / 0 / 49 |
| 25d Skew Norm / 5d Delta | 0.0167 / -0.0786 |
| 25d Call Wing (Spread / OI) | 192.00% / 0.0 |
| 25d Put Wing (Spread / OI) | 191.30% / 0.0 |
| Risk Note |  | convexity_gate: spread 93.7%; OI 0 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2026-11-16 (days: -18, tag: CLEAN_WINDOW)
- Constituent ETFs: ROBO (1.52%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-28 / PUT |
| Triage / Kill Risk / Score Adj | PASS / 35% / -3.0 |
| 10-K Corpus / Degraded | 9289 chars / No |
| Primary Risk | Margin expansion to 13% and positive OCF provide liquidity cushion. VW partnership and tech licensing create potential revenue floor, mitigating pure distress risk. |
| Tribunal Summary | While AltmanZ/Piotroski signal distress, the PUT thesis is weakened by improving unit economics (13% margin) and positive operating cash flow. The VW partnership and tech licensing strategy offer a fundamental turnaround narrative that could support the stock price despite the 'challenging environment'. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-04)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 8.09 | 46.09% | 5.11 | 0.2199 | 7.91% | 0.0027 | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $15.50 was 88% above XPEV's $8.24 price on Dec 4 (25 analysts)
- **[medium] `sentiment_price_divergence`:** XPEV sentiment reads bullish (0.50) while the share price fell 1.1% on Dec 3
- **[medium] `short_volume_ratio_spike`:** Short selling pressure on XPEV surged to 33% of volume, well above its 20-day avg of 18%

### Active Narratives
- XPeng Unveils Next-Gen IRON Humanoid and Turing Physical AI Architecture at AI Day, Targets January 2027 Mass Production *(sent=0.4166666666666667)*
- XPeng Posts Q3 Revenue Beat and Sets Q4 Outlook Amid Mixed Profit Trends *(sent=0.35)*
<!-- STAGE5_END -->
