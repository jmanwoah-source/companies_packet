---
ticker: BWXT
name: "BWX Technologies, Inc."
pillar: DEFENSE
tier: NEUTRAL
net_score: 10.22
quant_composite_score: 55.11
market_cap: 12923734037.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 16.05
s5_sv_pct: 40.37
s5_dtc: 3.08
s5_pc_vol: 0.824
s5_em_5d_pct: 5.57
s5_div: 0.194
s5_wc_mat: 0.0
s5_updated: "2026-12-31"
tags:
- pillar/defense
- etf/shld
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
wiki_state_hash: 94ed4492ce40f21cf28fd10bba53001fcc38e231d73c25e657c702e8f2e4e881
---

# BWX Technologies, Inc. (BWXT)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 10.22 / 55.11 |
| Market Cap | $12.92B (Sweet Spot $2B-$80B: Yes) |
| Price | 141.05 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.541 / 0.454 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.3936 / 0.3915 / 1.005 |
| Primary 0.45d Spread / OI / DTE | 25.35% / 135 / 50 |
| 25d Skew Norm / 5d Delta | 0.1214 / N/A |
| 25d Call Wing (Spread / OI) | 53.06% / 118.0 |
| 25d Put Wing (Spread / OI) | 23.53% / 228.0 |
| Risk Note |  | convexity_gate: spread 25.4% |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-22 (days: 53, tag: CLEAN_WINDOW)
- Constituent ETFs: SHLD (2.10%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-06T22:37Z / NONE |
| Triage / Kill Risk / Score Adj | N/A / 35% / N/A |
| 10-K Corpus / Degraded | 14000 chars / No |
| Customer Concentration | 68.0% |
| Primary Risk | The primary structural risk is the 68% reliance on U.S. Government contracts subject to annual Congressional appropriations and potential termination for convenience, which creates a binary funding risk that cannot be fully de-risked by backlog due to the political nature of the funding source. |
| Tribunal Summary | BWXT's long thesis is structurally tethered to the U.S. federal budget, with 68% of revenue derived from government contracts that are subject to annual appropriation and termination for convenience. While the company reports a strong Altman Z-score (6.74) and positive gross margin momentum (+139 bps QoQ), the lack of a PSFV carveout (0.0976) indicates that the current growth is not sufficiently decoupled from share count growth to justify a 'fortress' rating against dilution risks. The 0.18% YoY share count increase is minimal, but the absence of a documented backlog-to-revenue ratio in the p |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-31)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 16.05 | 40.37% | 3.08 | 0.8239 | 5.57% | 0.1944 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $194.51 was 42% above BWXT's recorded price of $136.92 (15 analysts)
- **[medium] `sentiment_price_divergence`:** BWXT sentiment reads bullish (0.60) while the share price fell 1.6% on Dec 30
- **[medium] `sentiment_price_divergence`:** BWXT sentiment reads bullish (1.00) while the share price fell 0.3% on Dec 28
<!-- STAGE5_END -->
