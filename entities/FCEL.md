---
ticker: FCEL
name: "FuelCell Energy, Inc."
pillar: ENERGY_MATERIALS
tier: WATCHLIST
net_score: -84.39
quant_composite_score: 7.81
market_cap: 822728677.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -32.11
s5_sv_pct: 46.07
s5_dtc: 4.71
s5_pc_vol: 0.276
s5_em_5d_pct: 16.22
s5_div: 0.185
s5_wc_mat: null
s5_updated: "2026-12-10"
tags:
- pillar/energy_materials
- mcap/small
- tier/watchlist
- gate/note_low_liq
wiki_state_hash: 36c11d68e0f6cb9a2dd6d80e86daeae554f3aa4ed0a72521cd4e5698745f99a2
---

# FuelCell Energy, Inc. (FCEL)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | WATCHLIST |
| Net Score / Quant Composite | -84.39 / 7.81 |
| Market Cap | $822.7M (Sweet Spot $2B-$80B: No) |
| Price | 10.29 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.191 / 1.240 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 1.0848 / 1.4377 / 0.754 |
| Primary 0.45d Spread / OI / DTE | 31.58% / 872 / 36 |
| 25d Skew Norm / 5d Delta | -0.2566 / -0.1677 |
| 25d Call Wing (Spread / OI) | 52.63% / 1147.0 |
| 25d Put Wing (Spread / OI) | 58.82% / 2012.0 |
| Risk Note |  | convexity_gate: spread 31.6% |

## Catalyst & Constituent ETFs

- Earnings: 2026-12-17 (days: 7, tag: PRE_EARNINGS_RUNUP)
- Constituent ETFs: None

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-12-10 / PUT |
| Triage / Kill Risk / Score Adj | PASS / 23% / +2.0 |
| 10-K Corpus / Degraded | 9334 chars / No |
| Primary Risk | No fortress balance sheet (AltmanZ -0.24). No backlog inflection or guidance raise. Short squeeze risk is high (111% vol), but no structural floor exists. |
| Tribunal Summary | No bear trap signals. AltmanZ -0.24 and PiotroskiF 3 confirm distress. Short volume spike (111%) poses short-squeeze risk, but no cash/FCF fortress or guidance raise to support a sustained rebound floor. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-10)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[BE]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -32.11 | 46.07% | 4.71 | 0.2755 | 16.22% | 0.1853 | None |

### PRO Anomalies
- **[medium] `earnings_upcoming`:** FuelCell Energy, Inc. (FCEL) reports earnings on 2026-12-17 (before open). Estimated EPS: $-0.40 (Q4 2026)
- **[medium] `analyst_target_divergence`:** Analyst mean target $21.10 was 136% above FCEL's recorded price of $8.91 (10 analysts)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on FCEL surged to 111% of volume, well above its 20-day avg of 22%
<!-- STAGE5_END -->
