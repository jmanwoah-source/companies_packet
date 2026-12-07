---
ticker: LUNR
name: "Intuitive Machines, Inc."
pillar: DEFENSE
tier: WATCHLIST
net_score: -71.13
quant_composite_score: 14.44
market_cap: 2335700599.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 5.53
s5_sv_pct: 53.99
s5_dtc: 3.09
s5_pc_vol: 0.971
s5_em_5d_pct: 14.16
s5_div: 0.39
s5_wc_mat: 0.0
s5_updated: "2026-12-07"
tags:
- pillar/defense
- etf/jedi
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/watchlist
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
wiki_state_hash: bb44c630db9bd0c22be9d80247cc2c75a020713c3842d7c242b12cb6a5364f95
---

# Intuitive Machines, Inc. (LUNR)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | WATCHLIST |
| Net Score / Quant Composite | -71.13 / 14.44 |
| Market Cap | $2.34B (Sweet Spot $2B-$80B: Yes) |
| Price | 10.47 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.228 / 0.984 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.9744 / 1.3693 / 0.712 |
| Primary 0.45d Spread / OI / DTE | 44.21% / 50 / 46 |
| 25d Skew Norm / 5d Delta | -0.0127 / -0.1117 |
| 25d Call Wing (Spread / OI) | 36.36% / 0.0 |
| 25d Put Wing (Spread / OI) | 32.26% / 0.0 |
| Risk Note |  | convexity_gate: spread 44.2%; OI 50 < 100 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: JEDI (5.98%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-28 / PUT |
| Triage / Kill Risk / Score Adj | PASS / 65% / -5.0 |
| 10-K Corpus / Degraded | 13146 chars / No |
| Primary Risk | Massive $1.9B backlog and positive FCF/EBITDA create a fundamental floor. High Z-score (1.51) with improving fundamentals suggests distress is resolving, not accelerating. |
| Tribunal Summary | Despite low AltmanZ, the company reports record revenue, positive adjusted EBITDA, and $1.9B backlog. The transcript highlights successful integration of acquisitions and strong government/commercial demand, suggesting the 'distress' metrics are lagging indicators of a turnaround rather than imminent collapse. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-07)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[RKLB]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 5.53 | 53.99% | 3.09 | 0.9706 | 14.16% | 0.3904 | 0.0 |

### PRO Anomalies
- **[medium] `options_pc_ratio_extreme`:** LUNR put/call volume ratio reached the 98th percentile of its 1-year range (0.97): put activity is unusually heavy relative to this stock's own history.
- **[medium] `analyst_target_divergence`:** Analyst mean target $24.27 was 131% above LUNR's recorded price of $10.47 (11 analysts)
- **[medium] `options_pc_ratio_extreme`:** LUNR put/call volume ratio reached the 98th percentile of its 1-year range (0.97): put activity is unusually heavy relative to this stock's own history.

### Active Narratives
- Intuitive Machines Stock Surges as Analysts Raise Price Targets *(sent=0.8333333333333334)*
<!-- STAGE5_END -->
