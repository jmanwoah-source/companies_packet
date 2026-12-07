---
ticker: MTSI
name: "MACOM Technology Solutions Holdings, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 62.18
quant_composite_score: 81.09
market_cap: 17380864659.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -4.01
s5_sv_pct: 41.63
s5_dtc: 1.19
s5_pc_vol: 0.3
s5_em_5d_pct: 10.65
s5_div: null
s5_wc_mat: null
s5_updated: "2026-12-07"
tags:
- pillar/semi_subsystems
- etf/xsd
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/sympathy_lag
wiki_state_hash: 1f788068f0deb594dfe420e8a4fcd215165178adfa030a6bf53d2442b73edd1b
---

# MACOM Technology Solutions Holdings, Inc. (MTSI)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 62.18 / 81.09 |
| Market Cap | $17.38B (Sweet Spot $2B-$80B: Yes) |
| Price | 226.35 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.950 / 0.331 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.7710 / 1.2140 / 0.635 |
| Primary 0.45d Spread / OI / DTE | 29.35% / 3 / 39 |
| 25d Skew Norm / 5d Delta | 0.0931 / -0.0118 |
| 25d Call Wing (Spread / OI) | 64.71% / 21.0 |
| 25d Put Wing (Spread / OI) | 45.36% / 2.0 |
| Risk Note |  | convexity_gate: spread 29.4%; OI 3 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-04 (days: 59, tag: CLEAN_WINDOW)
- Constituent ETFs: XSD (2.45%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-09 / N/A |
| Triage / Kill Risk / Score Adj | N/A / 0% / N/A |
| 10-K Corpus / Degraded | 0 chars / No |
| Customer Concentration | unknown% |
| WIP Inventory Stall | Yes — low |
| Primary Risk | none |
| Tribunal Summary | A=73 B=58 C=95 fin=78 mc=16112732482 kill=0% MODERATE_BULL |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-07)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[CRDO]], [[MXL]], [[SMTC]], [[SWKS]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -4.01 | 41.63% | 1.19 | 0.3 | 10.65% | None | None |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[SWKS]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $322.63 was 42% above MTSI's recorded price of $226.35 (16 analysts)
- **[medium] `analyst_called_it`:** MTSI rose 24.0% over the 5 sessions to Dec 3. Quinn Bolton at Needham raised its price target to $300 on Nov 5, 20 days before the move began. Of the 4 firms that published a price target on MTSI in the 90 days before the move, 1 had revised upward, 2 had revised downward and 1 left targets unchanged.
- **[medium] `price_sentiment_divergence`:** MTSI price up 6.8% with lower than average volume (1.19M vs 1.53M average, 0.8x), weak move that may not be sustainable
<!-- STAGE5_END -->
