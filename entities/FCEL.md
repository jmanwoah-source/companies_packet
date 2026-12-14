---
ticker: FCEL
name: "FuelCell Energy, Inc."
pillar: ENERGY_MATERIALS
tier: WATCHLIST
net_score: -86.06
quant_composite_score: 6.97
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
s5_d30: -14.45
s5_sv_pct: 35.35
s5_dtc: 4.71
s5_pc_vol: 1.292
s5_em_5d_pct: 15.81
s5_div: 0.114
s5_wc_mat: 0.0
s5_updated: "2026-12-14"
tags:
- pillar/energy_materials
- mcap/small
- tier/watchlist
- gate/note_earnings
wiki_state_hash: f9ef59332c0c600f43bf35cd8beac3d9ac0b38373dfbd3631e3b9506934087e2
---

# FuelCell Energy, Inc. (FCEL)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | WATCHLIST |
| Net Score / Quant Composite | -86.06 / 6.97 |
| Market Cap | $638.8M (Sweet Spot $2B-$80B: No) |
| Price | 7.99 |
| Options Gate / Structure | NOTE_EARNINGS / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.083 / 1.185 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 1.1448 / 1.4181 / 0.807 |
| Primary 0.45d Spread / OI / DTE | 25.00% / 218 / 32 |
| 25d Skew Norm / 5d Delta | -0.0026 / 0.0114 |
| 25d Call Wing (Spread / OI) | 85.71% / 3174.0 |
| 25d Put Wing (Spread / OI) | 120.00% / 198.0 |
| Risk Note |  | convexity_gate: spread 25.0% |

## Catalyst & Constituent ETFs

- Earnings: 2026-12-17 (days: 3, tag: EARNINGS_BINARY_AVOID)
- Constituent ETFs: None

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-12-14 / PUT |
| Triage / Kill Risk / Score Adj | CAUTION / 37% / -2.0 |
| 10-K Corpus / Degraded | 9701 chars / No |
| Primary Risk | AltmanZ -0.58 confirms distress. Spin (AI demand) contradicts 10-K risks (execution/financing). Analyst targets diverge 164% from price. No liquidity floor. |
| Tribunal Summary | FCEL exhibits severe distress (AltmanZ -0.58, Piotroski 3). Management spins AI tailwinds, but 10-K highlights execution/financing risks. Analyst divergence and thin liquidity confirm PUT thesis; no bear trap floor exists. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-14)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[BE]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -14.45 | 35.35% | 4.71 | 1.2918 | 15.81% | 0.1141 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $21.10 was 164% above FCEL's recorded price of $7.99 (10 analysts)
- **[medium] `analyst_called_it`:** FCEL fell 23.7% over the 5 sessions to Dec 10. Jefferies cut its price target to $20 on Sep 8, 86 days before the move began. Of the 4 firms that published a price target on FCEL in the 90 days before the move, 2 had revised downward, 0 had revised upward and 2 left targets unchanged.
- **[medium] `price_sentiment_divergence`:** FCEL price down 4.8% with lower than average volume (4.00M vs 6.59M average, 0.6x), weak move that may not be sustainable
<!-- STAGE5_END -->
