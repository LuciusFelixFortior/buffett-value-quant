# Buffett Value Quant 价值投资十派模拟盘

- Updated (UTC): 2026-12-23T15:34:03+00:00 | Runs: 8 | Inception: 2026-12-21T18:36:31.721284+00:00
- 18 strategies paper (long/short $5,000, options $2,000). Leader by return: **2 芒格 Munger 好公司合理价 $5,080.04**

| # | Strategy | Equity | P&L | Return | MaxDD | Fees paid | Gross | Cash | Positions | Trades this run |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 2 芒格 Munger 好公司合理价 | $5,080.04 | $+80.04 | +1.60% | -0.06% | $3.15 | 90% | $496.85 | BRK-B +22%, PG +22%, V +22%, MA +22% | 0 |
| 2 | 5 皮奥特罗斯基 Piotroski 质量筛选代理 | $5,068.39 | $+68.39 | +1.37% | -0.06% | $9.49 | 90% | $489.29 | BRK-B +18%, PG +18%, V +18%, MA +18%, HD +18% | 2 |
| 3 | 9 约翰·内夫 Neff 低估值成长代理 | $5,062.73 | $+62.73 | +1.25% | -0.06% | $3.15 | 90% | $496.85 | BRK-B +15%, KO +15%, AAPL +15%, PG +15%, V +15%, MA +15% | 0 |
| 4 | 6 邓普顿 Templeton 极度悲观买入 | $5,028.73 | $+28.73 | +0.57% | -0.06% | $5.06 | 79% | $1,143.91 | AAPL +13%, JNJ +31%, HD +35% | 0 |
| 5 | 1 巴菲特 Buffett 质量折价 | $5,010.90 | $+10.90 | +0.22% | -0.07% | $3.33 | 95% | $246.67 | SPY +24%, MSFT +24%, JNJ +24%, HD +24% | 0 |
| 6 | 10 德雷曼 Dreman 逆向投资 | $5,010.20 | $+10.20 | +0.20% | -0.07% | $9.40 | 70% | $1,505.80 | MSFT +35%, JNJ +35% | 2 |
| 7 | 4 格林布拉特 Greenblatt 神奇公式代理 | $5,008.21 | $+8.21 | +0.16% | -0.10% | $5.99 | 95% | $248.67 | SPY +24%, MSFT +24%, JNJ +24%, HD +24% | 0 |
| 8 | 8 施洛斯 Schloss 分散便宜货 | $5,002.60 | $+2.60 | +0.05% | -0.11% | $11.66 | 95% | $248.05 | SPY +32%, MSFT +32%, JNJ +32% | 4 |
| 9 | 3 格雷厄姆 Graham 安全边际 | $5,000.00 | $+0.00 | +0.00% | 0.00% | $0.00 | 0% | $5,000.00 | cash | 0 |
| 10 | 7 卡拉曼 Klarman 现金为王 | $5,000.00 | $+0.00 | +0.00% | 0.00% | $0.00 | 0% | $5,000.00 | cash | 0 |
| 11 | 13 期权买Call趋势 Options Long Call $2,000 | $2,000.00 | $+0.00 | +0.00% | 0.00% | $0.00 | 0% | $2,000.00 | cash | 0 |
| 12 | 14 期权买Put做空方向 Options Long Put $2,000 | $2,000.00 | $+0.00 | +0.00% | 0.00% | $0.00 | 0% | $2,000.00 | cash | 0 |
| 13 | 15 期权卖Put价差 Short Put Spread $2,000 | $1,999.11 | $-0.89 | -0.04% | -0.04% | $0.89 | 0% | $2,017.64 | S0.40xput693, L0.40xput657 | 2 |
| 14 | 16 期权卖Call价差做空 Short Call Spread $2,000 | $1,999.01 | $-0.99 | -0.05% | -0.05% | $0.99 | 0% | $2,022.62 | S0.40xcall766, L0.40xcall803 | 2 |
| 15 | 12 做空趋势多空 价值股 Short Trend L/S | $4,996.85 | $-3.15 | -0.06% | -0.06% | $3.15 | 90% | $3,196.85 | BRK-B +9%, SPY -9%, KO +9%, AAPL +9%, MSFT -9%, JNJ -9%, PG +9%, V +9%, MA +9%, HD +9% | 10 |
| 16 | 11 做空动量多空 价值股 Short Momentum L/S | $4,996.85 | $-3.15 | -0.06% | -0.06% | $3.15 | 90% | $4,996.85 | MSFT -15%, JNJ -15%, PG +15%, V +15%, MA +15%, HD -15% | 6 |
| 17 | 17 期权铁鹰卖方 Iron Condor $2,000 | $1,998.12 | $-1.88 | -0.09% | -0.09% | $1.88 | 0% | $2,040.26 | S0.40xput693, L0.40xput657, S0.40xcall766, L0.40xcall803 | 4 |
| 18 | 18 期权买跨式 Long Straddle $2,000 | $1,995.77 | $-4.23 | -0.21% | -0.21% | $4.23 | 0% | $1,810.15 | L0.40xcall730, L0.40xput730 | 2 |

Prices: BRK-B 587.0750, SPY 729.6710, KO 93.8000, AAPL 341.6300, MSFT 456.1050, JNJ 255.8150, PG 175.4300, V 440.8800, MA 673.3560, HD 331.1100

MaxDD = max drawdown from peak (incl. start); Fees paid = cumulative simulated costs; Gross = target gross exposure. Risk detail: python3 analytics.py. Pure paper simulation. No real orders, no API key. Shorts capped, 1%/yr borrow proxy; options are synthetic Black-Scholes (realized vol, fractional contracts, defined-risk short spreads only, no naked short options). Live shorting gate remains IBKR margin equity >= $2,000 + explicit authorization. Costs deducted. Price-based proxies of public ideas, not the named investors' formulas, no endorsement. Not investment advice.
