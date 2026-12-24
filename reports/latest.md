# Buffett Value Quant 价值投资十派模拟盘

- Updated (UTC): 2026-12-24T01:12:32+00:00 | Runs: 10 | Inception: 2026-12-21T18:36:31.721284+00:00
- 18 strategies paper (long/short $5,000, options $2,000). Leader by return: **2 芒格 Munger 好公司合理价 $5,074.57**

| # | Strategy | Equity | P&L | Return | MaxDD | Fees paid | Gross | Cash | Positions | Trades this run |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 2 芒格 Munger 好公司合理价 | $5,074.57 | $+74.57 | +1.49% | -0.11% | $3.15 | 90% | $496.85 | BRK-B +22%, PG +22%, V +22%, MA +22% | 0 |
| 2 | 5 皮奥特罗斯基 Piotroski 质量筛选代理 | $5,064.84 | $+64.84 | +1.30% | -0.09% | $9.49 | 90% | $489.29 | BRK-B +18%, PG +18%, V +18%, MA +18%, HD +18% | 0 |
| 3 | 9 约翰·内夫 Neff 低估值成长代理 | $5,059.15 | $+59.15 | +1.18% | -0.07% | $3.15 | 90% | $496.85 | BRK-B +15%, KO +15%, AAPL +15%, PG +15%, V +15%, MA +15% | 0 |
| 4 | 6 邓普顿 Templeton 极度悲观买入 | $5,032.66 | $+32.66 | +0.65% | -0.06% | $6.59 | 85% | $714.34 | KO +10%, AAPL +11%, JNJ +30%, HD +34% | 3 |
| 5 | 1 巴菲特 Buffett 质量折价 | $5,032.02 | $+32.02 | +0.64% | -0.07% | $3.33 | 95% | $246.67 | SPY +24%, MSFT +24%, JNJ +24%, HD +24% | 0 |
| 6 | 8 施洛斯 Schloss 分散便宜货 | $5,029.43 | $+29.43 | +0.59% | -0.11% | $11.66 | 95% | $248.05 | SPY +32%, MSFT +32%, JNJ +32% | 0 |
| 7 | 4 格林布拉特 Greenblatt 神奇公式代理 | $5,029.32 | $+29.32 | +0.59% | -0.10% | $5.99 | 95% | $248.67 | SPY +24%, MSFT +24%, JNJ +24%, HD +24% | 0 |
| 8 | 10 德雷曼 Dreman 逆向投资 | $5,028.41 | $+28.41 | +0.57% | -0.07% | $9.40 | 70% | $1,505.80 | MSFT +35%, JNJ +35% | 0 |
| 9 | 15 期权卖Put价差 Short Put Spread $2,000 | $2,002.63 | $+2.63 | +0.13% | -0.04% | $0.89 | 0% | $2,017.64 | S0.40xput693, L0.40xput657 | 0 |
| 10 | 3 格雷厄姆 Graham 安全边际 | $5,000.00 | $+0.00 | +0.00% | 0.00% | $0.00 | 0% | $5,000.00 | cash | 0 |
| 11 | 7 卡拉曼 Klarman 现金为王 | $5,000.00 | $+0.00 | +0.00% | 0.00% | $0.00 | 0% | $5,000.00 | cash | 0 |
| 12 | 13 期权买Call趋势 Options Long Call $2,000 | $2,000.00 | $+0.00 | +0.00% | 0.00% | $0.00 | 0% | $2,000.00 | cash | 0 |
| 13 | 14 期权买Put做空方向 Options Long Put $2,000 | $2,000.00 | $+0.00 | +0.00% | 0.00% | $0.00 | 0% | $2,000.00 | cash | 0 |
| 14 | 18 期权买跨式 Long Straddle $2,000 | $1,997.73 | $-2.27 | -0.11% | -0.21% | $4.23 | 0% | $1,810.15 | L0.40xcall730, L0.40xput730 | 0 |
| 15 | 17 期权铁鹰卖方 Iron Condor $2,000 | $1,997.31 | $-2.69 | -0.13% | -0.14% | $1.88 | 0% | $2,040.26 | S0.40xput693, L0.40xput657, S0.40xcall766, L0.40xcall803 | 0 |
| 16 | 12 做空趋势多空 价值股 Short Trend L/S | $4,987.52 | $-12.48 | -0.25% | -0.25% | $3.15 | 90% | $3,196.84 | BRK-B +9%, SPY -9%, KO +9%, AAPL +9%, MSFT -9%, JNJ -9%, PG +9%, V +9%, MA +9%, HD +9% | 0 |
| 17 | 11 做空动量多空 价值股 Short Momentum L/S | $4,986.88 | $-13.12 | -0.26% | -0.26% | $3.15 | 90% | $4,996.83 | MSFT -15%, JNJ -15%, PG +15%, V +15%, MA +15%, HD -15% | 0 |
| 18 | 16 期权卖Call价差做空 Short Call Spread $2,000 | $1,994.67 | $-5.33 | -0.27% | -0.27% | $0.99 | 0% | $2,022.62 | S0.40xcall766, L0.40xcall803 | 0 |

Prices: BRK-B 585.4200, SPY 734.4400, KO 93.5900, AAPL 342.4300, MSFT 460.2100, JNJ 256.1700, PG 175.1300, V 440.7600, MA 673.3700, HD 331.4100

MaxDD = max drawdown from peak (incl. start); Fees paid = cumulative simulated costs; Gross = target gross exposure. Risk detail: python3 analytics.py. Pure paper simulation. No real orders, no API key. Shorts capped, 1%/yr borrow proxy; options are synthetic Black-Scholes (realized vol, fractional contracts, defined-risk short spreads only, no naked short options). Live shorting gate remains IBKR margin equity >= $2,000 + explicit authorization. Costs deducted. Price-based proxies of public ideas, not the named investors' formulas, no endorsement. Not investment advice.
