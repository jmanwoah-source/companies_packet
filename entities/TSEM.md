---
ticker: TSEM
name: "Tower Semiconductor Ltd."
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: 64.56
quant_composite_score: 82.28
market_cap: 15114877228.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -13.56
s5_sv_pct: 58.07
s5_dtc: 2.22
s5_pc_vol: 5.655
s5_em_5d_pct: 12.37
s5_div: null
s5_wc_mat: null
s5_updated: "2026-12-10"
tags:
- pillar/nextgen_compute
- etf/qtum
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
wiki_state_hash: 5e6abea8b8dbb486d2687c40822c8410fc39bc245c5e3a76550ab0f55161e563
---

# Tower Semiconductor Ltd. (TSEM)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 64.56 / 82.28 |
| Market Cap | $15.11B (Sweet Spot $2B-$80B: Yes) |
| Price | 133.15 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.825 / 0.172 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.8754 / 1.1763 / 0.744 |
| Primary 0.45d Spread / OI / DTE | 66.67% / 54 / 36 |
| 25d Skew Norm / 5d Delta | 0.0756 / 0.0286 |
| 25d Call Wing (Spread / OI) | 98.14% / 369.0 |
| 25d Put Wing (Spread / OI) | 77.19% / 123.0 |
| Risk Note |  | convexity_gate: spread 66.7%; OI 54 < 100 |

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
## Stage 5: Live Signal Telemetry (2026-12-10)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[GFS]], [[INTC]], [[UMC]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -13.56 | 58.07% | 2.22 | 5.6553 | 12.37% | None | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $267.31 was 106% above TSEM's recorded price of $129.74 (10 analysts)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on TSEM surged to 104% of volume, well above its 20-day avg of 17%
- **[medium] `short_interest_spike`:** Short interest in TSEM rose 33% to 6.28M shares (5.6% of float, ~1.6 days to cover)
<!-- STAGE5_END -->
