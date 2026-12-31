---
ticker: FCEL
name: "FuelCell Energy, Inc."
pillar: ENERGY_MATERIALS
tier: WATCHLIST
net_score: -71.9
quant_composite_score: 14.05
market_cap: 488887533.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "RICH_VOL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -23.99
s5_sv_pct: 54.25
s5_dtc: 3.39
s5_pc_vol: 0.411
s5_em_5d_pct: 13.68
s5_div: -0.506
s5_wc_mat: 0.688
s5_updated: "2026-12-31"
tags:
- pillar/energy_materials
- mcap/small
- tier/watchlist
- gate/note_low_liq
- signal/filing_risk
- signal/skew_extreme
wiki_state_hash: e263bbb494f788ad9405c8b09807acafe817ef3ad47ca958add56163d409c7c2
---

# FuelCell Energy, Inc. (FCEL)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | WATCHLIST |
| Net Score / Quant Composite | -71.90 / 14.05 |
| Market Cap | $488.9M (Sweet Spot $2B-$80B: No) |
| Price | 6.11 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.040 / 0.809 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / RICH_VOL |
| IV 45d / RV 20d / Vol Ratio | 0.8981 / 0.7576 / 1.185 |
| Primary 0.45d Spread / OI / DTE | 54.55% / 122 / 50 |
| 25d Skew Norm / 5d Delta | -0.1257 / N/A |
| 25d Call Wing (Spread / OI) | 160.00% / 26.0 |
| 25d Put Wing (Spread / OI) | 40.00% / 7.0 |
| Risk Note |  | convexity_gate: spread 54.5% |

## Catalyst & Constituent ETFs

- Earnings: 2026-12-17 (days: -14, tag: CLEAN_WINDOW)
- Constituent ETFs: None

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-12-19 / PUT |
| Triage / Kill Risk / Score Adj | PASS / 34% / -2.0 |
| 10-K Corpus / Degraded | 14053 chars / No |
| Primary Risk | No fortress balance sheet (Z=-0.92). Management spin on AI demand contradicts 10-K risk factor rewrite and consistent post-earnings price drops. No short-squeeze floor evidence. |
| Tribunal Summary | PUT thesis supported by severe distress (Z=-0.92, F=2) and weak fundamentals. Bear trap risk is MODERATE due to potential oversold bounce, but no fortress cash or turnaround inflection exists. 10-K risk rewrite and 4 consecutive post-earnings drops confirm fragility. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-31)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** [[BE]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -23.99 | 54.25% | 3.39 | 0.4106 | 13.68% | -0.506 | 0.688 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $16.55 was 189% above FCEL's recorded price of $5.72 (10 analysts)
- **[medium] `options_skew_extreme`:** FCEL 25-delta skew flattened to the 3rd percentile of its 1-year range: downside protection is unusually cheap versus this stock's own history.
- **[medium] `price_sentiment_divergence`:** FCEL price down 6.1% with significantly lower volume (0 vs 7.73M average, 0.0x), weak move that may not be sustainable

### SEC Item 1A Risk Diff (10-K 2026-12-17, mat=0.688)
- [MODIFIED] Our cost reduction strategy for manufacturing has not yet been realized and may not succeed, or may be further delayed, which has resulted in and may continue to result in our inability to deliver imp
- [MODIFIED] Our cost reduction strategy for manufacturing is based on the assumption that increases in production will result in economies of scale, and such economies of scale have not yet been reached. In addit
<!-- STAGE5_END -->
