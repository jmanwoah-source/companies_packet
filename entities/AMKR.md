---
ticker: AMKR
name: "Amkor Technology, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -49.5
quant_composite_score: 25.25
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
s5_d30: -8.6
s5_sv_pct: 56.78
s5_dtc: 3.61
s5_pc_vol: 0.262
s5_em_5d_pct: 10.65
s5_div: null
s5_wc_mat: null
s5_updated: "2026-12-10"
tags:
- pillar/semi_subsystems
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
wiki_state_hash: a4d9d0f0e601a2c1c76233041418878385f16ac88959e4aed142b2cf70538a4f
---

# Amkor Technology, Inc. (AMKR)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -49.50 / 25.25 |
| Market Cap | $8.25B (Sweet Spot $2B-$80B: Yes) |
| Price | 33.31 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.315 / 0.776 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.7883 / 1.0500 / 0.751 |
| Primary 0.45d Spread / OI / DTE | 36.56% / 304 / 36 |
| 25d Skew Norm / 5d Delta | 0.1271 / 0.0406 |
| 25d Call Wing (Spread / OI) | 87.50% / 815.0 |
| 25d Put Wing (Spread / OI) | 35.29% / 270.0 |
| Risk Note |  | convexity_gate: spread 36.6% |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-08 (days: 60, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-10)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[ASX]], [[INTC]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -8.6 | 56.78% | 3.61 | 0.2623 | 10.65% | None | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $64.60 was 101% above AMKR's recorded price of $32.03 (10 analysts)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on AMKR surged to 260% of volume, well above its 20-day avg of 21%
- **[medium] `options_oi_wall_concentration`:** AMKR has a large put open-interest wall at the $25 strike for 2026-12-18: 19,967 contracts, 27% of all put open interest. Large walls often act as reference levels into expiry.
<!-- STAGE5_END -->
