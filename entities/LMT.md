---
ticker: LMT
name: "Lockheed Martin Corporation"
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: 24.88
quant_composite_score: 62.44
market_cap: 144865319790.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "RICH_VOL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -19.83
s5_sv_pct: 53.79
s5_dtc: 2.57
s5_pc_vol: 0.403
s5_em_5d_pct: 3.71
s5_div: -0.176
s5_wc_mat: 0.0
s5_updated: "2026-12-10"
tags:
- pillar/nextgen_compute
- etf/qtum
- etf/shld
- mcap/mega_corridor
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 9ece5abff123b7660375d94fa6c9b2c6d439ae53f4caf9491491689741604a8b
---

# Lockheed Martin Corporation (LMT)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 24.88 / 62.44 |
| Market Cap | $144.87B (Sweet Spot $2B-$80B: No) |
| Price | 627.11 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.441 / 0.225 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / RICH_VOL |
| IV 45d / RV 20d / Vol Ratio | 0.2725 / 0.2303 / 1.183 |
| Primary 0.45d Spread / OI / DTE | 38.79% / 203 / 36 |
| 25d Skew Norm / 5d Delta | 0.0169 / -0.0533 |
| 25d Call Wing (Spread / OI) | 30.99% / 279.0 |
| 25d Put Wing (Spread / OI) | 18.78% / 165.0 |
| Risk Note |  | convexity_gate: spread 38.8% |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-26 (days: 47, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-10)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[GD]], [[HII]], [[NOC]], [[RTX]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -19.83 | 53.79% | 2.57 | 0.403 | 3.71% | -0.1764 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[LHX]]

### PRO Anomalies
- **[high] `short_volume_ratio_spike`:** Short selling pressure on LMT surged to 174% of volume, well above its 20-day avg of 21%
- **[medium] `sentiment_price_divergence`:** LMT sentiment reads bullish (0.54) while the share price fell 0.5% on Dec 8
- **[high] `short_volume_ratio_spike`:** Short selling pressure on LMT surged to 110% of volume, well above its 20-day avg of 21%
<!-- STAGE5_END -->
