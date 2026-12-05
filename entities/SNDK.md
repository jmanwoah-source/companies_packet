---
ticker: SNDK
name: "Sandisk Corporation"
pillar: AI_INFRA
tier: GOLDEN
net_score: 93.6
quant_composite_score: 96.8
market_cap: 116631754900.0
execution_sweet_spot: false
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "NORMAL"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 70.1
s5_sv_pct: 45.27
s5_dtc: 1.0
s5_pc_vol: 0.519
s5_em_5d_pct: 13.75
s5_div: 0.169
s5_wc_mat: null
s5_updated: "2026-12-04"
tags:
- pillar/ai_infra
- mcap/mega_corridor
- tier/golden
- gate/approved
- liquidity/normal
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
wiki_state_hash: 421d82e8a2c93dfe7c359a8733091c0c761e935ff380915dd0464d776ff60169
---

# Sandisk Corporation (SNDK)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | GOLDEN |
| Net Score / Quant Composite | 93.60 / 96.80 |
| Market Cap | $116.63B (Sweet Spot $2B-$80B: No) |
| Price | 102.46 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | NORMAL / THIN_SHORT_WING |
| Bull / Bear Edge | 1.449 / 0.000 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.9911 / 1.6836 / 0.589 |
| Primary 0.45d Spread / OI / DTE | 10.63% / 129 / 49 |
| 25d Skew Norm / 5d Delta | 0.0622 / -0.0213 |
| 25d Call Wing (Spread / OI) | 11.11% / 41.0 |
| 25d Put Wing (Spread / OI) | 16.06% / 6.0 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: None

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-12-05 / CALL |
| Triage / Kill Risk / Score Adj | PASS / 15% / +5.0 |
| 10-K Corpus / Degraded | 9330 chars / No |
| Primary Risk | Fortress balance sheet (Z=14.43), high margins (85.1%), strong FCF. No dilution or inventory stall. MFI 70.6 is overbought but not a kill signal. |
| Tribunal Summary | MFI 70.6 indicates overbought conditions, but fortress balance sheet and strong AI-driven demand narrative support the call thesis. Thin short wing is a risk, but fundamentals are pristine. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-04)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[STX]], [[WDC]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 70.1 | 45.27% | 1.0 | 0.5187 | 13.75% | 0.1686 | None |

### PRO Anomalies
- **[high] `analyst_called_it`:** SNDK rose 37.4% over the 5 sessions to Dec 3. Mizuho Securities raised its price target to $2050 on Oct 6, 50 days before the move began. Of the 3 firms that published a price target on SNDK in the 90 days before the move, 1 had revised upward, 0 had revised downward and 2 left targets unchanged.
- **[medium] `analyst_target_divergence`:** Analyst mean target $236.00 was 133% above SNDK's $101.12 price on Dec 4 (24 analysts)
- **[medium] `options_pc_ratio_extreme`:** SNDK put/call volume ratio fell to the 2nd percentile of its 1-year range (0.52): call activity is unusually dominant relative to this stock's own history.

### Active Narratives
- US Stock Futures Rise as Tech Extends Rebound; Tesla and SpaceX in Focus on Merger Report *(sent=0.8)*
- Sandisk Jumps 16% as Kioxia and Nvidia Test 1.1 Petabytes of Flash as AI Memory in One Rack *(sent=0.9411764705882352)*
<!-- STAGE5_END -->
