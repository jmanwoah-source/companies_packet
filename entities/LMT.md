---
ticker: LMT
name: "Lockheed Martin Corporation"
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: 41.6
quant_composite_score: 70.8
market_cap: 140991371978.0
execution_sweet_spot: false
options_gate: "APPROVED"
conv_flag: "RICH_VOL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 27.27
s5_sv_pct: 53.32
s5_dtc: 2.57
s5_pc_vol: 0.581
s5_em_5d_pct: 3.71
s5_div: -0.426
s5_wc_mat: 0.0
s5_updated: "2026-12-15"
tags:
- pillar/nextgen_compute
- etf/qtum
- etf/shld
- mcap/mega_corridor
- tier/neutral
- gate/approved
- liquidity/thin_risk
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 2953d146d74b21f8dc62081a1ed3f13039df3385a90795c1d0c9dc458bb97e83
---

# Lockheed Martin Corporation (LMT)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 41.60 / 70.80 |
| Market Cap | $140.99B (Sweet Spot $2B-$80B: No) |
| Price | 610.34 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.554 / 0.178 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / RICH_VOL |
| IV 45d / RV 20d / Vol Ratio | 0.3059 / 0.2250 / 1.360 |
| Primary 0.45d Spread / OI / DTE | 17.11% / 222 / 31 |
| 25d Skew Norm / 5d Delta | 0.0677 / 0.0508 |
| 25d Call Wing (Spread / OI) | 32.88% / 376.0 |
| 25d Put Wing (Spread / OI) | 33.54% / 212.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-26 (days: 42, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-15)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]] | [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[GD]], [[HII]], [[NOC]], [[RTX]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 27.27 | 53.32% | 2.57 | 0.5808 | 3.71% | -0.4259 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[LHX]]

### PRO Anomalies
- **[medium] `sentiment_price_divergence`:** LMT sentiment reads bullish (0.71) while the share price fell 0.6% on Dec 10
- **[high] `short_volume_ratio_spike`:** Short selling pressure on LMT surged to 174% of volume, well above its 20-day avg of 21%
- **[medium] `sentiment_price_divergence`:** LMT sentiment reads bullish (0.54) while the share price fell 0.5% on Dec 8
<!-- STAGE5_END -->
