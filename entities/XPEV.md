---
ticker: XPEV
name: "XPeng Inc."
pillar: PHYSICAL_AI_ROBOTICS
tier: WATCHLIST
net_score: -81.15
quant_composite_score: 9.42
market_cap: 8464565827.0
execution_sweet_spot: true
options_gate: "NOTE_CONVEXITY"
conv_flag: "NO_DATA"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_PHYSICAL_AI_ROBOTICS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 5.53
s5_sv_pct: 32.27
s5_dtc: 4.09
s5_pc_vol: 0.205
s5_em_5d_pct: 7.7
s5_div: 0.182
s5_wc_mat: null
s5_updated: "2026-12-14"
tags:
- pillar/physical_ai_robotics
- etf/robo
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/watchlist
- gate/note_convexity
- action/veto_squeeze
- signal/squeeze_veto
wiki_state_hash: 016651e7c87e9a4a10df66a8a83c8b056f2f2663f68555663762551fe050a644
---

# XPeng Inc. (XPEV)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_PHYSICAL_AI_ROBOTICS]] |
| Tier | WATCHLIST |
| Net Score / Quant Composite | -81.15 / 9.42 |
| Market Cap | $8.46B (Sweet Spot $2B-$80B: Yes) |
| Price | 8.91 |
| Options Gate / Structure | NOTE_CONVEXITY / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.050 / 1.012 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / NO_DATA |
| IV 45d / RV 20d / Vol Ratio | N/A / N/A / N/A |
| Primary 0.45d Spread / OI / DTE | N/A / N/A / 32 |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | N/A / N/A |
| 25d Put Wing (Spread / OI) | 108.33% / 5605.0 |
| Risk Note |  | convexity_gate: no quoted contracts in 0.38-0.55 call delta band |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: ROBO (1.40%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-12-12 / PUT |
| Triage / Kill Risk / Score Adj | CAUTION / 37% / -2.0 |
| 10-K Corpus / Degraded | 10330 chars / No |
| Primary Risk | No fortress cash/FCF balance sheet. High short interest (33%) and negative analyst grades (-1.0) confirm fragility, not a floor. Weak fundamentals (PiotroskiF=2) support PUT thesis. |
| Tribunal Summary | XPeng shows distress (AltmanZ 0.51, PiotroskiF 2). While Q3 margins improved, the balance sheet is weak. Bear trap risks are low; no fortress cash or major buyout floor exists. Short squeeze risk is present but driven by technicals, not fundamentals. PUT thesis supported by weak fundamentals and negative sentiment. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-14)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 5.53 | 32.27% | 4.09 | 0.2052 | 7.7% | 0.1817 | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $15.41 was 72% above XPEV's recorded price of $8.91 (25 analysts)
- **[medium] `price_sentiment_divergence`:** XPEV price up 7.2% with significantly lower volume (0 vs 9.87M average, 0.0x), weak move that may not be sustainable
- **[medium] `short_volume_ratio_spike`:** Short selling pressure on XPEV surged to 33% of volume, well above its 20-day avg of 21%

### Active Narratives
- Tesla Shareholder Meeting: Musk Eyes EU and China FSD Approval This Month, Floats a Cybercab Every 5 Seconds *(sent=0.1904761904761905)*
- XPeng Unveils Next-Gen IRON Humanoid and Turing Physical AI Architecture at AI Day, Targets January 2027 Mass Production *(sent=0.4166666666666667)*
<!-- STAGE5_END -->
