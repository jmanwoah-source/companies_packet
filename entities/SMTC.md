---
ticker: SMTC
name: "Semtech Corporation"
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -20.36
quant_composite_score: 39.82
market_cap: 9770912775.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 5.55
s5_sv_pct: 38.16
s5_dtc: 2.3
s5_pc_vol: 0.647
s5_em_5d_pct: 12.51
s5_div: null
s5_wc_mat: 0.0
s5_updated: "2026-12-11"
tags:
- pillar/semi_subsystems
- etf/xsd
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 35e97f9cd872eea526c3a3b5c700470a74fa4cb1657a515b95bfaff3a234e77e
---

# Semtech Corporation (SMTC)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -20.36 / 39.82 |
| Market Cap | $9.77B (Sweet Spot $2B-$80B: Yes) |
| Price | 104.20 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.440 / 0.615 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.8381 / 1.2784 / 0.656 |
| Primary 0.45d Spread / OI / DTE | 42.35% / 80 / 35 |
| 25d Skew Norm / 5d Delta | 0.1077 / -0.0239 |
| 25d Call Wing (Spread / OI) | 75.41% / 1123.0 |
| 25d Put Wing (Spread / OI) | 58.59% / 714.0 |
| Risk Note |  | convexity_gate: spread 42.4%; OI 80 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2026-11-23 (days: -19, tag: CLEAN_WINDOW)
- Constituent ETFs: XSD (1.94%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-04T16:58Z / NONE |
| Triage / Kill Risk / Score Adj | N/A / 65% / N/A |
| 10-K Corpus / Degraded | 14000 chars / No |
| Primary Risk | The issuance of $402.5M in 0% Convertible Senior Notes and the subsequent induced conversions of 2027/2028 notes (issuing ~5.25M shares) create a significant overhang and dilution risk that is not offset by evidenced hyper-growth or backlog expansion in the provided corpus, violating the psfv_carveo |
| Tribunal Summary | Semtech is executing a capital structure transformation that heavily favors debt and equity issuance over organic cash generation, evidenced by the $402.5M 0% Convertible Note issuance and the induced conversion of prior notes which resulted in the issuance of over 5 million new shares. The MD&A highlights a 'growing concentration of demand in AI-related semiconductors,' which the Risk Factors explicitly flags as increasing exposure to cyclical industry trends and competitive pressures, suggesting the company is betting its survival on a volatile, high-beta segment. With no evidence of backlog |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-11)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[CRDO]], [[MTSI]], [[MXL]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 5.55 | 38.16% | 2.3 | 0.6474 | 12.51% | None | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[MXL]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $192.53 was 93% above SMTC's recorded price of $99.38 (15 analysts)
- **[medium] `sentiment_price_divergence`:** SMTC sentiment reads bullish (1.00) while the share price fell 4.5% on Dec 10
- **[medium] `price_sentiment_divergence`:** SMTC price down 4.5% with significantly lower volume (1.35M vs 2.92M average, 0.5x), weak move that may not be sustainable
<!-- STAGE5_END -->
