---
ticker: NTNX
name: "Nutanix, Inc."
pillar: AI_INFRA
tier: NEUTRAL
net_score: 73.01
quant_composite_score: 86.5
market_cap: 13705875480.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -14.45
s5_sv_pct: 67.31
s5_dtc: 3.62
s5_pc_vol: 1.428
s5_em_5d_pct: 5.57
s5_div: null
s5_wc_mat: 0.0
s5_updated: "2026-12-31"
tags:
- pillar/ai_infra
- etf/qtum
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/sympathy_lag
wiki_state_hash: d592e465253315535a260f7c0fadd66e272cfe5bdb0c269faa02e7d4d6be1248
---

# Nutanix, Inc. (NTNX)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 73.01 / 86.50 |
| Market Cap | $13.71B (Sweet Spot $2B-$80B: Yes) |
| Price | 50.28 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.865 / 0.076 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.4236 / 0.3752 / 1.129 |
| Primary 0.45d Spread / OI / DTE | 20.95% / 713 / 50 |
| 25d Skew Norm / 5d Delta | 0.0949 / N/A |
| 25d Call Wing (Spread / OI) | 95.24% / 89.0 |
| 25d Put Wing (Spread / OI) | 130.43% / 30.0 |
| Risk Note |  | convexity_gate: spread 21.0% |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-24 (days: 55, tag: CLEAN_WINDOW)
- Constituent ETFs: QTUM (1.17%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-28 / CALL |
| Triage / Kill Risk / Score Adj | PASS / 55% / -5.0 |
| 10-K Corpus / Degraded | 7599 chars / No |
| Primary Risk | CEO departure creates leadership vacuum risk; AltmanZ 1.83 indicates borderline solvency; thin liquidity amplifies execution risk for 30-60 DTE call. |
| Tribunal Summary | CEO departure is a major governance red flag coinciding with borderline AltmanZ (1.83). While MFI14 is oversold, the leadership transition introduces significant execution uncertainty for a short-dated call. Thin liquidity exacerbates slippage risk. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-31)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[NTAP]], [[P]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -14.45 | 67.31% | 3.62 | 1.4277 | 5.57% | None | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[NTAP]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $70.27 was 34% above NTNX's recorded price of $52.41 (15 analysts)
- **[medium] `price_sentiment_divergence`:** NTNX price up 4.4% with significantly lower volume (0 vs 3.18M average, 0.0x), weak move that may not be sustainable
- **[medium] `volume_drop_anomaly`:** NTNX shows unusual volume drop: 1.36M vs 3.20M average (0.4x normal), indicating decreased interest or consolidation phase

### Active Narratives
- Nutanix Shares Fall 15% as CEO Rajiv Ramaswami Plans Exit Alongside Fiscal Q1 Beat *(sent=-0.3333333333333333)*
<!-- STAGE5_END -->
