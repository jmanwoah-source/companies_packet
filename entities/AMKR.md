---
ticker: AMKR
name: "Amkor Technology, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -48.89
quant_composite_score: 25.56
market_cap: 7570601274.0
execution_sweet_spot: true
options_gate: "NOTE_CONVEXITY"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 9.56
s5_sv_pct: 68.7
s5_dtc: 3.61
s5_pc_vol: 1.798
s5_em_5d_pct: 10.52
s5_div: 0.02
s5_wc_mat: null
s5_updated: "2026-12-11"
tags:
- pillar/semi_subsystems
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_convexity
- liquidity/thin_risk
wiki_state_hash: b3ea1c26e2bc20287086ea024bcebf805dfaa2c79ee17b5ddbf4937991b6bac7
---

# Amkor Technology, Inc. (AMKR)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -48.89 / 25.56 |
| Market Cap | $7.57B (Sweet Spot $2B-$80B: Yes) |
| Price | 30.55 |
| Options Gate / Structure | NOTE_CONVEXITY / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.341 / 0.795 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.7472 / 0.9966 / 0.750 |
| Primary 0.45d Spread / OI / DTE | 13.33% / 87 / 35 |
| 25d Skew Norm / 5d Delta | 0.1589 / 0.0970 |
| 25d Call Wing (Spread / OI) | 47.06% / 825.0 |
| 25d Put Wing (Spread / OI) | 48.89% / 327.0 |
| Risk Note |  | convexity_gate: OI 87 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-08 (days: 58, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-11)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[ASX]], [[INTC]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 9.56 | 68.7% | 3.61 | 1.798 | 10.52% | 0.0201 | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $64.60 was 115% above AMKR's recorded price of $29.98 (10 analysts)
- **[medium] `options_oi_wall_concentration`:** AMKR has a large put open-interest wall at the $25 strike for 2026-12-18: 19,967 contracts, 28% of all put open interest. Large walls often act as reference levels into expiry.
- **[medium] `price_sentiment_divergence`:** AMKR price down 6.4% with significantly lower volume (0 vs 3.34M average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
