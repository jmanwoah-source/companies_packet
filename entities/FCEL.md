---
ticker: FCEL
name: "FuelCell Energy, Inc."
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: -74.86
quant_composite_score: 12.57
market_cap: 560079171.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 0.0
s5_sv_pct: 65.82
s5_dtc: 4.71
s5_pc_vol: 0.756
s5_em_5d_pct: 12.72
s5_div: -0.054
s5_wc_mat: 0.688
s5_updated: "2026-12-23"
tags:
- pillar/energy_materials
- mcap/small
- tier/neutral
- gate/note_low_liq
- signal/filing_risk
- signal/sympathy_lag
wiki_state_hash: 9c9a09b64cfdb1a16e6b80db84ff4755506d3a30c953656c1fabf6a5ef5ef370
---

# FuelCell Energy, Inc. (FCEL)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -74.86 / 12.57 |
| Market Cap | $560.1M (Sweet Spot $2B-$80B: No) |
| Price | 7.00 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.232 / 1.057 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 1.0646 / 1.2499 / 0.852 |
| Primary 0.45d Spread / OI / DTE | 26.67% / 43 / 58 |
| 25d Skew Norm / 5d Delta | -0.0955 / -0.0344 |
| 25d Call Wing (Spread / OI) | 138.46% / 372.0 |
| 25d Put Wing (Spread / OI) | 93.33% / 0.0 |
| Risk Note |  | convexity_gate: spread 26.7%; OI 43 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2026-12-17 (days: -6, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-23)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]] | [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[BE]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 0.0 | 65.82% | 4.71 | 0.7563 | 12.72% | -0.054 | 0.688 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[BE]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $17.70 was 181% above FCEL's recorded price of $6.28 (10 analysts)
- **[medium] `price_sentiment_divergence`:** FCEL price down 8.1% with significantly lower volume (0 vs 7.90M average, 0.0x), weak move that may not be sustainable
- **[high] `company_kpi_trend`:** FCEL: Advanced Technologies Revenue down 38.7% year over year, Q4 FY2025 to Q4 FY2026 (unfavorable)

### SEC Item 1A Risk Diff (10-K 2026-12-17, mat=0.688)
- [MODIFIED] Our cost reduction strategy for manufacturing has not yet been realized and may not succeed, or may be further delayed, which has resulted in and may continue to result in our inability to deliver imp
- [MODIFIED] Our cost reduction strategy for manufacturing is based on the assumption that increases in production will result in economies of scale, and such economies of scale have not yet been reached. In addit
<!-- STAGE5_END -->
