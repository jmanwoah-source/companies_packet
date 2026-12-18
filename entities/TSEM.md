---
ticker: TSEM
name: "Tower Semiconductor Ltd."
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: 67.97
quant_composite_score: 83.99
market_cap: 14626751264.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 1.27
s5_sv_pct: 54.0
s5_dtc: 2.22
s5_pc_vol: 0.812
s5_em_5d_pct: 10.52
s5_div: 0.23
s5_wc_mat: null
s5_updated: "2026-12-18"
tags:
- pillar/nextgen_compute
- etf/qtum
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
wiki_state_hash: 7ecaf99793ff709aafec691d87b51b3d4891b3678f2adaf3809c4b2eddcf20db
---

# Tower Semiconductor Ltd. (TSEM)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 67.97 / 83.99 |
| Market Cap | $14.63B (Sweet Spot $2B-$80B: Yes) |
| Price | 128.85 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.873 / 0.169 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.7078 / 1.2226 / 0.579 |
| Primary 0.45d Spread / OI / DTE | 58.82% / 4 / 42 |
| 25d Skew Norm / 5d Delta | 0.0623 / 0.0500 |
| 25d Call Wing (Spread / OI) | 123.00% / 12.0 |
| 25d Put Wing (Spread / OI) | 34.71% / 0.0 |
| Risk Note |  | convexity_gate: spread 58.8%; OI 4 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-10 (days: 54, tag: CLEAN_WINDOW)
- Constituent ETFs: QTUM (0.74%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-12-05 / CALL |
| Triage / Kill Risk / Score Adj | PASS / 35% / -2.0 |
| 10-K Corpus / Degraded | 10700 chars / No |
| Primary Risk | Thin short wing in debit spread structure creates gamma risk; short interest spike (33%) indicates near-term volatility headwind. |
| Tribunal Summary | Bullish fundamentals (record rev, AI photonics) clash with structural options risk (thin short wing) and rising short interest (6.28M shares). Thin liquidity amplifies downside if short squeeze reverses. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-18)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[GFS]], [[INTC]], [[UMC]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 1.27 | 54.0% | 2.22 | 0.8124 | 10.52% | 0.2298 | None |

### PRO Anomalies
- **[medium] `analyst_called_it`:** TSEM rose 24.1% over the 5 sessions to Dec 17. Simon Coles at Barclays raised its price target to $310 on Sep 18, 83 days before the move began. Of the 4 firms that published a price target on TSEM in the 90 days before the move, 1 had revised upward, 2 had revised downward and 1 left targets unchanged.
- **[medium] `analyst_target_divergence`:** Analyst mean target $261.90 was 73% above TSEM's recorded price of $150.73 (10 analysts)
- **[medium] `sentisense_score_3std_deviation`:** TSEM SentiSense Score is significantly above, 3.5 standard deviations above baseline (current: 30.54, baseline: 1.64)
<!-- STAGE5_END -->
