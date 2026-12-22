---
ticker: XPEV
name: "XPeng Inc."
pillar: PHYSICAL_AI_ROBOTICS
tier: WATCHLIST
net_score: -81.71
quant_composite_score: 9.15
market_cap: 8887319115.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_PHYSICAL_AI_ROBOTICS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 18.42
s5_sv_pct: 31.29
s5_dtc: 4.09
s5_pc_vol: 0.858
s5_em_5d_pct: 7.49
s5_div: 0.167
s5_wc_mat: null
s5_updated: "2026-12-18"
tags:
- pillar/physical_ai_robotics
- etf/robo
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/watchlist
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
wiki_state_hash: 938e05f71f681d629c034c3bf5713d9ffc1a091c703877b9b50385a765655bc6
---

# XPeng Inc. (XPEV)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_PHYSICAL_AI_ROBOTICS]] |
| Tier | WATCHLIST |
| Net Score / Quant Composite | -81.71 / 9.15 |
| Market Cap | $8.89B (Sweet Spot $2B-$80B: Yes) |
| Price | 9.36 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.161 / 1.137 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.5683 / 0.6377 / 0.891 |
| Primary 0.45d Spread / OI / DTE | 35.03% / 728 / 59 |
| 25d Skew Norm / 5d Delta | -0.2314 / -0.5025 |
| 25d Call Wing (Spread / OI) | 86.57% / 187.0 |
| 25d Put Wing (Spread / OI) | 96.97% / 21.0 |
| Risk Note |  | convexity_gate: spread 35.0% |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: ROBO (1.38%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-12-17 / PUT |
| Triage / Kill Risk / Score Adj | PASS / 23% / +2.0 |
| 10-K Corpus / Degraded | 10325 chars / No |
| Primary Risk | No immediate bear trap floor. High sentiment divergence (bullish crowd vs falling price) is a short-term risk, but fundamental distress (Z=0.51) dominates 30-60 DTE thesis. |
| Tribunal Summary | XPeng shows operational improvement (margin expansion, record deliveries) and strategic partnerships (VW, AI tech licensing). However, AltmanZ=0.51 and PiotroskiF=2 confirm severe financial fragility. The 'bullish' social sentiment is a potential short-term squeeze risk, but lacks the fortress balance sheet or cash flow inflection to sustain a rally against macro headwinds. No buyout floor or guid |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-18)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 18.42 | 31.29% | 4.09 | 0.8575 | 7.49% | 0.167 | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $15.02 was 70% above XPEV's recorded price of $8.82 (25 analysts)
- **[medium] `price_sentiment_divergence`:** XPEV price up 2.3% with significantly lower volume (0 vs 9.41M average, 0.0x), weak move that may not be sustainable
- **[medium] `sentiment_price_divergence`:** XPEV sentiment reads bullish (0.41) while the share price fell 3.3% on Dec 16

### Active Narratives
- Tesla Shareholder Meeting: Musk Eyes EU and China FSD Approval This Month, Floats a Cybercab Every 5 Seconds *(sent=0.1904761904761905)*
- XPeng Unveils Next-Gen IRON Humanoid and Turing Physical AI Architecture at AI Day, Targets January 2027 Mass Production *(sent=0.4166666666666667)*
<!-- STAGE5_END -->
