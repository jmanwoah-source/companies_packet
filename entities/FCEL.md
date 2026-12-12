---
ticker: FCEL
name: "FuelCell Energy, Inc."
pillar: ENERGY_MATERIALS
tier: WATCHLIST
net_score: -87.83
quant_composite_score: 6.08
market_cap: 638834026.0
execution_sweet_spot: false
options_gate: "NOTE_EARNINGS"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 22.23
s5_sv_pct: 56.71
s5_dtc: 4.71
s5_pc_vol: 0.38
s5_em_5d_pct: 17.59
s5_div: 0.124
s5_wc_mat: null
s5_updated: "2026-12-11"
tags:
- pillar/energy_materials
- mcap/small
- tier/watchlist
- gate/note_earnings
- action/veto_squeeze
- signal/squeeze_veto
wiki_state_hash: 6d56c9dccd6fa2ed0202925fca342f08bbea6c0f5fafa139864c0543d52b12f5
---

# FuelCell Energy, Inc. (FCEL)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | WATCHLIST |
| Net Score / Quant Composite | -87.83 / 6.08 |
| Market Cap | $638.8M (Sweet Spot $2B-$80B: No) |
| Price | 7.99 |
| Options Gate / Structure | NOTE_EARNINGS / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.083 / 1.246 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 1.1091 / 1.4202 / 0.781 |
| Primary 0.45d Spread / OI / DTE | 62.07% / 872 / 35 |
| 25d Skew Norm / 5d Delta | 0.0399 / 0.1528 |
| 25d Call Wing (Spread / OI) | 76.92% / 1806.0 |
| 25d Put Wing (Spread / OI) | 61.54% / 2012.0 |
| Risk Note |  | convexity_gate: spread 62.1% |

## Catalyst & Constituent ETFs

- Earnings: 2026-12-17 (days: 5, tag: EARNINGS_BINARY_AVOID)
- Constituent ETFs: None

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-12-10 / PUT |
| Triage / Kill Risk / Score Adj | PASS / 23% / +2.0 |
| 10-K Corpus / Degraded | 9334 chars / No |
| Primary Risk | No fortress balance sheet (AltmanZ -0.24). No backlog inflection or guidance raise. Short squeeze risk is high (111% vol), but no structural floor exists. |
| Tribunal Summary | No bear trap signals. AltmanZ -0.24 and PiotroskiF 3 confirm distress. Short volume spike (111%) poses short-squeeze risk, but no cash/FCF fortress or guidance raise to support a sustained rebound floor. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-11)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[BE]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 22.23 | 56.71% | 4.71 | 0.3802 | 17.59% | 0.1236 | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $21.10 was 148% above FCEL's recorded price of $8.48 (10 analysts)
- **[medium] `analyst_called_it`:** FCEL fell 23.7% over the 5 sessions to Dec 10. Jefferies cut its price target to $20 on Sep 8, 86 days before the move began. Of the 4 firms that published a price target on FCEL in the 90 days before the move, 2 had revised downward, 0 had revised upward and 2 left targets unchanged.
- **[medium] `price_sentiment_divergence`:** FCEL price down 4.8% with lower than average volume (4.00M vs 6.59M average, 0.6x), weak move that may not be sustainable
<!-- STAGE5_END -->
