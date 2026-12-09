---
ticker: AMKR
name: "Amkor Technology, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -43.48
quant_composite_score: 28.26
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
s5_d30: 4.01
s5_sv_pct: 59.73
s5_dtc: 2.67
s5_pc_vol: 1.193
s5_em_5d_pct: 11.07
s5_div: 0.081
s5_wc_mat: null
s5_updated: "2026-12-09"
tags:
- pillar/semi_subsystems
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
wiki_state_hash: 4500b4775eadf4fdb4b68e48bccd221f9f4c9a5412e57ab4435f486167b64836
---

# Amkor Technology, Inc. (AMKR)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -43.48 / 28.26 |
| Market Cap | $8.25B (Sweet Spot $2B-$80B: Yes) |
| Price | 33.31 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.400 / 0.796 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.6810 / 1.0492 / 0.649 |
| Primary 0.45d Spread / OI / DTE | 61.11% / 423 / 37 |
| 25d Skew Norm / 5d Delta | 0.2210 / 0.1345 |
| 25d Call Wing (Spread / OI) | 103.03% / 139.0 |
| 25d Put Wing (Spread / OI) | 56.00% / 439.0 |
| Risk Note |  | convexity_gate: spread 61.1% |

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
## Stage 5: Live Signal Telemetry (2026-12-09)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[ASX]], [[INTC]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 4.01 | 59.73% | 2.67 | 1.1932 | 11.07% | 0.0813 | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $64.60 was 104% above AMKR's recorded price of $31.57 (10 analysts)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on AMKR surged to 194% of volume, well above its 20-day avg of 21%
- **[high] `short_volume_ratio_spike`:** Short selling pressure on AMKR surged to 202% of volume, well above its 20-day avg of 20%
<!-- STAGE5_END -->
