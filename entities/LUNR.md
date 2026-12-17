---
ticker: LUNR
name: "Intuitive Machines, Inc."
pillar: DEFENSE
tier: NEUTRAL
net_score: -85.6
quant_composite_score: 7.2
market_cap: 2099230433.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -6.65
s5_sv_pct: 52.36
s5_dtc: 3.72
s5_pc_vol: 0.134
s5_em_5d_pct: 13.81
s5_div: 0.167
s5_wc_mat: 0.0
s5_updated: "2026-12-17"
tags:
- pillar/defense
- etf/jedi
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/sympathy_lag
wiki_state_hash: 89a84da5d377f5424706f611f9f133b0c05c5c3c17ff5ee2dae7e0a6e1d41645
---

# Intuitive Machines, Inc. (LUNR)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -85.60 / 7.20 |
| Market Cap | $2.10B (Sweet Spot $2B-$80B: Yes) |
| Price | 9.41 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.113 / 1.199 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.8666 / 0.9728 / 0.891 |
| Primary 0.45d Spread / OI / DTE | 79.72% / 20 / 43 |
| 25d Skew Norm / 5d Delta | 0.2112 / 0.2174 |
| 25d Call Wing (Spread / OI) | 114.29% / 4.0 |
| 25d Put Wing (Spread / OI) | 82.54% / 76.0 |
| Risk Note |  | convexity_gate: spread 79.7%; OI 20 < 100 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: JEDI (5.53%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-28 / PUT |
| Triage / Kill Risk / Score Adj | PASS / 65% / -5.0 |
| 10-K Corpus / Degraded | 13146 chars / No |
| Primary Risk | Massive $1.9B backlog and positive FCF/EBITDA create a fundamental floor. High Z-score (1.51) with improving fundamentals suggests distress is resolving, not accelerating. |
| Tribunal Summary | Despite low AltmanZ, the company reports record revenue, positive adjusted EBITDA, and $1.9B backlog. The transcript highlights successful integration of acquisitions and strong government/commercial demand, suggesting the 'distress' metrics are lagging indicators of a turnaround rather than imminent collapse. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-17)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[RKLB]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -6.65 | 52.36% | 3.72 | 0.1336 | 13.81% | 0.1671 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[RKLB]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $24.27 was 181% above LUNR's recorded price of $8.62 (11 analysts)
- **[medium] `options_pc_ratio_extreme`:** LUNR put/call volume ratio fell to the 1st percentile of its 1-year range (0.13): call activity is unusually dominant relative to this stock's own history.
- **[medium] `price_sentiment_divergence`:** LUNR price down 4.0% with significantly lower volume (0 vs 8.28M average, 0.0x), weak move that may not be sustainable

### Active Narratives
- Intuitive Machines Stock Surges as Analysts Raise Price Targets *(sent=0.8333333333333334)*
<!-- STAGE5_END -->
