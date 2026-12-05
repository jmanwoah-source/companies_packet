---
ticker: FPS
name: "Forgent Power Solutions, Inc."
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: -9.19
quant_composite_score: 45.4
market_cap: 6012143490.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 10.95
s5_sv_pct: 46.01
s5_dtc: 1.38
s5_pc_vol: 1.238
s5_em_5d_pct: 11.55
s5_div: 0.238
s5_wc_mat: null
s5_updated: "2026-12-04"
tags:
- pillar/energy_materials
- etf/grid
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
wiki_state_hash: 2e54b935add42cebcd9691df87ac54448d327e6c2d05c1e334308df2c2f0d658
---

# Forgent Power Solutions, Inc. (FPS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -9.19 / 45.40 |
| Market Cap | $6.01B (Sweet Spot $2B-$80B: Yes) |
| Price | 21.90 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.587 / 0.665 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.8345 / 1.5235 / 0.548 |
| Primary 0.45d Spread / OI / DTE | 42.11% / 2 / 49 |
| 25d Skew Norm / 5d Delta | 0.0664 / -0.0285 |
| 25d Call Wing (Spread / OI) | 152.94% / 0.0 |
| 25d Put Wing (Spread / OI) | 49.06% / 0.0 |
| Risk Note |  | convexity_gate: spread 42.1%; OI 2 < 100 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: GRID (0.62%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-04T01:29Z / NONE |
| Triage / Kill Risk / Score Adj | N/A / 75% / N/A |
| 10-K Corpus / Degraded | 14000 chars / No |
| Primary Risk | The combination of 31.88% YoY share count dilution and a -100% QoQ deferred revenue delta signals a severe liquidity or accounting anomaly that undermines the sustainability of the reported 89% revenue growth. |
| Tribunal Summary | The long thesis relies on a narrative of AI-driven demand, but the financial signals reveal a company in distress. A 31.88% year-over-year increase in share count is a massive dilution event that erodes equity value, while the -100% quarter-over-quarter change in deferred revenue suggests a complete collapse in future revenue visibility or a significant accounting restatement. Although backlog grew 256%, the lack of evidence for inventory management combined with the extreme dilution and revenue recognition red flags creates a high probability of structural failure. The 'fortress' financial me |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-04)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[HUBB]], [[NVT]], [[VRT]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 10.95 | 46.01% | 1.38 | 1.2379 | 11.55% | 0.2377 | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $40.00 was 66% above FPS's $24.01 price on Dec 4 (13 analysts)
- **[medium] `short_volume_ratio_spike`:** Short selling pressure on FPS surged to 22% of volume, well above its 20-day avg of 14%
- **[medium] `short_interest_spike`:** Short interest in FPS rose 27% to 17.52M shares (9.2% of float, ~1.4 days to cover)
<!-- STAGE5_END -->
