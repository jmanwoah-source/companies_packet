---
ticker: LMT
name: "Lockheed Martin Corporation"
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: 37.82
quant_composite_score: 68.91
market_cap: 144865319790.0
execution_sweet_spot: false
options_gate: "APPROVED"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "NORMAL"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -16.17
s5_sv_pct: 48.76
s5_dtc: 2.04
s5_pc_vol: 0.672
s5_em_5d_pct: 3.85
s5_div: -0.256
s5_wc_mat: 0.0
s5_updated: "2026-12-08"
tags:
- pillar/nextgen_compute
- etf/qtum
- etf/shld
- mcap/mega_corridor
- tier/neutral
- gate/approved
- liquidity/normal
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 5677f887a3af0e2614b26bb56f462e8ed423656206a762756acd07017dcfa55d
---

# Lockheed Martin Corporation (LMT)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 37.82 / 68.91 |
| Market Cap | $144.87B (Sweet Spot $2B-$80B: No) |
| Price | 627.11 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | NORMAL / THIN_SHORT_WING |
| Bull / Bear Edge | 0.657 / 0.319 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.2842 / 0.2659 / 1.069 |
| Primary 0.45d Spread / OI / DTE | 11.34% / 385 / 38 |
| 25d Skew Norm / 5d Delta | 0.0834 / 0.1224 |
| 25d Call Wing (Spread / OI) | 40.00% / 275.0 |
| 25d Put Wing (Spread / OI) | 17.14% / 165.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-26 (days: 49, tag: CLEAN_WINDOW)
- Constituent ETFs: SHLD (7.77%), QTUM (1.54%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-12-07 / CALL |
| Triage / Kill Risk / Score Adj | PASS / 10% / +5.0 |
| 10-K Corpus / Degraded | 14706 chars / No |
| Primary Risk | No evidence found. Strong backlog, raised guidance, fortress balance sheet, no dilution. |
| Tribunal Summary | Strong bull case: Record backlog $292B, raised FY guidance, F-35 upside. No dilution, churn, or margin compression. Geopolitical tailwinds support durability. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-08)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[GD]], [[HII]], [[NOC]], [[RTX]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -16.17 | 48.76% | 2.04 | 0.6725 | 3.85% | -0.2557 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[GD]]

### PRO Anomalies
- **[high] `short_volume_ratio_spike`:** Short selling pressure on LMT surged to 244% of volume, well above its 20-day avg of 21%
- **[medium] `sentiment_price_divergence`:** LMT sentiment reads bullish (0.46) while the share price fell 1.4% on Dec 6
- **[medium] `sentiment_price_divergence`:** LMT sentiment reads bullish (0.46) while the share price fell 1.8% on Dec 6
<!-- STAGE5_END -->
