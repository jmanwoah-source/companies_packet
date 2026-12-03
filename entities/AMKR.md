---
ticker: AMKR
name: "Amkor Technology, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -3.35
quant_composite_score: 48.32
market_cap: 8507323788.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -17.23
s5_sv_pct: 49.67
s5_dtc: 2.67
s5_pc_vol: 0.991
s5_em_5d_pct: 10.72
s5_div: 0.265
s5_wc_mat: null
s5_updated: "2026-12-03"
tags:
- pillar/semi_subsystems
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
wiki_state_hash: 2c829a50fdd613b71534559a256231090adecbb478f768a63a90462171678dca
---

# Amkor Technology, Inc. (AMKR)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -3.35 / 48.32 |
| Market Cap | $8.51B (Sweet Spot $2B-$80B: Yes) |
| Price | 34.33 |
| Options Gate / Structure | NOTE_LOW_LIQ / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.585 / 0.614 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.6845 / 1.2004 / 0.570 |
| Primary 0.45d Spread / OI / DTE | 66.67% / 0 / 50 |
| 25d Skew Norm / 5d Delta | 0.1007 / -0.1695 |
| 25d Call Wing (Spread / OI) | 118.37% / 0.0 |
| 25d Put Wing (Spread / OI) | 95.08% / 0.0 |
| Risk Note |  | convexity_gate: spread 66.7%; OI 0 < 100 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: None

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-05T00:36Z / NONE |
| Triage / Kill Risk / Score Adj | N/A / 65% / N/A |
| 10-K Corpus / Degraded | 14000 chars / No |
| Primary Risk | Structural margin erosion (14.8% to 14.0%) driven by fixed-cost overhead and compensation increases that outpaced the 6.2% revenue growth, combined with the explicit absence of backlog to de-risk the capital-intensive model. |
| Tribunal Summary | Amkor is a capital-intensive OSAT with no backlog, meaning its revenue is entirely spot-market and subject to immediate cyclical volatility. The 2025 print shows a classic operating leverage failure: revenue grew only 6.2%, but gross margin compressed 80 bps to 14.0% due to rising overhead and compensation costs, indicating that the company is buying growth with margin rather than scaling efficiently. With a high fixed-cost base and no contractual demand visibility (backlog), any slight dip in semiconductor demand will trigger a severe earnings cliff. The thesis relies on 'technology leadershi |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-03)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[ASX]], [[INTC]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -17.23 | 49.67% | 2.67 | 0.9911 | 10.72% | 0.265 | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $64.60 sat 86% above AMKR's price of $34.67 when this signal was computed (10 analysts)
- **[medium] `options_oi_wall_concentration`:** AMKR has a large put open-interest wall at the $25 strike for 2026-12-18: 19,968 contracts, 28% of all put open interest. Large walls often act as reference levels into expiry.
- **[medium] `mention_anomaly`:** AMKR experiencing significant mention volume spike: 32 mentions (3.4σ above its recent baseline)
<!-- STAGE5_END -->
