---
ticker: AMKR
name: "Amkor Technology, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -19.13
quant_composite_score: 40.44
market_cap: 7578035580.0
execution_sweet_spot: true
options_gate: "NOTE_CONVEXITY"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "NORMAL"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -22.14
s5_sv_pct: 37.15
s5_dtc: 4.89
s5_pc_vol: 1.003
s5_em_5d_pct: 9.07
s5_div: null
s5_wc_mat: 0.0
s5_updated: "2026-12-30"
tags:
- pillar/semi_subsystems
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_convexity
- liquidity/normal
wiki_state_hash: 0ec8036105b3fdc7988f01beb99847a8bc5099ece5d9e2815ced08d06fa78d3e
---

# Amkor Technology, Inc. (AMKR)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -19.13 / 40.44 |
| Market Cap | $7.58B (Sweet Spot $2B-$80B: Yes) |
| Price | 30.58 |
| Options Gate / Structure | NOTE_CONVEXITY / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | NORMAL / THIN_SHORT_WING |
| Bull / Bear Edge | 0.425 / 0.589 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.7200 / 0.7302 / 0.986 |
| Primary 0.45d Spread / OI / DTE | 10.53% / 17 / 51 |
| 25d Skew Norm / 5d Delta | 0.0149 / -0.0597 |
| 25d Call Wing (Spread / OI) | 27.27% / 213.0 |
| 25d Put Wing (Spread / OI) | 27.59% / 17.0 |
| Risk Note |  | convexity_gate: OI 17 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-08 (days: 40, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-30)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[ASX]], [[INTC]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -22.14 | 37.15% | 4.89 | 1.003 | 9.07% | None | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $64.60 was 113% above AMKR's recorded price of $30.24 (10 analysts)
- **[medium] `price_sentiment_divergence`:** AMKR price down 2.9% with significantly lower volume (0 vs 3.19M average, 0.0x), weak move that may not be sustainable
- **[medium] `sentiment_price_divergence`:** AMKR sentiment reads bearish (-0.40) while the share price rose 1.5% on Dec 23
<!-- STAGE5_END -->
