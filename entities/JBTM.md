---
ticker: JBTM
name: "JBT Marel Corporation"
pillar: PHYSICAL_AI_ROBOTICS
tier: NEUTRAL
net_score: 38.97
quant_composite_score: 69.49
market_cap: 6716233071.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "RICH_VOL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_PHYSICAL_AI_ROBOTICS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 0.0
s5_sv_pct: 71.8
s5_dtc: 10.5
s5_pc_vol: null
s5_em_5d_pct: 4.4
s5_div: null
s5_wc_mat: 0.0
s5_updated: "2026-12-25"
tags:
- pillar/physical_ai_robotics
- etf/robo
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: 48fc88da9c661587c2cd3fc9563b3eefe4aa595957ee1d7ce15a048f6e6267f8
---

# JBT Marel Corporation (JBTM)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_PHYSICAL_AI_ROBOTICS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 38.97 / 69.49 |
| Market Cap | $6.72B (Sweet Spot $2B-$80B: Yes) |
| Price | 131.49 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.503 / 0.154 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / RICH_VOL |
| IV 45d / RV 20d / Vol Ratio | 0.2979 / 0.2131 / 1.398 |
| Primary 0.45d Spread / OI / DTE | 72.00% / 0 / 57 |
| 25d Skew Norm / 5d Delta | 0.1158 / -0.1141 |
| 25d Call Wing (Spread / OI) | 180.49% / 0.0 |
| 25d Put Wing (Spread / OI) | 163.64% / 0.0 |
| Risk Note |  | convexity_gate: spread 72.0%; OI 0 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-22 (days: 58, tag: CLEAN_WINDOW)
- Constituent ETFs: ROBO (1.42%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-28 / CALL |
| Triage / Kill Risk / Score Adj | PASS / 35% / -2.0 |
| 10-K Corpus / Degraded | 13146 chars / No |
| Primary Risk | CPG revenue decline and supply chain synergy delays due to tariffs/logistics distract from core Protein growth. Thin short wing increases theta risk. |
| Tribunal Summary | Thesis relies on 2028 margin target, but near-term CPG weakness and tariff-driven supply chain distractions create execution risk. Low liquidity and thin short wing amplify downside if guidance slips. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-25)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 0.0 | 71.8% | 10.5 | None | 4.4% | None | 0.0 |

### PRO Anomalies
- **[medium] `options_skew_extreme`:** JBTM 25-delta skew flattened to the 3rd percentile of its 1-year range: downside protection is unusually cheap versus this stock's own history.
- **[high] `volume_drop_anomaly`:** JBTM shows unusual volume drop: 106.81K vs 508.96K average (0.2x normal), indicating decreased interest or consolidation phase
- **[medium] `price_sentiment_divergence`:** JBTM price up 3.0% with significantly lower volume (0 vs 522.52K average, 0.0x), weak move that may not be sustainable

### Active Narratives
- Several Companies Experience Changes in Benchmark Index Membership *(sent=-0.01818181818181818)*
<!-- STAGE5_END -->
