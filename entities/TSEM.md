---
ticker: TSEM
name: "Tower Semiconductor Ltd."
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: 67.91
quant_composite_score: 83.95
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
s5_d30: 5.87
s5_sv_pct: 57.68
s5_dtc: 2.22
s5_pc_vol: 0.142
s5_em_5d_pct: 9.69
s5_div: 0.365
s5_wc_mat: null
s5_updated: "2026-12-24"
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
wiki_state_hash: e8e61cc2da592db3d1ab309cfd1da74a107201b27d90a9af7e2528863a41c64b
---

# Tower Semiconductor Ltd. (TSEM)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 67.91 / 83.95 |
| Market Cap | $16.67B (Sweet Spot $2B-$80B: Yes) |
| Price | 146.83 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.912 / 0.209 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.8033 / 0.9783 / 0.821 |
| Primary 0.45d Spread / OI / DTE | 47.01% / 1 / 57 |
| 25d Skew Norm / 5d Delta | -0.0263 / -0.0886 |
| 25d Call Wing (Spread / OI) | 40.74% / 4.0 |
| 25d Put Wing (Spread / OI) | 40.00% / 0.0 |
| Risk Note |  | convexity_gate: spread 47.0%; OI 1 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-10 (days: 48, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-24)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]] | [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[GFS]], [[INTC]], [[UMC]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 5.87 | 57.68% | 2.22 | 0.1418 | 9.69% | 0.3653 | None |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[INTC]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $262.20 was 89% above TSEM's recorded price of $138.20 (10 analysts)
- **[medium] `short_volume_ratio_spike`:** Short selling pressure on TSEM surged to 29% of volume, well above its 20-day avg of 17%
- **[medium] `price_sentiment_divergence`:** TSEM price up 3.2% with lower than average volume (1.20M vs 2.16M average, 0.6x), weak move that may not be sustainable
<!-- STAGE5_END -->
