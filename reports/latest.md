# Buffett Value Quant 价值投资十派模拟盘

- Updated (UTC): 2026-12-30T17:28:44+00:00 | Runs: 36 | Inception: 2026-12-21T18:36:31.721284+00:00
- 18 strategies paper (long/short $5,000, options $2,000). Leader by return: **2 芒格 Munger 好公司合理价 $5,101.10**

| # | Strategy | Equity | P&L | Return | MaxDD | Fees paid | Gross | Cash | Positions | Trades this run |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 2 芒格 Munger 好公司合理价 | $5,101.10 | $+101.10 | +2.02% | -0.49% | $3.15 | 90% | $496.85 | BRK-B +22%, PG +22%, V +22%, MA +22% | 0 |
| 2 | 9 约翰·内夫 Neff 低估值成长代理 | $5,076.27 | $+76.27 | +1.53% | -0.55% | $3.15 | 90% | $496.85 | BRK-B +15%, KO +15%, AAPL +15%, PG +15%, V +15%, MA +15% | 0 |
| 3 | 5 皮奥特罗斯基 Piotroski 质量筛选代理 | $5,070.48 | $+70.48 | +1.41% | -0.75% | $10.76 | 90% | $474.17 | BRK-B +18%, KO +18%, PG +18%, V +18%, MA +18% | 2 |
| 4 | 10 德雷曼 Dreman 逆向投资 | $5,061.12 | $+61.12 | +1.22% | -0.27% | $14.38 | 70% | $1,520.53 | JNJ +35%, HD +35% | 2 |
| 5 | 8 施洛斯 Schloss 分散便宜货 | $5,045.66 | $+45.66 | +0.91% | -0.56% | $13.34 | 95% | $250.69 | SPY +24%, MSFT +24%, JNJ +24%, HD +24% | 4 |
| 6 | 17 期权铁鹰卖方 Iron Condor $2,000 | $2,011.12 | $+11.12 | +0.56% | -0.25% | $1.88 | 0% | $2,040.26 | S0.40xput693, L0.40xput657, S0.40xcall766, L0.40xcall803 | 0 |
| 7 | 1 巴菲特 Buffett 质量折价 | $5,026.66 | $+26.66 | +0.53% | -0.84% | $3.33 | 95% | $246.67 | SPY +24%, MSFT +24%, JNJ +24%, HD +24% | 0 |
| 8 | 4 格林布拉特 Greenblatt 神奇公式代理 | $5,022.62 | $+22.62 | +0.45% | -0.86% | $7.33 | 95% | $249.86 | SPY +19%, AAPL +19%, MSFT +19%, JNJ +19%, HD +19% | 5 |
| 9 | 15 期权卖Put价差 Short Put Spread $2,000 | $2,006.53 | $+6.53 | +0.33% | -0.13% | $0.89 | 0% | $2,017.64 | S0.40xput693, L0.40xput657 | 0 |
| 10 | 6 邓普顿 Templeton 极度悲观买入 | $5,013.45 | $+13.45 | +0.27% | -0.88% | $12.10 | 85% | $694.85 | KO +16%, AAPL +15%, JNJ +19%, HD +35% | 2 |
| 11 | 16 期权卖Call价差做空 Short Call Spread $2,000 | $2,004.60 | $+4.60 | +0.23% | -0.56% | $0.99 | 0% | $2,022.62 | S0.40xcall766, L0.40xcall803 | 0 |
| 12 | 11 做空动量多空 价值股 Short Momentum L/S | $5,003.48 | $+3.48 | +0.07% | -0.26% | $5.25 | 90% | $4,995.64 | BRK-B +15%, MSFT -15%, JNJ -15%, V +15%, MA +15%, HD -15% | 0 |
| 13 | 3 格雷厄姆 Graham 安全边际 | $5,000.00 | $+0.00 | +0.00% | 0.00% | $0.00 | 0% | $5,000.00 | cash | 0 |
| 14 | 7 卡拉曼 Klarman 现金为王 | $5,000.00 | $+0.00 | +0.00% | 0.00% | $0.00 | 0% | $5,000.00 | cash | 0 |
| 15 | 14 期权买Put做空方向 Options Long Put $2,000 | $1,998.08 | $-1.92 | -0.10% | -0.10% | $1.92 | 0% | $1,914.92 | L0.40xput732 | 1 |
| 16 | 12 做空趋势多空 价值股 Short Trend L/S | $4,993.49 | $-6.51 | -0.13% | -0.26% | $4.10 | 81% | $4,548.10 | BRK-B +9%, SPY -9%, AAPL -9%, MSFT -9%, JNJ -9%, PG +9%, V +9%, MA +9%, HD +9% | 1 |
| 17 | 13 期权买Call趋势 Options Long Call $2,000 | $1,970.30 | $-29.70 | -1.49% | -1.52% | $8.38 | 0% | $1,970.30 | cash | 0 |
| 18 | 18 期权买跨式 Long Straddle $2,000 | $1,967.88 | $-32.12 | -1.61% | -1.75% | $4.23 | 0% | $1,810.15 | L0.40xcall730, L0.40xput730 | 0 |

Prices: BRK-B 591.5700, SPY 731.6400, KO 94.1750, AAPL 340.0200, MSFT 463.0950, JNJ 258.4250, PG 174.0200, V 445.0900, MA 679.4900, HD 326.2200

MaxDD = max drawdown from peak (incl. start); Fees paid = cumulative simulated costs; Gross = target gross exposure. Risk detail: python3 analytics.py. Pure paper simulation. No real orders, no API key. Shorts capped, 1%/yr borrow proxy; options are synthetic Black-Scholes (realized vol, fractional contracts, defined-risk short spreads only, no naked short options). Live shorting gate remains IBKR margin equity >= $2,000 + explicit authorization. Costs deducted. Price-based proxies of public ideas, not the named investors' formulas, no endorsement. Not investment advice.
