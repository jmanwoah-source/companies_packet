---
ticker: FCEL
name: "FuelCell Energy, Inc."
pillar: ENERGY_MATERIALS
tier: WATCHLIST
net_score: -89.04
quant_composite_score: 5.48
market_cap: 488887533.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -9.54
s5_sv_pct: 61.06
s5_dtc: 3.39
s5_pc_vol: 0.41
s5_em_5d_pct: 13.13
s5_div: -0.541
s5_wc_mat: 0.688
s5_updated: "2026-12-28"
tags:
- pillar/energy_materials
- mcap/small
- tier/watchlist
- gate/note_low_liq
- signal/filing_risk
wiki_state_hash: 4e2acbdb066c256446c76468a008d1d859e36a2c8b3bb97aaca808f570b9dcf5
---

# FuelCell Energy, Inc. (FCEL)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | WATCHLIST |
| Net Score / Quant Composite | -89.04 / 5.48 |
| Market Cap | $488.9M (Sweet Spot $2B-$80B: No) |
| Price | 6.11 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.062 / 1.272 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 1.0547 / 1.1970 / 0.881 |
| Primary 0.45d Spread / OI / DTE | 28.57% / 49 / 53 |
| 25d Skew Norm / 5d Delta | 0.0043 / 0.0998 |
| 25d Call Wing (Spread / OI) | 40.00% / 442.0 |
| 25d Put Wing (Spread / OI) | 66.67% / 1.0 |
| Risk Note |  | convexity_gate: spread 28.6%; OI 49 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2026-12-17 (days: -11, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-28)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** [[BE]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -9.54 | 61.06% | 3.39 | 0.4103 | 13.13% | -0.5406 | 0.688 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $16.55 was 171% above FCEL's recorded price of $6.11 (10 analysts)
- **[medium] `volume_drop_anomaly`:** FCEL shows unusual volume drop: 3.55M vs 7.25M average (0.5x normal), indicating decreased interest or consolidation phase
- **[medium] `price_sentiment_divergence`:** FCEL price down 8.1% with significantly lower volume (0 vs 7.90M average, 0.0x), weak move that may not be sustainable

### SEC Item 1A Risk Diff (10-K 2026-12-17, mat=0.688)
- [MODIFIED] Our cost reduction strategy for manufacturing has not yet been realized and may not succeed, or may be further delayed, which has resulted in and may continue to result in our inability to deliver imp
- [MODIFIED] Our cost reduction strategy for manufacturing is based on the assumption that increases in production will result in economies of scale, and such economies of scale have not yet been reached. In addit
<!-- STAGE5_END -->
