---
ticker: FTAI
name: "FTAI Aviation Ltd."
pillar: DEFENSE
tier: MIRAGE_SHORT
net_score: -86.24
quant_composite_score: 6.88
market_cap: 16933564580.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 9.63
s5_sv_pct: 45.56
s5_dtc: 3.29
s5_pc_vol: 0.604
s5_em_5d_pct: 9.55
s5_div: null
s5_wc_mat: null
s5_updated: "2026-11-29"
tags:
- pillar/defense
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/mirage_short
- gate/approved
- liquidity/thin_risk
wiki_state_hash: 8d6e4351241bb6ddd5211e1bf539ee18bba858971b4dfe80e064eaedd4613b20
---

# FTAI Aviation Ltd. (FTAI)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | MIRAGE_SHORT |
| Net Score / Quant Composite | -86.24 / 6.88 |
| Market Cap | $16.93B (Sweet Spot $2B-$80B: Yes) |
| Price | 165.59 |
| Options Gate / Structure | APPROVED / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.070 / 1.177 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.6245 / 1.1876 / 0.526 |
| Primary 0.45d Spread / OI / DTE | 12.73% / 124 / 48 |
| 25d Skew Norm / 5d Delta | 0.0445 / N/A |
| 25d Call Wing (Spread / OI) | 68.04% / 610.0 |
| 25d Put Wing (Spread / OI) | 40.00% / 161.0 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: None

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-28 / PUT |
| Triage / Kill Risk / Score Adj | CAUTION / 65% / -8.0 |
| 10-K Corpus / Degraded | 13146 chars / No |
| Primary Risk | High AltmanZ (4.31) and strong 2027 EBITDA/FCF guidance create a fundamental floor. Fortress balance sheet and positive cash flow trajectory are direct bear-trap risks for a PUT. |
| Tribunal Summary | FTAI exhibits fortress balance sheet (Z=4.31) and positive operational inflection. Management guides for substantial EBITDA growth in 2027 with improving FCF conversion. The lack of distress signals and strong liquidity cushion significantly increases the risk of a short squeeze or valuation rebound, invalidating the bearish PUT thesis. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-11-29)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 9.63 | 45.56% | 3.29 | 0.6044 | 9.55% | None | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $341.82 sits 106% above current price $165.59 for FTAI (11 analysts)
- **[medium] `price_sentiment_divergence`:** FTAI price up 2.7% with significantly lower volume (449.07K vs 1.49M average, 0.3x), weak move that may not be sustainable
- **[high] `volume_drop_anomaly`:** FTAI shows unusual volume drop: 449.07K vs 1.49M average (0.3x normal), indicating decreased interest or consolidation phase
<!-- STAGE5_END -->
