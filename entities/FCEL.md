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
s5_action: "MONITOR"
s5_d30: 0.0
s5_sv_pct: 55.91
s5_dtc: 4.71
s5_pc_vol: 0.422
s5_em_5d_pct: 16.15
s5_div: 0.085
s5_wc_mat: 0.0
s5_updated: "2026-12-15"
tags:
- pillar/energy_materials
- mcap/small
- tier/watchlist
- gate/note_earnings
- signal/sympathy_lag
wiki_state_hash: 4d4a8863c9495d6207c4f43216aaada1ed32cfc806a059311da13b28dc47a52a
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
| IV 45d / RV 20d / Vol Ratio | 1.1554 / 1.4226 / 0.812 |
| Primary 0.45d Spread / OI / DTE | 30.30% / 219 / 31 |
| 25d Skew Norm / 5d Delta | 0.0015 / 0.2581 |
| 25d Call Wing (Spread / OI) | 85.71% / 3294.0 |
| 25d Put Wing (Spread / OI) | 114.29% / 198.0 |
| Risk Note |  | convexity_gate: spread 30.3% |

## Catalyst & Constituent ETFs

- Earnings: 2026-12-17 (days: 2, tag: EARNINGS_BINARY_AVOID)
- Constituent ETFs: None

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-12-15 / PUT |
| Triage / Kill Risk / Score Adj | PASS / 5% / +5.0 |
| 10-K Corpus / Degraded | 9695 chars / No |
| Primary Risk | No fortress balance sheet (AltmanZ -0.58). Management admits 'uncertainties' and 'execution' risk. Analysts cutting targets. No hidden backlog/RPO inflection. Distress confirms PUT thesis. |
| Tribunal Summary | FCEL shows severe financial distress (AltmanZ -0.58, Piotroski 3). Management spin on 'AI opportunity' contradicted by 'execution' risks and analyst downgrades. No cash/FCF fortress. Bear trap risk is NONE; distress supports PUT. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-15)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[BE]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 0.0 | 55.91% | 4.71 | 0.4221 | 16.15% | 0.0846 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[BE]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $21.10 was 182% above FCEL's recorded price of $7.47 (10 analysts)
- **[medium] `price_sentiment_divergence`:** FCEL price down 6.5% with significantly lower volume (0 vs 6.50M average, 0.0x), weak move that may not be sustainable
- **[medium] `analyst_called_it`:** FCEL fell 23.7% over the 5 sessions to Dec 10. Jefferies cut its price target to $20 on Sep 8, 86 days before the move began. Of the 4 firms that published a price target on FCEL in the 90 days before the move, 2 had revised downward, 0 had revised upward and 2 left targets unchanged.
<!-- STAGE5_END -->
