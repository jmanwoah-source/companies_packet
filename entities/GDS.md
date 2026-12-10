---
ticker: GDS
name: "GDS Holdings Limited"
pillar: AI_INFRA
tier: WATCHLIST
net_score: -87.42
quant_composite_score: 6.29
market_cap: 2431058888.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -9.54
s5_sv_pct: 51.35
s5_dtc: 3.03
s5_pc_vol: 3.376
s5_em_5d_pct: 12.78
s5_div: null
s5_wc_mat: null
s5_updated: "2026-12-10"
tags:
- pillar/ai_infra
- etf/dtcr
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/watchlist
- gate/note_low_liq
wiki_state_hash: 41afb8e3fefe895b69df0f357284cbf1e30a66f4e8337e781aa264f134be3a63
---

# GDS Holdings Limited (GDS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | WATCHLIST |
| Net Score / Quant Composite | -87.42 / 6.29 |
| Market Cap | $2.43B (Sweet Spot $2B-$80B: Yes) |
| Price | 12.63 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.081 / 1.229 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.9200 / 1.0335 / 0.890 |
| Primary 0.45d Spread / OI / DTE | 88.89% / 87 / 36 |
| 25d Skew Norm / 5d Delta | -0.1168 / N/A |
| 25d Call Wing (Spread / OI) | 160.00% / 139.0 |
| 25d Put Wing (Spread / OI) | 88.00% / 382.0 |
| Risk Note |  | convexity_gate: spread 88.9%; OI 87 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2026-11-25 (days: -15, tag: CLEAN_WINDOW)
- Constituent ETFs: DTCR (2.14%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-12-10 / PUT |
| Triage / Kill Risk / Score Adj | PASS / 10% / +5.0 |
| 10-K Corpus / Degraded | 10695 chars / No |
| Primary Risk | No fortress balance sheet (Z=0.45). No backlog inflection. High short interest confirms bearish consensus. No buyout floor. Distress thesis holds. |
| Tribunal Summary | GDS shows severe distress (Z=0.45) with no liquidity cushion. CapEx cut reflects caution, not strength. Customer concentration is severe (top 3). Short interest spike (102% vol) confirms bearish sentiment. No evidence of a rebound floor or hidden backlog inflection. PUT thesis remains valid. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-10)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[DLR]], [[EQIX]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -9.54 | 51.35% | 3.03 | 3.3761 | 12.78% | None | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $38.61 was 192% above GDS's recorded price of $13.18 (16 analysts)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on GDS surged to 102% of volume, well above its 20-day avg of 21%
- **[medium] `short_interest_spike`:** Short interest in GDS rose 32% to 19.22M shares (~3.0 days to cover)
<!-- STAGE5_END -->
