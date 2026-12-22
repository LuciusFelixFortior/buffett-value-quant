# Buffett Value Quant 价值投资十派模拟盘

- Updated (UTC): 2026-12-22T16:11:47+00:00 | Runs: 4 | Inception: 2026-12-21T18:36:31.721284+00:00
- 10 strategies x $5,000 paper. Leader: **2 芒格 Munger 好公司合理价 $5,051.50**

| # | Strategy | Equity | P&L | Return | MaxDD | Fees paid | Gross | Cash | Positions | Trades this run |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 2 芒格 Munger 好公司合理价 | $5,051.50 | $+51.50 | +1.03% | -0.06% | $3.15 | 90% | $496.85 | BRK-B +22%, PG +22%, V +22%, MA +22% | 0 |
| 2 | 5 皮奥特罗斯基 Piotroski 质量筛选代理 | $5,043.58 | $+43.58 | +0.87% | -0.06% | $5.67 | 90% | $495.74 | BRK-B +18%, KO +18%, PG +18%, V +18%, MA +18% | 0 |
| 3 | 9 约翰·内夫 Neff 低估值成长代理 | $5,038.54 | $+38.54 | +0.77% | -0.06% | $3.15 | 90% | $496.85 | BRK-B +15%, KO +15%, AAPL +15%, PG +15%, V +15%, MA +15% | 0 |
| 4 | 6 邓普顿 Templeton 极度悲观买入 | $5,010.43 | $+10.43 | +0.21% | -0.06% | $4.55 | 81% | $822.13 | KO +10%, AAPL +11%, JNJ +25%, HD +35% | 1 |
| 5 | 10 德雷曼 Dreman 逆向投资 | $5,007.66 | $+7.66 | +0.15% | -0.06% | $7.31 | 70% | $1,505.20 | MSFT +35%, JNJ +35% | 2 |
| 6 | 3 格雷厄姆 Graham 安全边际 | $5,000.00 | $+0.00 | +0.00% | 0.00% | $0.00 | 0% | $5,000.00 | cash | 0 |
| 7 | 7 卡拉曼 Klarman 现金为王 | $5,000.00 | $+0.00 | +0.00% | 0.00% | $0.00 | 0% | $5,000.00 | cash | 0 |
| 8 | 1 巴菲特 Buffett 质量折价 | $4,997.87 | $-2.13 | -0.04% | -0.07% | $3.33 | 95% | $246.67 | SPY +24%, MSFT +24%, JNJ +24%, HD +24% | 0 |
| 9 | 4 格林布拉特 Greenblatt 神奇公式代理 | $4,995.19 | $-4.81 | -0.10% | -0.10% | $5.99 | 95% | $248.67 | SPY +24%, MSFT +24%, JNJ +24%, HD +24% | 0 |
| 10 | 8 施洛斯 Schloss 分散便宜货 | $4,994.53 | $-5.47 | -0.11% | -0.11% | $6.65 | 95% | $248.32 | SPY +24%, MSFT +24%, JNJ +24%, HD +24% | 0 |

Prices: BRK-B 582.9190, SPY 726.8200, KO 93.2050, AAPL 341.4700, MSFT 457.3850, JNJ 255.6650, PG 174.5000, V 438.8800, MA 667.9800, HD 328.0750

MaxDD = max drawdown from peak (incl. $5,000 start); Fees paid = cumulative simulated costs; Gross = target gross exposure. Risk detail: python3 analytics.py. Pure paper simulation. No real orders, no leverage (FX 1x gross cap). Costs deducted. Price-based proxies of public ideas, not the named investors' formulas, no endorsement. Not investment advice.
