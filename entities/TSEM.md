---
ticker: TSEM
name: "Tower Semiconductor Ltd."
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: 63.57
quant_composite_score: 81.79
market_cap: 16667798899.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 5.53
s5_sv_pct: 75.28
s5_dtc: 2.22
s5_pc_vol: 2.544
s5_em_5d_pct: 9.97
s5_div: 0.32
s5_wc_mat: null
s5_updated: "2026-12-23"
tags:
- pillar/nextgen_compute
- etf/qtum
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
wiki_state_hash: 613cfef0b84fa8ff253f87a4f6cc3a678a453ea56082aaafad432654b2dd9542
---

# Tower Semiconductor Ltd. (TSEM)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 63.57 / 81.79 |
| Market Cap | $16.67B (Sweet Spot $2B-$80B: Yes) |
| Price | 146.83 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.900 / 0.262 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.7275 / 1.0447 / 0.696 |
| Primary 0.45d Spread / OI / DTE | 48.70% / 4 / 58 |
| 25d Skew Norm / 5d Delta | 0.0942 / 0.0319 |
| 25d Call Wing (Spread / OI) | 68.09% / 0.0 |
| 25d Put Wing (Spread / OI) | 54.78% / 10.0 |
| Risk Note |  | convexity_gate: spread 48.7%; OI 4 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-10 (days: 49, tag: CLEAN_WINDOW)
- Constituent ETFs: QTUM (0.86%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-12-05 / CALL |
| Triage / Kill Risk / Score Adj | PASS / 35% / -2.0 |
| 10-K Corpus / Degraded | 10700 chars / No |
| Primary Risk | Thin short wing in debit spread structure creates gamma risk; short interest spike (33%) indicates near-term volatility headwind. |
| Tribunal Summary | Bullish fundamentals (record rev, AI photonics) clash with structural options risk (thin short wing) and rising short interest (6.28M shares). Thin liquidity amplifies downside if short squeeze reverses. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-23)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[GFS]], [[INTC]], [[UMC]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 5.53 | 75.28% | 2.22 | 2.5436 | 9.97% | 0.3199 | None |

### PRO Anomalies
- **[medium] `mentions_3std_deviation`:** TSEM Mentions is significantly above, 3.3 standard deviations above baseline (current: 13.00, baseline: 4.68)
- **[medium] `analyst_target_divergence`:** Analyst mean target $262.20 was 95% above TSEM's recorded price of $133.86 (10 analysts)
- **[medium] `short_volume_ratio_spike`:** Short selling pressure on TSEM surged to 29% of volume, well above its 20-day avg of 17%
<!-- STAGE5_END -->
