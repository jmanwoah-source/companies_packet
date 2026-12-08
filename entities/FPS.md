---
ticker: FPS
name: "Forgent Power Solutions, Inc."
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: -0.9
quant_composite_score: 49.55
market_cap: 6012143490.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -28.18
s5_sv_pct: 36.72
s5_dtc: 1.38
s5_pc_vol: 0.485
s5_em_5d_pct: 12.92
s5_div: 0.141
s5_wc_mat: null
s5_updated: "2026-12-08"
tags:
- pillar/energy_materials
- etf/grid
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/retail_crowded
- signal/sympathy_lag
wiki_state_hash: 98045f509e1b15dd98efa7122d89d5d30678b608ff195a9e02cdc5f200d0e2fa
---

# Forgent Power Solutions, Inc. (FPS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -0.90 / 49.55 |
| Market Cap | $6.01B (Sweet Spot $2B-$80B: Yes) |
| Price | 21.90 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.562 / 0.570 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.8715 / 1.3576 / 0.642 |
| Primary 0.45d Spread / OI / DTE | 24.24% / 489 / 38 |
| 25d Skew Norm / 5d Delta | 0.1365 / 0.0865 |
| 25d Call Wing (Spread / OI) | 28.57% / 3250.0 |
| 25d Put Wing (Spread / OI) | 24.39% / 392.0 |
| Risk Note |  | convexity_gate: spread 24.2% |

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
## Stage 5: Live Signal Telemetry (2026-12-08)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[HUBB]], [[NVT]], [[VRT]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -28.18 | 36.72% | 1.38 | 0.4855 | 12.92% | 0.1413 | None |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[HUBB]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $39.77 was 95% above FPS's recorded price of $20.33 (13 analysts)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on FPS surged to 109% of volume, well above its 20-day avg of 15%
- **[medium] `short_interest_spike`:** Short interest in FPS rose 27% to 17.52M shares (9.2% of float, ~1.4 days to cover)
<!-- STAGE5_END -->
