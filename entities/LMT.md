---
ticker: LMT
name: "Lockheed Martin Corporation"
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: 29.16
quant_composite_score: 64.58
market_cap: 140991371978.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "RICH_VOL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 2.53
s5_sv_pct: 64.34
s5_dtc: 2.57
s5_pc_vol: 1.196
s5_em_5d_pct: 3.99
s5_div: 0.015
s5_wc_mat: 0.0
s5_updated: "2026-12-17"
tags:
- pillar/nextgen_compute
- etf/qtum
- etf/shld
- mcap/mega_corridor
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 1ca10e72316e686648b796f34aada76b54cbbaaf000b287a0dc13d0c57683c67
---

# Lockheed Martin Corporation (LMT)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 29.16 / 64.58 |
| Market Cap | $140.99B (Sweet Spot $2B-$80B: No) |
| Price | 610.34 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.417 / 0.162 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / RICH_VOL |
| IV 45d / RV 20d / Vol Ratio | 0.3066 / 0.2596 / 1.181 |
| Primary 0.45d Spread / OI / DTE | 35.48% / 0 / 43 |
| 25d Skew Norm / 5d Delta | 0.0535 / 0.0306 |
| 25d Call Wing (Spread / OI) | 104.09% / 1.0 |
| 25d Put Wing (Spread / OI) | 56.57% / 30.0 |
| Risk Note |  | convexity_gate: spread 35.5%; OI 0 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-26 (days: 40, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-17)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]] | [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[GD]], [[HII]], [[NOC]], [[RTX]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 2.53 | 64.34% | 2.57 | 1.1959 | 3.99% | 0.0155 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[HII]], [[LHX]]

### PRO Anomalies
- **[medium] `sentiment_price_divergence`:** LMT sentiment reads bullish (0.59) while the share price fell 1.7% on Dec 16
- **[medium] `sentiment_price_divergence`:** LMT sentiment reads bullish (0.73) while the share price fell 3.6% on Dec 15
- **[medium] `price_sentiment_divergence`:** LMT price down 3.6% with significantly lower volume (0 vs 1.09M average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
