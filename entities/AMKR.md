---
ticker: AMKR
name: "Amkor Technology, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -18.85
quant_composite_score: 40.57
market_cap: 8507323788.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 13.56
s5_sv_pct: 52.66
s5_dtc: 2.67
s5_pc_vol: 0.728
s5_em_5d_pct: 11.0
s5_div: 0.247
s5_wc_mat: null
s5_updated: "2026-11-29"
tags:
- pillar/semi_subsystems
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
wiki_state_hash: b9ee3d664bdc3d39a12fe4b1dcfea590d90ed40bb54c72b852f663bb2a6e85ea
---

# Amkor Technology, Inc. (AMKR)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -18.85 / 40.57 |
| Market Cap | $8.51B (Sweet Spot $2B-$80B: Yes) |
| Price | 34.33 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.452 / 0.614 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.7310 / 1.1831 / 0.618 |
| Primary 0.45d Spread / OI / DTE | 47.27% / 75 / 46 |
| 25d Skew Norm / 5d Delta | 0.1141 / N/A |
| 25d Call Wing (Spread / OI) | 88.00% / 152.0 |
| 25d Put Wing (Spread / OI) | 63.29% / 363.0 |
| Risk Note |  | convexity_gate: spread 47.3%; OI 75 < 100 |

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
## Stage 5: Live Signal Telemetry (2026-11-29)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[ASX]], [[INTC]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 13.56 | 52.66% | 2.67 | 0.728 | 11.0% | 0.2466 | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $65.70 sits 91% above current price $34.33 for AMKR (10 analysts)
- **[medium] `options_oi_wall_concentration`:** AMKR has a large put open-interest wall at the $25 strike for 2026-12-18: 19,951 contracts, 27% of all put open interest. Large walls often act as reference levels into expiry.
- **[medium] `price_sentiment_divergence`:** AMKR price up 7.2% with lower than average volume (1.95M vs 3.56M average, 0.5x), weak move that may not be sustainable
<!-- STAGE5_END -->
