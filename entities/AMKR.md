---
ticker: AMKR
name: "Amkor Technology, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -34.64
quant_composite_score: 32.68
market_cap: 8214907765.0
execution_sweet_spot: true
options_gate: "NOTE_CONVEXITY"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 8.39
s5_sv_pct: 31.27
s5_dtc: 3.61
s5_pc_vol: 0.503
s5_em_5d_pct: 8.8
s5_div: null
s5_wc_mat: 0.0
s5_updated: "2026-12-24"
tags:
- pillar/semi_subsystems
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_convexity
- liquidity/thin_risk
wiki_state_hash: f00aefd1a6fca0cd8d4134821d1af06b54ef086e048fa5f080b84815d8830845
---

# Amkor Technology, Inc. (AMKR)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -34.64 / 32.68 |
| Market Cap | $8.21B (Sweet Spot $2B-$80B: Yes) |
| Price | 33.15 |
| Options Gate / Structure | NOTE_CONVEXITY / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.399 / 0.707 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.6810 / 0.7845 / 0.868 |
| Primary 0.45d Spread / OI / DTE | 14.74% / 9 / 57 |
| 25d Skew Norm / 5d Delta | 0.0746 / -0.0125 |
| 25d Call Wing (Spread / OI) | 51.16% / 62.0 |
| 25d Put Wing (Spread / OI) | 25.45% / 10.0 |
| Risk Note |  | convexity_gate: OI 9 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-08 (days: 46, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-24)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[ASX]], [[INTC]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 8.39 | 31.27% | 3.61 | 0.503 | 8.8% | None | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $64.60 was 110% above AMKR's recorded price of $30.71 (10 analysts)
- **[medium] `sentiment_price_divergence`:** AMKR sentiment reads bearish (-0.40) while the share price rose 1.5% on Dec 23
- **[medium] `price_sentiment_divergence`:** AMKR price down 6.7% with significantly lower volume (0 vs 3.29M average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
