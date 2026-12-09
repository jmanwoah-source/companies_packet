---
ticker: SIMO
name: "Silicon Motion Technology Corporation"
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 70.59
quant_composite_score: 85.29
market_cap: 5303083247.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 0.0
s5_sv_pct: 65.26
s5_dtc: 1.22
s5_pc_vol: 0.459
s5_em_5d_pct: 11.27
s5_div: 0.084
s5_wc_mat: null
s5_updated: "2026-12-09"
tags:
- pillar/semi_subsystems
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
wiki_state_hash: 7e9366e3cdb26d900f323e08b512b282c08ab2d90305c396528e257d9f68bdbd
---

# Silicon Motion Technology Corporation (SIMO)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 70.59 / 85.29 |
| Market Cap | $5.30B (Sweet Spot $2B-$80B: Yes) |
| Price | 158.04 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.841 / 0.094 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.7913 / 1.1665 / 0.678 |
| Primary 0.45d Spread / OI / DTE | 35.29% / 95 / 37 |
| 25d Skew Norm / 5d Delta | 0.1824 / N/A |
| 25d Call Wing (Spread / OI) | 105.38% / 176.0 |
| 25d Put Wing (Spread / OI) | 72.50% / 46.0 |
| Risk Note |  | convexity_gate: spread 35.3%; OI 95 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-02 (days: 55, tag: CLEAN_WINDOW)
- Constituent ETFs: None

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-12-07 / CALL |
| Triage / Kill Risk / Score Adj | FAIL / 60% / -8.0 |
| 10-K Corpus / Degraded | 5115 chars / No |
| Primary Risk | Transcript lacks all operational data (guidance/Q&A), rendering it useless for 30-60 DTE thesis validation. High analyst target divergence (+128%) creates severe valuation trap risk. |
| Tribunal Summary | Transcript is empty of substance (no Q&A/guidance). Bullish thesis relies on external analyst divergence (+128% target) rather than internal fundamentals. High risk of mean reversion if no catalyst emerges. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-09)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 0.0 | 65.26% | 1.22 | 0.4591 | 11.27% | 0.0843 | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $361.27 was 143% above SIMO's recorded price of $148.42 (11 analysts)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on SIMO surged to 209% of volume, well above its 20-day avg of 18%
- **[high] `short_volume_ratio_spike`:** Short selling pressure on SIMO surged to 168% of volume, well above its 20-day avg of 18%
<!-- STAGE5_END -->
