---
ticker: TSEM
name: "Tower Semiconductor Ltd."
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: 77.87
quant_composite_score: 88.93
market_cap: 15114877228.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 19.08
s5_sv_pct: 47.81
s5_dtc: 1.61
s5_pc_vol: 0.37
s5_em_5d_pct: 12.44
s5_div: null
s5_wc_mat: null
s5_updated: "2026-12-09"
tags:
- pillar/nextgen_compute
- etf/qtum
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
- signal/sympathy_lag
wiki_state_hash: fc3050141b79ad0f28515acc3fe4251d4dcc508cfaa020e6e63ebb7078110cff
---

# Tower Semiconductor Ltd. (TSEM)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 77.87 / 88.93 |
| Market Cap | $15.11B (Sweet Spot $2B-$80B: Yes) |
| Price | 133.15 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 1.043 / 0.157 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.7711 / 1.1674 / 0.660 |
| Primary 0.45d Spread / OI / DTE | 35.03% / 705 / 37 |
| 25d Skew Norm / 5d Delta | 0.1262 / 0.0792 |
| 25d Call Wing (Spread / OI) | 76.29% / 80.0 |
| 25d Put Wing (Spread / OI) | 36.80% / 142.0 |
| Risk Note |  | convexity_gate: spread 35.0% |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: QTUM (0.82%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-12-05 / CALL |
| Triage / Kill Risk / Score Adj | PASS / 35% / -2.0 |
| 10-K Corpus / Degraded | 10700 chars / No |
| Primary Risk | Thin short wing in debit spread structure creates gamma risk; short interest spike (33%) indicates near-term volatility headwind. |
| Tribunal Summary | Bullish fundamentals (record rev, AI photonics) clash with structural options risk (thin short wing) and rising short interest (6.28M shares). Thin liquidity amplifies downside if short squeeze reverses. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-09)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]] | [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[GFS]], [[INTC]], [[UMC]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 19.08 | 47.81% | 1.61 | 0.3705 | 12.44% | None | None |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[INTC]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $267.31 was 113% above TSEM's recorded price of $124.99 (10 analysts)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on TSEM surged to 75% of volume, well above its 20-day avg of 17%
- **[medium] `short_interest_spike`:** Short interest in TSEM rose 33% to 6.28M shares (5.6% of float, ~1.6 days to cover)
<!-- STAGE5_END -->
