---
ticker: LUNR
name: "Intuitive Machines, Inc."
pillar: DEFENSE
tier: NEUTRAL
net_score: -70.76
quant_composite_score: 14.62
market_cap: 2099230433.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -28.18
s5_sv_pct: 46.8
s5_dtc: 3.72
s5_pc_vol: 0.16
s5_em_5d_pct: 13.47
s5_div: 0.107
s5_wc_mat: 0.0
s5_updated: "2026-12-16"
tags:
- pillar/defense
- etf/jedi
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/sympathy_lag
wiki_state_hash: c7a86d936b1e5a53d262a088715692596461b4645744e66462b5ef7e11c1267e
---

# Intuitive Machines, Inc. (LUNR)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -70.76 / 14.62 |
| Market Cap | $2.10B (Sweet Spot $2B-$80B: Yes) |
| Price | 9.41 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.150 / 0.900 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.9910 / 0.9874 / 1.004 |
| Primary 0.45d Spread / OI / DTE | 66.67% / 570 / 30 |
| 25d Skew Norm / 5d Delta | 0.1247 / 0.1309 |
| 25d Call Wing (Spread / OI) | 53.33% / 1498.0 |
| 25d Put Wing (Spread / OI) | 145.95% / 854.0 |
| Risk Note |  | convexity_gate: spread 66.7% |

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
## Stage 5: Live Signal Telemetry (2026-12-16)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[RKLB]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -28.18 | 46.8% | 3.72 | 0.1599 | 13.47% | 0.1066 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[RKLB]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $24.27 was 178% above LUNR's recorded price of $8.71 (11 analysts)
- **[medium] `options_pc_ratio_extreme`:** LUNR put/call volume ratio fell to the 2nd percentile of its 1-year range (0.16): call activity is unusually dominant relative to this stock's own history.
- **[medium] `price_sentiment_divergence`:** LUNR price down 4.0% with significantly lower volume (0 vs 8.28M average, 0.0x), weak move that may not be sustainable

### Active Narratives
- Intuitive Machines Stock Surges as Analysts Raise Price Targets *(sent=0.8333333333333334)*
<!-- STAGE5_END -->
