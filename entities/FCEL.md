---
ticker: FCEL
name: "FuelCell Energy, Inc."
pillar: ENERGY_MATERIALS
tier: WATCHLIST
net_score: -87.03
quant_composite_score: 6.48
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
s5_d30: 0.37
s5_sv_pct: 46.54
s5_dtc: 4.71
s5_pc_vol: 0.331
s5_em_5d_pct: 17.11
s5_div: 0.113
s5_wc_mat: 0.0
s5_updated: "2026-12-17"
tags:
- pillar/energy_materials
- mcap/small
- tier/watchlist
- gate/note_earnings
- action/veto_squeeze
- signal/squeeze_veto
- signal/retail_crowded
wiki_state_hash: 462dd13cca300f9c270ccf775174fbde52f1030ccd40ca1df1e2c0365fb3489c
---

# FuelCell Energy, Inc. (FCEL)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | WATCHLIST |
| Net Score / Quant Composite | -87.03 / 6.48 |
| Market Cap | $638.8M (Sweet Spot $2B-$80B: No) |
| Price | 7.99 |
| Options Gate / Structure | NOTE_EARNINGS / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.116 / 1.250 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 1.0734 / 1.3919 / 0.771 |
| Primary 0.45d Spread / OI / DTE | 53.33% / 7 / 43 |
| 25d Skew Norm / 5d Delta | -0.0055 / -0.0454 |
| 25d Call Wing (Spread / OI) | 107.69% / 0.0 |
| 25d Put Wing (Spread / OI) | 60.87% / 8.0 |
| Risk Note |  | convexity_gate: spread 53.3%; OI 7 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2026-12-17 (days: 0, tag: EARNINGS_BINARY_AVOID)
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
## Stage 5: Live Signal Telemetry (2026-12-17)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[BE]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 0.37 | 46.54% | 4.71 | 0.3312 | 17.11% | 0.1128 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $21.10 was 163% above FCEL's recorded price of $8.02 (10 analysts)
- **[medium] `price_sentiment_divergence`:** FCEL price up 6.5% with significantly lower volume (0 vs 6.46M average, 0.0x), weak move that may not be sustainable
- **[medium] `price_sentiment_divergence`:** FCEL price down 6.5% with significantly lower volume (0 vs 6.50M average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
