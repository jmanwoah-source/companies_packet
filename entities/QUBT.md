---
ticker: QUBT
name: "Quantum Computing, Inc."
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: 74.02
quant_composite_score: 87.01
market_cap: 1277625798.0
execution_sweet_spot: false
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -11.8
s5_sv_pct: 65.44
s5_dtc: 7.8
s5_pc_vol: 0.318
s5_em_5d_pct: 13.75
s5_div: 0.119
s5_wc_mat: null
s5_updated: "2026-12-09"
tags:
- pillar/nextgen_compute
- etf/qtum
- mcap/small
- tier/neutral
- gate/approved
- liquidity/thin_risk
- signal/sympathy_lag
wiki_state_hash: e362ff027e54cd842711cc080eeac27aaf26b02179f7a504f94cbb34cef77672
---

# Quantum Computing, Inc. (QUBT)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 74.02 / 87.01 |
| Market Cap | $1.28B (Sweet Spot $2B-$80B: No) |
| Price | 5.63 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 1.005 / 0.197 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.8228 / 0.9831 / 0.837 |
| Primary 0.45d Spread / OI / DTE | 15.93% / 2898 / 37 |
| 25d Skew Norm / 5d Delta | 0.1217 / -0.3012 |
| 25d Call Wing (Spread / OI) | 21.43% / 11572.0 |
| 25d Put Wing (Spread / OI) | 49.18% / 9772.0 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: QTUM (0.85%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-12-07 / CALL |
| Triage / Kill Risk / Score Adj | PASS / 35% / -5.0 |
| 10-K Corpus / Degraded | 14646 chars / No |
| Primary Risk | PiotroskiF=2/9 signals weak fundamentals despite fortress balance sheet. Thin short wing in debit spread amplifies downside risk if guidance misses. |
| Tribunal Summary | Strong balance sheet (AltmanZ 16.48) and record revenue support thesis, but PiotroskiF=2/9 indicates poor operational efficiency. The 45D debit spread has a thin short wing, leaving significant downside exposure if the Dirac-3 shipment or integration milestones slip. No major bull traps detected, but fundamental weakness warrants caution. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-09)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[INFQ]], [[IONQ]], [[QBTS]], [[QNT]], [[RGTI]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -11.8 | 65.44% | 7.8 | 0.3177 | 13.75% | 0.1194 | None |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[QBTS]], [[RGTI]]

### PRO Anomalies
- **[high] `short_volume_ratio_spike`:** Short selling pressure on QUBT surged to 79% of volume, well above its 20-day avg of 26%
- **[medium] `sentiment_price_divergence`:** QUBT sentiment reads bearish (-0.11) while the share price rose 3.4% on Dec 8
- **[medium] `analyst_target_divergence`:** Analyst mean target $16.67 was 203% above QUBT's recorded price of $5.49 (6 analysts)
<!-- STAGE5_END -->
