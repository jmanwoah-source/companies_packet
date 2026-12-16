---
ticker: LMT
name: "Lockheed Martin Corporation"
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: 52.86
quant_composite_score: 76.43
market_cap: 140991371978.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -15.09
s5_sv_pct: 65.37
s5_dtc: 2.57
s5_pc_vol: 0.437
s5_em_5d_pct: 3.92
s5_div: -0.282
s5_wc_mat: 0.0
s5_updated: "2026-12-16"
tags:
- pillar/nextgen_compute
- etf/qtum
- etf/shld
- mcap/mega_corridor
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: f85e97489d21670d0bc98fb8bbe62b10f720072b946bbdfd87ef3388ff6284d1
---

# Lockheed Martin Corporation (LMT)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 52.86 / 76.43 |
| Market Cap | $140.99B (Sweet Spot $2B-$80B: No) |
| Price | 610.34 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.763 / 0.263 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.2738 / 0.2543 / 1.077 |
| Primary 0.45d Spread / OI / DTE | 33.77% / 18 / 30 |
| 25d Skew Norm / 5d Delta | 0.1658 / 0.1429 |
| 25d Call Wing (Spread / OI) | 35.29% / 261.0 |
| 25d Put Wing (Spread / OI) | 12.84% / 579.0 |
| Risk Note |  | convexity_gate: spread 33.8%; OI 18 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-26 (days: 41, tag: CLEAN_WINDOW)
- Constituent ETFs: SHLD (7.68%), QTUM (1.67%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-12-07 / CALL |
| Triage / Kill Risk / Score Adj | PASS / 10% / +5.0 |
| 10-K Corpus / Degraded | 14706 chars / No |
| Primary Risk | No evidence found. Strong backlog, raised guidance, fortress balance sheet, no dilution. |
| Tribunal Summary | Strong bull case: Record backlog $292B, raised FY guidance, F-35 upside. No dilution, churn, or margin compression. Geopolitical tailwinds support durability. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-16)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[GD]], [[HII]], [[NOC]], [[RTX]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -15.09 | 65.37% | 2.57 | 0.4369 | 3.92% | -0.2819 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[LHX]]

### PRO Anomalies
- **[medium] `sentiment_price_divergence`:** LMT sentiment reads bullish (0.73) while the share price fell 3.6% on Dec 15
- **[medium] `price_sentiment_divergence`:** LMT price down 3.6% with significantly lower volume (0 vs 1.09M average, 0.0x), weak move that may not be sustainable
- **[medium] `sentiment_price_divergence`:** LMT sentiment reads bullish (0.71) while the share price fell 0.6% on Dec 10
<!-- STAGE5_END -->
