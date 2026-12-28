---
ticker: KLIC
name: "Kulicke and Soffa Industries, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -52.85
quant_composite_score: 23.58
market_cap: 2972536455.0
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
s5_sv_pct: 45.0
s5_dtc: 4.63
s5_pc_vol: 0.25
s5_em_5d_pct: 8.25
s5_div: null
s5_wc_mat: 0.721
s5_updated: "2026-12-28"
tags:
- pillar/semi_subsystems
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/filing_risk
- signal/skew_extreme
wiki_state_hash: 0482b862f5cc4efa5b1e6543ab1ad6232605b96f4b96966a474b06190d4b4f68
---

# Kulicke and Soffa Industries, Inc. (KLIC)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -52.85 / 23.58 |
| Market Cap | $2.97B (Sweet Spot $2B-$80B: Yes) |
| Price | 56.21 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.383 / 0.883 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.5729 / 0.6666 / 0.859 |
| Primary 0.45d Spread / OI / DTE | 32.43% / 9 / 53 |
| 25d Skew Norm / 5d Delta | -0.1527 / -0.1903 |
| 25d Call Wing (Spread / OI) | 105.26% / 16.0 |
| 25d Put Wing (Spread / OI) | 40.00% / 10.0 |
| Risk Note |  | convexity_gate: spread 32.4%; OI 9 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-04 (days: 38, tag: CLEAN_WINDOW)
- Constituent ETFs: None

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-28)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** [[COHU]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 4.01 | 45.0% | 4.63 | 0.25 | 8.25% | None | 0.721 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $73.67 was 31% above KLIC's recorded price of $56.21 (3 analysts)
- **[high] `volume_drop_anomaly`:** KLIC shows unusual volume drop: 145.48K vs 572.81K average (0.3x normal), indicating decreased interest or consolidation phase
- **[medium] `price_sentiment_divergence`:** KLIC price down 7.2% with significantly lower volume (0 vs 613.12K average, 0.0x), weak move that may not be sustainable

### SEC Item 1A Risk Diff (10-K 2026-11-19, mat=0.721)
- [MODIFIED] The threat of terrorism or acts of war, risks and rumors of war, escalation and civil disturbances, including the geopolitical tensions in the Middle East and Eastern Europe, increases the uncertainty
- [MODIFIED] •the relatively limited manufacturing resources and specialized production capabilities of certain of our suppliers, specifically suppliers of niche materials and custom components, which may limit th
<!-- STAGE5_END -->
