---
ticker: SMTC
name: "Semtech Corporation"
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -18.39
quant_composite_score: 40.8
market_cap: 9880624560.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "NORMAL"
short_wing_warning: "OK"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -53.89
s5_sv_pct: 36.6
s5_dtc: 2.22
s5_pc_vol: 0.592
s5_em_5d_pct: 12.78
s5_div: null
s5_wc_mat: 0.0
s5_updated: "2026-12-08"
tags:
- pillar/semi_subsystems
- etf/xsd
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/approved
- liquidity/normal
- signal/skew_extreme
wiki_state_hash: 873a726d85c1aeaf1a1f7a8687fb58bffbccfeabad653f3bcb411d295469a5b9
---

# Semtech Corporation (SMTC)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -18.39 / 40.80 |
| Market Cap | $9.88B (Sweet Spot $2B-$80B: Yes) |
| Price | 105.37 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | NORMAL / OK |
| Bull / Bear Edge | 0.478 / 0.636 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.8599 / 1.3950 / 0.616 |
| Primary 0.45d Spread / OI / DTE | 10.99% / 121 / 38 |
| 25d Skew Norm / 5d Delta | 0.1261 / 0.0456 |
| 25d Call Wing (Spread / OI) | 18.60% / 1053.0 |
| 25d Put Wing (Spread / OI) | 16.06% / 710.0 |

## Catalyst & Constituent ETFs

- Earnings: 2026-11-23 (days: -15, tag: POST_EARNINGS_DRIFT)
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
## Stage 5: Live Signal Telemetry (2026-12-08)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[CRDO]], [[MTSI]], [[MXL]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -53.89 | 36.6% | 2.22 | 0.5921 | 12.78% | None | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $192.53 was 90% above SMTC's recorded price of $101.16 (15 analysts)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on SMTC surged to 155% of volume, well above its 20-day avg of 18%
- **[medium] `options_skew_extreme`:** SMTC 25-delta skew steepened to the 98th percentile of its 1-year range: demand for downside protection is unusually strong.
<!-- STAGE5_END -->
