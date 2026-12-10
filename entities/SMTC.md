---
ticker: SMTC
name: "Semtech Corporation"
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -22.6
quant_composite_score: 38.7
market_cap: 9880624560.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -18.22
s5_sv_pct: 44.05
s5_dtc: 2.3
s5_pc_vol: 0.365
s5_em_5d_pct: 12.44
s5_div: null
s5_wc_mat: 0.0
s5_updated: "2026-12-10"
tags:
- pillar/semi_subsystems
- etf/xsd
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/approved
- liquidity/thin_risk
- signal/skew_extreme
wiki_state_hash: 0a05826bc2eb0f6f795677d272b5f9d34b66ed6b38c4c2d6d5694380f41ea1d5
---

# Semtech Corporation (SMTC)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -22.60 / 38.70 |
| Market Cap | $9.88B (Sweet Spot $2B-$80B: Yes) |
| Price | 105.37 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.380 / 0.576 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.9073 / 1.3281 / 0.683 |
| Primary 0.45d Spread / OI / DTE | 18.58% / 128 / 36 |
| 25d Skew Norm / 5d Delta | 0.0720 / -0.0077 |
| 25d Call Wing (Spread / OI) | 43.48% / 316.0 |
| 25d Put Wing (Spread / OI) | 30.93% / 298.0 |

## Catalyst & Constituent ETFs

- Earnings: 2026-11-23 (days: -17, tag: CLEAN_WINDOW)
- Constituent ETFs: XSD (1.96%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-04T16:58Z / NONE |
| Triage / Kill Risk / Score Adj | N/A / 65% / N/A |
| 10-K Corpus / Degraded | 14000 chars / No |
| Primary Risk | The issuance of $402.5M in 0% Convertible Senior Notes and the subsequent induced conversions of 2027/2028 notes (issuing ~5.25M shares) create a significant overhang and dilution risk that is not offset by evidenced hyper-growth or backlog expansion in the provided corpus, violating the psfv_carveo |
| Tribunal Summary | Semtech is executing a capital structure transformation that heavily favors debt and equity issuance over organic cash generation, evidenced by the $402.5M 0% Convertible Note issuance and the induced conversion of prior notes which resulted in the issuance of over 5 million new shares. The MD&A highlights a 'growing concentration of demand in AI-related semiconductors,' which the Risk Factors explicitly flags as increasing exposure to cyclical industry trends and competitive pressures, suggesting the company is betting its survival on a volatile, high-beta segment. With no evidence of backlog |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-10)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[CRDO]], [[MTSI]], [[MXL]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -18.22 | 44.05% | 2.3 | 0.3646 | 12.44% | None | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $192.53 was 85% above SMTC's recorded price of $104.05 (15 analysts)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on SMTC surged to 100% of volume, well above its 20-day avg of 18%
- **[medium] `price_sentiment_divergence`:** SMTC price up 4.1% with significantly lower volume (1.20M vs 2.99M average, 0.4x), weak move that may not be sustainable
<!-- STAGE5_END -->
