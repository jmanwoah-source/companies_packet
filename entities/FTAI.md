---
ticker: FTAI
name: "FTAI Aviation Ltd."
pillar: DEFENSE
tier: NEUTRAL
net_score: -82.68
quant_composite_score: 8.66
market_cap: 20463648820.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -35.06
s5_sv_pct: 57.39
s5_dtc: 4.0
s5_pc_vol: 0.568
s5_em_5d_pct: 6.87
s5_div: -0.327
s5_wc_mat: 0.0
s5_updated: "2026-12-28"
tags:
- pillar/defense
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
wiki_state_hash: 5c03b62e54bb379c64e01e72cb48c742b4a7cea5aca23c3519d0f2e8e1346998
---

# FTAI Aviation Ltd. (FTAI)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -82.68 / 8.66 |
| Market Cap | $20.46B (Sweet Spot $2B-$80B: Yes) |
| Price | 200.11 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.022 / 1.024 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.5694 / 0.5354 / 1.063 |
| Primary 0.45d Spread / OI / DTE | 30.61% / 24 / 53 |
| 25d Skew Norm / 5d Delta | 0.0962 / -0.0173 |
| 25d Call Wing (Spread / OI) | 93.33% / 162.0 |
| 25d Put Wing (Spread / OI) | 74.51% / 182.0 |
| Risk Note |  | convexity_gate: spread 30.6%; OI 24 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-24 (days: 58, tag: CLEAN_WINDOW)
- Constituent ETFs: None

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-12-05 / PUT |
| Triage / Kill Risk / Score Adj | CAUTION / 65% / -8.0 |
| 10-K Corpus / Degraded | 13860 chars / No |
| Primary Risk | Fortress balance sheet (Z=4.50) and management explicitly guiding for substantial EBITDA/FCF growth in 2027, creating a fundamental floor and contradicting the distress/short thesis. |
| Tribunal Summary | FTAI is not distressed. AltmanZ 4.50 indicates fortress balance sheet. Management explicitly guides for 'substantial step up' in EBITDA and 'confident' FCF growth for 2027, citing operating leverage and inventory on hand. This fundamental improvement and liquidity strength pose a severe bear-trap risk for a PUT, as the stock may re-rate higher on earnings growth rather than collapse on distress. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-28)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -35.06 | 57.39% | 4.0 | 0.5681 | 6.87% | -0.327 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $326.75 was 63% above FTAI's recorded price of $200.11 (12 analysts)
- **[high] `volume_drop_anomaly`:** FTAI shows unusual volume drop: 320.50K vs 1.37M average (0.2x normal), indicating decreased interest or consolidation phase
- **[medium] `mention_anomaly`:** FTAI experiencing significant mention volume spike: 22 mentions (2.1σ above its recent baseline)
<!-- STAGE5_END -->
