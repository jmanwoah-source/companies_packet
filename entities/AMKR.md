---
ticker: AMKR
name: "Amkor Technology, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -28.18
quant_composite_score: 35.91
market_cap: 7570601274.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 1.34
s5_sv_pct: 53.83
s5_dtc: 3.61
s5_pc_vol: 0.47
s5_em_5d_pct: 10.72
s5_div: 0.007
s5_wc_mat: 0.0
s5_updated: "2026-12-14"
tags:
- pillar/semi_subsystems
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
wiki_state_hash: 60d8778160087bcb45dc6f7a5891d8b9723c1ec14104b5d35124ab59db66eb8e
---

# Amkor Technology, Inc. (AMKR)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -28.18 / 35.91 |
| Market Cap | $7.57B (Sweet Spot $2B-$80B: Yes) |
| Price | 30.55 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.432 / 0.679 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.8096 / 1.0006 / 0.809 |
| Primary 0.45d Spread / OI / DTE | 31.33% / 304 / 32 |
| 25d Skew Norm / 5d Delta | 0.0321 / -0.1889 |
| 25d Call Wing (Spread / OI) | 47.62% / 405.0 |
| 25d Put Wing (Spread / OI) | 45.45% / 326.0 |
| Risk Note |  | convexity_gate: spread 31.3% |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-08 (days: 56, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-14)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[ASX]], [[INTC]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 1.34 | 53.83% | 3.61 | 0.4702 | 10.72% | 0.007 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $64.60 was 111% above AMKR's recorded price of $30.55 (10 analysts)
- **[medium] `options_oi_wall_concentration`:** AMKR has a large put open-interest wall at the $25 strike for 2026-12-18: 19,967 contracts, 29% of all put open interest. Large walls often act as reference levels into expiry.
- **[medium] `price_sentiment_divergence`:** AMKR price down 6.4% with significantly lower volume (0 vs 3.34M average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
