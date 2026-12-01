---
ticker: FPS
name: "Forgent Power Solutions, Inc."
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: -34.12
quant_composite_score: 32.94
market_cap: 5397202786.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 0.0
s5_sv_pct: 46.54
s5_dtc: 1.38
s5_pc_vol: 0.934
s5_em_5d_pct: 14.43
s5_div: 0.478
s5_wc_mat: null
s5_updated: "2026-11-29"
tags:
- pillar/energy_materials
- etf/grid
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
wiki_state_hash: f7939ec738add13c86e7bc9cd33b84431c3e8316f96a6330997cbca25a1694a0
---

# Forgent Power Solutions, Inc. (FPS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -34.12 / 32.94 |
| Market Cap | $5.40B (Sweet Spot $2B-$80B: Yes) |
| Price | 19.66 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.427 / 0.730 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.8816 / 1.6943 / 0.520 |
| Primary 0.45d Spread / OI / DTE | 18.18% / 340 / 46 |
| 25d Skew Norm / 5d Delta | 0.1453 / N/A |
| 25d Call Wing (Spread / OI) | 42.86% / 525.0 |
| 25d Put Wing (Spread / OI) | 15.38% / 397.0 |
| Risk Note |  | convexity_gate: spread 18.2% |

## Catalyst & Constituent ETFs

- Earnings: 2026-11-12 (days: -18, tag: CLEAN_WINDOW)
- Constituent ETFs: GRID (0.53%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-04T01:29Z / NONE |
| Triage / Kill Risk / Score Adj | N/A / 75% / N/A |
| 10-K Corpus / Degraded | 14000 chars / No |
| Primary Risk | The combination of 31.88% YoY share count dilution and a -100% QoQ deferred revenue delta signals a severe liquidity or accounting anomaly that undermines the sustainability of the reported 89% revenue growth. |
| Tribunal Summary | The long thesis relies on a narrative of AI-driven demand, but the financial signals reveal a company in distress. A 31.88% year-over-year increase in share count is a massive dilution event that erodes equity value, while the -100% quarter-over-quarter change in deferred revenue suggests a complete collapse in future revenue visibility or a significant accounting restatement. Although backlog grew 256%, the lack of evidence for inventory management combined with the extreme dilution and revenue recognition red flags creates a high probability of structural failure. The 'fortress' financial me |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-11-29)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[HUBB]], [[NVT]], [[VRT]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 0.0 | 46.54% | 1.38 | 0.9343 | 14.43% | 0.4783 | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $40.00 sits 103% above current price $19.66 for FPS (13 analysts)
- **[medium] `short_volume_ratio_spike`:** Short selling pressure on FPS surged to 24% of volume, well above its 20-day avg of 14%
- **[medium] `short_interest_spike`:** Short interest in FPS rose 27% to 17.52M shares (9.2% of float, ~1.4 days to cover)
<!-- STAGE5_END -->
