---
ticker: CRUS
name: "Cirrus Logic, Inc."
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: 72.48
quant_composite_score: 86.24
market_cap: 5584056579.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 0.0
s5_sv_pct: 68.34
s5_dtc: 4.8
s5_pc_vol: 0.34
s5_em_5d_pct: 5.5
s5_div: null
s5_wc_mat: null
s5_updated: "2026-12-10"
tags:
- pillar/nextgen_compute
- etf/qtum
- etf/xsd
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
wiki_state_hash: ef1ad97e0333261417932bbe65f40534a724a8478fd0f189602262a3e12e51b6
---

# Cirrus Logic, Inc. (CRUS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 72.48 / 86.24 |
| Market Cap | $5.58B (Sweet Spot $2B-$80B: Yes) |
| Price | 111.99 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.780 / 0.000 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.4365 / 0.4701 / 0.928 |
| Primary 0.45d Spread / OI / DTE | 50.51% / 65 / 36 |
| 25d Skew Norm / 5d Delta | 0.0094 / N/A |
| 25d Call Wing (Spread / OI) | 118.18% / 10.0 |
| 25d Put Wing (Spread / OI) | 66.67% / 5.0 |
| Risk Note |  | convexity_gate: spread 50.5%; OI 65 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-02 (days: 54, tag: CLEAN_WINDOW)
- Constituent ETFs: XSD (2.96%), QTUM (0.96%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-12-07 / CALL |
| Triage / Kill Risk / Score Adj | CAUTION / 43% / -5.0 |
| 10-K Corpus / Degraded | 14552 chars / No |
| Primary Risk | Margin compression risk: CFO admits gross margins will drop from recent highs due to 'severe component cost headwinds' and tight wafer pricing, contradicting bullish margin expansion thesis. |
| Tribunal Summary | Bull trap risk: Management acknowledges 'severe' margin pressure and wafer cost headwinds from RF providers. Gross margins expected to decline from 51-53% peak. While backlog is strong, margin compression threatens EPS growth for 30-60 DTE call holders. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-10)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[SWKS]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 0.0 | 68.34% | 4.8 | 0.34 | 5.5% | None | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $136.67 was 29% above CRUS's recorded price of $105.78 (3 analysts)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on CRUS surged to 632% of volume, well above its 20-day avg of 21%
- **[high] `short_volume_ratio_spike`:** Short selling pressure on CRUS surged to 254% of volume, well above its 20-day avg of 21%
<!-- STAGE5_END -->
