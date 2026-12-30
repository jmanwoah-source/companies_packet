---
ticker: TSEM
name: "Tower Semiconductor Ltd."
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: 66.15
quant_composite_score: 83.08
market_cap: 15105795815.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -18.64
s5_sv_pct: 53.72
s5_dtc: 3.13
s5_pc_vol: 2.929
s5_em_5d_pct: 9.9
s5_div: null
s5_wc_mat: null
s5_updated: "2026-12-30"
tags:
- pillar/nextgen_compute
- etf/qtum
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
wiki_state_hash: 5596c633738f5cd5f90d1268604ce422801d24b7223216578607fe273d286250
---

# Tower Semiconductor Ltd. (TSEM)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 66.15 / 83.08 |
| Market Cap | $15.11B (Sweet Spot $2B-$80B: Yes) |
| Price | 133.07 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.892 / 0.216 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.7789 / 0.9599 / 0.811 |
| Primary 0.45d Spread / OI / DTE | 48.08% / 7 / 51 |
| 25d Skew Norm / 5d Delta | 0.0792 / 0.1055 |
| 25d Call Wing (Spread / OI) | 102.70% / 0.0 |
| 25d Put Wing (Spread / OI) | 70.27% / 1.0 |
| Risk Note |  | convexity_gate: spread 48.1%; OI 7 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-10 (days: 42, tag: CLEAN_WINDOW)
- Constituent ETFs: QTUM (1.14%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-12-05 / CALL |
| Triage / Kill Risk / Score Adj | PASS / 35% / -2.0 |
| 10-K Corpus / Degraded | 10700 chars / No |
| Primary Risk | Thin short wing in debit spread structure creates gamma risk; short interest spike (33%) indicates near-term volatility headwind. |
| Tribunal Summary | Bullish fundamentals (record rev, AI photonics) clash with structural options risk (thin short wing) and rising short interest (6.28M shares). Thin liquidity amplifies downside if short squeeze reverses. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-30)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[GFS]], [[INTC]], [[UMC]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -18.64 | 53.72% | 3.13 | 2.9291 | 9.9% | None | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $262.20 was 102% above TSEM's recorded price of $129.47 (10 analysts)
- **[medium] `price_sentiment_divergence`:** TSEM price down 2.2% with significantly lower volume (0 vs 1.91M average, 0.0x), weak move that may not be sustainable
- **[medium] `price_sentiment_divergence`:** TSEM price down 3.7% with significantly lower volume (789.63K vs 2.08M average, 0.4x), weak move that may not be sustainable
<!-- STAGE5_END -->
