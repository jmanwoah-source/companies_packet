---
ticker: AMKR
name: "Amkor Technology, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -42.28
quant_composite_score: 28.86
market_cap: 8214907765.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -11.46
s5_sv_pct: 23.36
s5_dtc: 3.61
s5_pc_vol: 0.949
s5_em_5d_pct: 9.14
s5_div: null
s5_wc_mat: 0.0
s5_updated: "2026-12-23"
tags:
- pillar/semi_subsystems
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
wiki_state_hash: 056a5484f45dc300df2d8eec8d9b134d0cccbad0f908237f78bb08edd48180c7
---

# Amkor Technology, Inc. (AMKR)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -42.28 / 28.86 |
| Market Cap | $8.21B (Sweet Spot $2B-$80B: Yes) |
| Price | 33.15 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.413 / 0.797 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.6674 / 0.8416 / 0.793 |
| Primary 0.45d Spread / OI / DTE | 50.00% / 9 / 58 |
| 25d Skew Norm / 5d Delta | 0.2129 / 0.1258 |
| 25d Call Wing (Spread / OI) | 92.68% / 62.0 |
| 25d Put Wing (Spread / OI) | 50.00% / 0.0 |
| Risk Note |  | convexity_gate: spread 50.0%; OI 9 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-08 (days: 47, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-23)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[ASX]], [[INTC]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -11.46 | 23.36% | 3.61 | 0.9486 | 9.14% | None | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $64.60 was 113% above AMKR's recorded price of $30.25 (10 analysts)
- **[medium] `price_sentiment_divergence`:** AMKR price down 6.7% with significantly lower volume (0 vs 3.29M average, 0.0x), weak move that may not be sustainable
- **[medium] `sentiment_price_divergence`:** AMKR sentiment reads bullish (0.25) while the share price fell 2.2% on Dec 21
<!-- STAGE5_END -->
