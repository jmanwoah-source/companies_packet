---
ticker: SMCI
name: "Super Micro Computer, Inc."
pillar: AI_INFRA
tier: WATCHLIST
net_score: -68.25
quant_composite_score: 15.87
market_cap: 15663233520.0
execution_sweet_spot: true
options_gate: "NOTE_CONVEXITY"
conv_flag: "NO_DATA"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "UNKNOWN"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -69.05
s5_sv_pct: 43.39
s5_dtc: 1.45
s5_pc_vol: 0.496
s5_em_5d_pct: 11.2
s5_div: -0.05
s5_wc_mat: 0.0
s5_updated: "2026-12-02"
tags:
- pillar/ai_infra
- etf/dtcr
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/watchlist
- gate/note_convexity
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 4f1798b633c71f7165a10d5d370885d92189936f44f64d13b3023752d6a50269
---

# Super Micro Computer, Inc. (SMCI)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | WATCHLIST |
| Net Score / Quant Composite | -68.25 / 15.87 |
| Market Cap | $15.66B (Sweet Spot $2B-$80B: Yes) |
| Price | 23.76 |
| Options Gate / Structure | NOTE_CONVEXITY / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / UNKNOWN |
| Bull / Bear Edge | 0.158 / 0.866 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / NO_DATA |
| IV 45d / RV 20d / Vol Ratio | N/A / N/A / N/A |
| Primary 0.45d Spread / OI / DTE | N/A / N/A / N/A |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | N/A / N/A |
| 25d Put Wing (Spread / OI) | N/A / N/A |
| Risk Note |  | convexity_gate: empty option chain |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: DTCR (2.14%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-28 / PUT |
| Triage / Kill Risk / Score Adj | CAUTION / 35% / -3.0 |
| 10-K Corpus / Degraded | 12000 chars / No |
| Primary Risk | Fortress balance sheet (AltmanZ 3.47) and oversold MFI (29.3) create short-squeeze/bounce risk, countering the PUT thesis despite customer concentration risks. |
| Tribunal Summary | Strong balance sheet (AltmanZ 3.47) and oversold technicals (MFI 29.3) pose significant bear-trap risk for a PUT. While customer concentration is a valid fragility, the financial fortress status and potential for a short-squeeze rebound make this a moderate-risk short setup. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-02)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[DELL]], [[HPE]], [[PENG]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -69.05 | 43.39% | 1.45 | 0.496 | 11.2% | -0.0503 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[HPE]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $43.60 sits 70% above current price $25.63 for SMCI (15 analysts)
- **[medium] `price_sentiment_divergence`:** SMCI price up 7.8% with lower than average volume (30.50M vs 45.23M average, 0.7x), weak move that may not be sustainable
- **[medium] `sentiment_price_divergence`:** SMCI sentiment reads bearish (-0.29) while the share price rose 1.9% on Nov 27
<!-- STAGE5_END -->
