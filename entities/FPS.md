---
ticker: FPS
name: "Forgent Power Solutions, Inc."
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: -40.6
quant_composite_score: 29.7
market_cap: 5397202786.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "NORMAL"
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
- gate/approved
- liquidity/normal
- action/veto_squeeze
- signal/squeeze_veto
wiki_state_hash: 94bbbe4a352f3524a5ee644c9a6101b1792ae728678ea4f563003e7b6cc7967f
---

# Forgent Power Solutions, Inc. (FPS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -40.60 / 29.70 |
| Market Cap | $5.40B (Sweet Spot $2B-$80B: Yes) |
| Price | 19.66 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | NORMAL / THIN_SHORT_WING |
| Bull / Bear Edge | 0.363 / 0.730 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.9433 / 1.6943 / 0.557 |
| Primary 0.45d Spread / OI / DTE | 11.76% / 339 / 48 |
| 25d Skew Norm / 5d Delta | 0.0949 / N/A |
| 25d Call Wing (Spread / OI) | 24.39% / 6217.0 |
| 25d Put Wing (Spread / OI) | 26.09% / 397.0 |

## Catalyst & Constituent ETFs

- Earnings: 2026-11-12 (days: -16, tag: CLEAN_WINDOW)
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
