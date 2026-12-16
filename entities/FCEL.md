---
ticker: FCEL
name: "FuelCell Energy, Inc."
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: -81.85
quant_composite_score: 9.07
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
s5_d30: 4.2
s5_sv_pct: 47.36
s5_dtc: 4.71
s5_pc_vol: 0.938
s5_em_5d_pct: 16.22
s5_div: 0.087
s5_wc_mat: 0.0
s5_updated: "2026-12-16"
tags:
- pillar/energy_materials
- mcap/small
- tier/neutral
- gate/note_earnings
- signal/sympathy_lag
wiki_state_hash: 2bcf9d45e52108606dc970cfea986a2b737d30808383d02e7b58db17f1210d0f
---

# FuelCell Energy, Inc. (FCEL)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -81.85 / 9.07 |
| Market Cap | $638.8M (Sweet Spot $2B-$80B: No) |
| Price | 7.99 |
| Options Gate / Structure | NOTE_EARNINGS / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.150 / 1.130 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 1.2338 / 1.3842 / 0.891 |
| Primary 0.45d Spread / OI / DTE | 45.16% / 959 / 30 |
| 25d Skew Norm / 5d Delta | -0.1006 / -0.1405 |
| 25d Call Wing (Spread / OI) | 75.00% / 2049.0 |
| 25d Put Wing (Spread / OI) | 60.87% / 1997.0 |
| Risk Note |  | convexity_gate: spread 45.2% |

## Catalyst & Constituent ETFs

- Earnings: 2026-12-17 (days: 1, tag: EARNINGS_BINARY_AVOID)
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
## Stage 5: Live Signal Telemetry (2026-12-16)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[BE]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 4.2 | 47.36% | 4.71 | 0.9375 | 16.22% | 0.0873 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[BE]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $21.10 was 180% above FCEL's recorded price of $7.53 (10 analysts)
- **[medium] `price_sentiment_divergence`:** FCEL price down 6.5% with significantly lower volume (0 vs 6.50M average, 0.0x), weak move that may not be sustainable
- **[medium] `analyst_called_it`:** FCEL fell 23.7% over the 5 sessions to Dec 10. Jefferies cut its price target to $20 on Sep 8, 86 days before the move began. Of the 4 firms that published a price target on FCEL in the 90 days before the move, 2 had revised downward, 0 had revised upward and 2 left targets unchanged.
<!-- STAGE5_END -->
