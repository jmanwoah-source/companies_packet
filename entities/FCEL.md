---
ticker: FCEL
name: "FuelCell Energy, Inc."
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: -82.44
quant_composite_score: 8.78
market_cap: 560079171.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 16.75
s5_sv_pct: 61.91
s5_dtc: 4.71
s5_pc_vol: 2.554
s5_em_5d_pct: 12.65
s5_div: -0.088
s5_wc_mat: 0.688
s5_updated: "2026-12-24"
tags:
- pillar/energy_materials
- mcap/small
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
- signal/filing_risk
- signal/sympathy_lag
wiki_state_hash: fa80e3e1c97b7b63d588157cc97ac5e61d6c70e6a3b645fada4a88635c01bb13
---

# FuelCell Energy, Inc. (FCEL)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -82.44 / 8.78 |
| Market Cap | $560.1M (Sweet Spot $2B-$80B: No) |
| Price | 7.00 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.163 / 1.158 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 1.0243 / 1.2138 / 0.844 |
| Primary 0.45d Spread / OI / DTE | 22.22% / 49 / 57 |
| 25d Skew Norm / 5d Delta | -0.0397 / 0.0214 |
| 25d Call Wing (Spread / OI) | 40.00% / 384.0 |
| 25d Put Wing (Spread / OI) | 13.33% / 0.0 |
| Risk Note |  | convexity_gate: spread 22.2%; OI 49 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2026-12-17 (days: -7, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-24)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]] | [[HUB_SIGNAL_FILING_RISK]] | [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[BE]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 16.75 | 61.91% | 4.71 | 2.5536 | 12.65% | -0.0879 | 0.688 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[BE]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $17.70 was 187% above FCEL's recorded price of $6.16 (10 analysts)
- **[medium] `price_sentiment_divergence`:** FCEL price down 8.1% with significantly lower volume (0 vs 7.90M average, 0.0x), weak move that may not be sustainable
- **[high] `company_kpi_trend`:** FCEL: Advanced Technologies Revenue down 38.7% year over year, Q4 FY2025 to Q4 FY2026 (unfavorable)

### SEC Item 1A Risk Diff (10-K 2026-12-17, mat=0.688)
- [MODIFIED] Our cost reduction strategy for manufacturing has not yet been realized and may not succeed, or may be further delayed, which has resulted in and may continue to result in our inability to deliver imp
- [MODIFIED] Our cost reduction strategy for manufacturing is based on the assumption that increases in production will result in economies of scale, and such economies of scale have not yet been reached. In addit
<!-- STAGE5_END -->
