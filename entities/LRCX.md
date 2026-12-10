---
ticker: LRCX
name: "Lam Research Corporation"
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 46.26
quant_composite_score: 73.13
market_cap: 245462101500.0
execution_sweet_spot: false
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "NORMAL"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -49.44
s5_sv_pct: 20.66
s5_dtc: 2.24
s5_pc_vol: 0.851
s5_em_5d_pct: 9.9
s5_div: 0.186
s5_wc_mat: 0.712
s5_updated: "2026-12-10"
tags:
- pillar/semi_subsystems
- etf/qtum
- etf/smh
- mcap/mega_corridor
- tier/neutral
- gate/approved
- liquidity/normal
- signal/filing_risk
- signal/skew_extreme
wiki_state_hash: 30f0346ab56a5b590b222d019d77983557c5e76f1d45b5fe96bdc0b9f7f52871
---

# Lam Research Corporation (LRCX)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 46.26 / 73.13 |
| Market Cap | $245.46B (Sweet Spot $2B-$80B: No) |
| Price | 196.50 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | NORMAL / THIN_SHORT_WING |
| Bull / Bear Edge | 0.625 / 0.199 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.7567 / 0.9102 / 0.831 |
| Primary 0.45d Spread / OI / DTE | 8.05% / 507 / 36 |
| 25d Skew Norm / 5d Delta | 0.0373 / -0.0448 |
| 25d Call Wing (Spread / OI) | 27.42% / 1809.0 |
| 25d Put Wing (Spread / OI) | 13.17% / 1475.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-27 (days: 48, tag: CLEAN_WINDOW)
- Constituent ETFs: SMH (3.69%), QTUM (0.86%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-28 / CALL |
| Triage / Kill Risk / Score Adj | PASS / 15% / +5.0 |
| 10-K Corpus / Degraded | 12000 chars / No |
| Primary Risk | No bull traps detected. Strong financials, no customer concentration data, no inventory stall, no dilution. |
| Tribunal Summary | Clean CALL setup. LRCX exhibits fortress balance sheet and strong fundamentals. No material red flags like dilution, churn, or inventory stalls. Standard semi cyclicality is the only headwind. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-10)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** [[ACMR]], [[AMAT]], [[KLAC]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -49.44 | 20.66% | 2.24 | 0.8508 | 9.9% | 0.1864 | 0.712 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $355.40 was 85% above LRCX's recorded price of $191.72 (30 analysts)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on LRCX surged to 53% of volume, well above its 20-day avg of 12%
- **[high] `short_volume_ratio_spike`:** Short selling pressure on LRCX surged to 57% of volume, well above its 20-day avg of 12%

### SEC Item 1A Risk Diff (10-Q 2026-10-22, mat=0.712)
- [MODIFIED] Lam Research Corporation 2027 Q1 10-Q 24
- [MODIFIED] We face significant competition from multiple competitors, and our competitors may be able to develop products or services comparable or superior to those we offer or may adapt more quickly to new tec

### Active Narratives
- Applied Materials Rallies Ahead of Fiscal Q4 Earnings as Chip Equipment Stocks Rebound *(sent=0.5454545454545454)*
- AI Spending Fears Trigger Broad Tech Selloff, Chip Stocks Plunge and Nasdaq Posts Worst Day Since June *(sent=-0.7090909090909091)*
<!-- STAGE5_END -->
