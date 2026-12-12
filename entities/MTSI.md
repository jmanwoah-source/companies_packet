---
ticker: MTSI
name: "MACOM Technology Solutions Holdings, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 14.45
quant_composite_score: 57.23
market_cap: 17544422166.0
execution_sweet_spot: true
options_gate: "NOTE_CONVEXITY"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -8.03
s5_sv_pct: 39.41
s5_dtc: 1.71
s5_pc_vol: 0.049
s5_em_5d_pct: 11.0
s5_div: null
s5_wc_mat: null
s5_updated: "2026-12-11"
tags:
- pillar/semi_subsystems
- etf/xsd
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_convexity
- liquidity/thin_risk
- signal/sympathy_lag
wiki_state_hash: 2f0f980d1e91edf48b6827b28140c51ecf26ad88dae304d65a95126a55d33d58
---

# MACOM Technology Solutions Holdings, Inc. (MTSI)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 14.45 / 57.23 |
| Market Cap | $17.54B (Sweet Spot $2B-$80B: Yes) |
| Price | 228.48 |
| Options Gate / Structure | NOTE_CONVEXITY / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.527 / 0.403 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.7752 / 1.1384 / 0.681 |
| Primary 0.45d Spread / OI / DTE | 17.14% / 3 / 35 |
| 25d Skew Norm / 5d Delta | 0.0980 / N/A |
| 25d Call Wing (Spread / OI) | 39.47% / 21.0 |
| 25d Put Wing (Spread / OI) | 40.84% / 9.0 |
| Risk Note |  | convexity_gate: OI 3 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-04 (days: 54, tag: CLEAN_WINDOW)
- Constituent ETFs: XSD (2.43%)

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
## Stage 5: Live Signal Telemetry (2026-12-11)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[CRDO]], [[MXL]], [[SMTC]], [[SWKS]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -8.03 | 39.41% | 1.71 | 0.0487 | 11.0% | None | None |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[MXL]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $322.63 was 48% above MTSI's recorded price of $217.40 (16 analysts)
- **[medium] `sentiment_price_divergence`:** MTSI sentiment reads bearish (-1.00) while the share price rose 4.2% on Dec 9
- **[medium] `price_sentiment_divergence`:** MTSI price down 5.2% with significantly lower volume (0 vs 1.55M average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
