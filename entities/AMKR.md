---
ticker: AMKR
name: "Amkor Technology, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -9.6
quant_composite_score: 45.2
market_cap: 7578035580.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 1.22
s5_sv_pct: 31.88
s5_dtc: 4.89
s5_pc_vol: 0.587
s5_em_5d_pct: 8.8
s5_div: null
s5_wc_mat: 0.0
s5_updated: "2026-12-29"
tags:
- pillar/semi_subsystems
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
wiki_state_hash: 5f4f23dc9fcb1c07bdca748707579d02560d99c2809529cbb3071ce94587ef1b
---

# Amkor Technology, Inc. (AMKR)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -9.60 / 45.20 |
| Market Cap | $7.58B (Sweet Spot $2B-$80B: Yes) |
| Price | 30.58 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.481 / 0.563 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.7314 / 0.7416 / 0.986 |
| Primary 0.45d Spread / OI / DTE | 43.48% / 10 / 52 |
| 25d Skew Norm / 5d Delta | -0.0116 / -0.0862 |
| 25d Call Wing (Spread / OI) | 80.85% / 211.0 |
| 25d Put Wing (Spread / OI) | 56.00% / 11.0 |
| Risk Note |  | convexity_gate: spread 43.5%; OI 10 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-08 (days: 41, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-29)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[ASX]], [[INTC]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 1.22 | 31.88% | 4.89 | 0.5867 | 8.8% | None | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $64.60 was 107% above AMKR's recorded price of $31.15 (10 analysts)
- **[medium] `sentiment_price_divergence`:** AMKR sentiment reads bearish (-0.40) while the share price rose 1.5% on Dec 23
- **[medium] `volume_drop_anomaly`:** AMKR shows unusual volume drop: 1.23M vs 3.20M average (0.4x normal), indicating decreased interest or consolidation phase
<!-- STAGE5_END -->
