---
ticker: ROK
name: "Rockwell Automation, Inc."
pillar: PHYSICAL_AI_ROBOTICS
tier: NEUTRAL
net_score: 1.07
quant_composite_score: 50.53
market_cap: 44191168580.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_PHYSICAL_AI_ROBOTICS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -43.88
s5_sv_pct: 52.79
s5_dtc: 2.4
s5_pc_vol: 0.226
s5_em_5d_pct: 4.4
s5_div: -0.044
s5_wc_mat: 0.294
s5_updated: "2026-12-09"
tags:
- pillar/physical_ai_robotics
- etf/robo
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/approved
- liquidity/thin_risk
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 0f46c144fd593a9f8d1d793a10db71bc3506eb9c33c9eeae54ed0dc8ba341426
---

# Rockwell Automation, Inc. (ROK)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_PHYSICAL_AI_ROBOTICS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 1.07 / 50.53 |
| Market Cap | $44.19B (Sweet Spot $2B-$80B: Yes) |
| Price | 402.62 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.568 / 0.559 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.3159 / 0.4240 / 0.745 |
| Primary 0.45d Spread / OI / DTE | 18.52% / 165 / 37 |
| 25d Skew Norm / 5d Delta | 0.2032 / N/A |
| 25d Call Wing (Spread / OI) | 65.17% / 31.0 |
| 25d Put Wing (Spread / OI) | 40.00% / 67.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-04 (days: 57, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-09)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[EMR]], [[ETN]], [[HON]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -43.88 | 52.79% | 2.4 | 0.2255 | 4.4% | -0.0439 | 0.294 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[ETN]]

### PRO Anomalies
- **[high] `short_volume_ratio_spike`:** Short selling pressure on ROK surged to 208% of volume, well above its 20-day avg of 21%
- **[high] `short_volume_ratio_spike`:** Short selling pressure on ROK surged to 144% of volume, well above its 20-day avg of 21%
- **[medium] `price_sentiment_divergence`:** ROK price down 2.9% with lower than average volume (778.30K vs 974.01K average, 0.8x), weak move that may not be sustainable
<!-- STAGE5_END -->
