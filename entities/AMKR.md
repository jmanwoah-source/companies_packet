---
ticker: AMKR
name: "Amkor Technology, Inc."
pillar: SEMI_SUBSYSTEMS
tier: EMERGING_EDGE
net_score: 40.72
quant_composite_score: 70.36
market_cap: 8254557396.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -5.53
s5_sv_pct: 45.0
s5_dtc: 2.67
s5_pc_vol: 0.198
s5_em_5d_pct: 10.45
s5_div: 0.213
s5_wc_mat: null
s5_updated: "2026-12-04"
tags:
- pillar/semi_subsystems
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/emerging_edge
- gate/note_low_liq
- signal/sympathy_lag
wiki_state_hash: 892d370135f7447014319e32d521c433921da7b3c81a486bf718a9baf3a7a86b
---

# Amkor Technology, Inc. (AMKR)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | EMERGING_EDGE |
| Net Score / Quant Composite | 40.72 / 70.36 |
| Market Cap | $8.25B (Sweet Spot $2B-$80B: Yes) |
| Price | 33.31 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.838 / 0.471 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.7317 / 1.1980 / 0.611 |
| Primary 0.45d Spread / OI / DTE | 43.14% / 0 / 49 |
| 25d Skew Norm / 5d Delta | 0.0865 / -0.1837 |
| 25d Call Wing (Spread / OI) | 29.79% / 0.0 |
| 25d Put Wing (Spread / OI) | 82.35% / 0.0 |
| Risk Note |  | convexity_gate: spread 43.1%; OI 0 < 100 |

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
## Stage 5: Live Signal Telemetry (2026-12-04)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[ASX]], [[INTC]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -5.53 | 45.0% | 2.67 | 0.1981 | 10.45% | 0.2134 | None |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[ASX]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $64.60 was 78% above AMKR's $36.24 price on Dec 4 (10 analysts)
- **[medium] `sentiment_price_divergence`:** AMKR sentiment reads bearish (-0.50) while the share price rose 4.5% on Dec 3
- **[medium] `options_oi_wall_concentration`:** AMKR has a large put open-interest wall at the $25 strike for 2026-12-18: 19,967 contracts, 27% of all put open interest. Large walls often act as reference levels into expiry.
<!-- STAGE5_END -->
