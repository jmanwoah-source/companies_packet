---
ticker: XPEV
name: "XPeng Inc."
pillar: PHYSICAL_AI_ROBOTICS
tier: MIRAGE_SHORT
net_score: -73.74
quant_composite_score: 13.13
market_cap: 7666559621.0
execution_sweet_spot: true
options_gate: "NOTE_CONVEXITY"
conv_flag: "NO_DATA"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "UNKNOWN"
pillar_hub: "[[HUB_PHYSICAL_AI_ROBOTICS]]"
related_links: []
s5_action: "CLEAN_SHORT"
s5_d30: -16.16
s5_sv_pct: 51.56
s5_dtc: 5.11
s5_pc_vol: 0.292
s5_em_5d_pct: 7.63
s5_div: 0.078
s5_wc_mat: null
s5_updated: "2026-12-07"
tags:
- pillar/physical_ai_robotics
- etf/robo
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/mirage_short
- gate/note_convexity
- action/clean_short
wiki_state_hash: a58427f459f8c29194e0b7539f5eee7b71bb0e0f742ad452f449d31749489d9d
---

# XPeng Inc. (XPEV)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_PHYSICAL_AI_ROBOTICS]] |
| Tier | MIRAGE_SHORT |
| Net Score / Quant Composite | -73.74 / 13.13 |
| Market Cap | $7.67B (Sweet Spot $2B-$80B: Yes) |
| Price | 8.07 |
| Options Gate / Structure | NOTE_CONVEXITY / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / UNKNOWN |
| Bull / Bear Edge | 0.068 / 0.871 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / NO_DATA |
| IV 45d / RV 20d / Vol Ratio | N/A / N/A / N/A |
| Primary 0.45d Spread / OI / DTE | N/A / N/A / N/A |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | N/A / N/A |
| 25d Put Wing (Spread / OI) | N/A / N/A |
| Risk Note |  | convexity_gate: no quoted contracts in 0.38-0.55 call delta band |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: ROBO (1.27%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-12-07 / PUT |
| Triage / Kill Risk / Score Adj | PASS / 32% / -2.0 |
| 10-K Corpus / Degraded | 10292 chars / No |
| Primary Risk | No fortress balance sheet (Z=0.47). Weak fundamentals (F=2). Management admits demand/cost challenges. AI/Robotics narrative is speculative and does not offset near-term financial distress or margin pressure. |
| Tribunal Summary | PUT thesis supported by severe distress (Z=0.47, F=2). Management confirms demand/cost pressures. Bear trap risks limited to speculative AI/Robotics narrative and potential short squeeze (DTC 5.11%, ShortVol 51.56%). No cash fortress or backlog inflection to protect downside. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-07)
- **Action:** `CLEAN_SHORT` | **Signal Hubs:** [[HUB_SIGNAL_CLEAN_SHORT]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -16.16 | 51.56% | 5.11 | 0.2924 | 7.63% | 0.0779 | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $15.50 was 92% above XPEV's recorded price of $8.07 (25 analysts)
- **[medium] `sentiment_price_divergence`:** XPEV sentiment reads bullish (0.50) while the share price fell 1.1% on Dec 3
- **[medium] `short_volume_ratio_spike`:** Short selling pressure on XPEV surged to 33% of volume, well above its 20-day avg of 18%

### Active Narratives
- Tesla Shareholder Meeting: Musk Eyes EU and China FSD Approval This Month, Floats a Cybercab Every 5 Seconds *(sent=0.1904761904761905)*
- XPeng Unveils Next-Gen IRON Humanoid and Turing Physical AI Architecture at AI Day, Targets January 2027 Mass Production *(sent=0.4166666666666667)*
<!-- STAGE5_END -->
