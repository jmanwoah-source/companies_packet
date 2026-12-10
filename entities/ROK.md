---
ticker: ROK
name: "Rockwell Automation, Inc."
pillar: PHYSICAL_AI_ROBOTICS
tier: NEUTRAL
net_score: -0.4
quant_composite_score: 49.8
market_cap: 44191168580.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_PHYSICAL_AI_ROBOTICS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -18.22
s5_sv_pct: 62.95
s5_dtc: 3.25
s5_pc_vol: 0.097
s5_em_5d_pct: 4.33
s5_div: -0.036
s5_wc_mat: 0.294
s5_updated: "2026-12-10"
tags:
- pillar/physical_ai_robotics
- etf/robo
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: a04bbc37e01a9a251d9108b079c198fe91c6c2217dd9609d4b77a72b142f8f9e
---

# Rockwell Automation, Inc. (ROK)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_PHYSICAL_AI_ROBOTICS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -0.40 / 49.80 |
| Market Cap | $44.19B (Sweet Spot $2B-$80B: Yes) |
| Price | 402.62 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.529 / 0.533 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.3301 / 0.4205 / 0.785 |
| Primary 0.45d Spread / OI / DTE | 21.74% / 26 / 36 |
| 25d Skew Norm / 5d Delta | 0.1018 / N/A |
| 25d Call Wing (Spread / OI) | 56.67% / 27.0 |
| 25d Put Wing (Spread / OI) | 41.94% / 81.0 |
| Risk Note |  | convexity_gate: spread 21.7%; OI 26 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-04 (days: 56, tag: CLEAN_WINDOW)
- Constituent ETFs: ROBO (1.76%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-12-07 / CALL |
| Triage / Kill Risk / Score Adj | CAUTION / 43% / -5.0 |
| 10-K Corpus / Degraded | 14721 chars / No |
| Primary Risk | Revenue growth deceleration (-10pts YoY) and ARR headwinds contradict 'strong double-digit earnings growth' narrative; thin short wing amplifies gamma risk. |
| Tribunal Summary | Bull trap risk: Revenue growth deceleration and ARR disappointment signal demand softening. Management attributes delays to project timing, but organic growth drop is material. Thin short wing in 45D spread exacerbates downside risk if guidance is cut. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-10)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[EMR]], [[ETN]], [[HON]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -18.22 | 62.95% | 3.25 | 0.0969 | 4.33% | -0.0364 | 0.294 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[HON]]

### PRO Anomalies
- **[high] `short_volume_ratio_spike`:** Short selling pressure on ROK surged to 224% of volume, well above its 20-day avg of 21%
- **[medium] `options_skew_extreme`:** ROK 25-delta skew steepened to the 96th percentile of its 1-year range: demand for downside protection is unusually strong.
- **[high] `short_volume_ratio_spike`:** Short selling pressure on ROK surged to 208% of volume, well above its 20-day avg of 21%
<!-- STAGE5_END -->
