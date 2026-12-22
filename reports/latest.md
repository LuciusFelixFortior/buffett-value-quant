# Buffett Value Quant 价值投资十派模拟盘

- Updated (UTC): 2026-12-22T21:30:03+00:00 | Runs: 5 | Inception: 2026-12-21T18:36:31.721284+00:00
- 10 strategies x $5,000 paper. Leader: **2 芒格 Munger 好公司合理价 $5,053.14**

| # | Strategy | Equity | P&L | Return | MaxDD | Fees paid | Gross | Cash | Positions | Trades this run |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 2 芒格 Munger 好公司合理价 | $5,053.14 | $+53.14 | +1.06% | -0.06% | $3.15 | 90% | $496.85 | BRK-B +22%, PG +22%, V +22%, MA +22% | 0 |
| 2 | 5 皮奥特罗斯基 Piotroski 质量筛选代理 | $5,044.35 | $+44.35 | +0.89% | -0.06% | $6.94 | 90% | $491.11 | BRK-B +18%, PG +18%, V +18%, MA +18%, HD +18% | 2 |
| 3 | 9 约翰·内夫 Neff 低估值成长代理 | $5,040.39 | $+40.39 | +0.81% | -0.06% | $3.15 | 90% | $496.85 | BRK-B +15%, KO +15%, AAPL +15%, PG +15%, V +15%, MA +15% | 0 |
| 4 | 6 邓普顿 Templeton 极度悲观买入 | $5,017.17 | $+17.17 | +0.34% | -0.06% | $4.70 | 85% | $618.72 | KO +10%, AAPL +11%, JNJ +30%, HD +34% | 1 |
| 5 | 1 巴菲特 Buffett 质量折价 | $5,007.39 | $+7.39 | +0.15% | -0.07% | $3.33 | 95% | $246.67 | SPY +24%, MSFT +24%, JNJ +24%, HD +24% | 0 |
| 6 | 10 德雷曼 Dreman 逆向投资 | $5,004.99 | $+4.99 | +0.10% | -0.06% | $7.31 | 70% | $1,505.20 | MSFT +35%, JNJ +35% | 0 |
| 7 | 4 格林布拉特 Greenblatt 神奇公式代理 | $5,004.74 | $+4.74 | +0.09% | -0.10% | $5.99 | 95% | $248.67 | SPY +24%, MSFT +24%, JNJ +24%, HD +24% | 0 |
| 8 | 8 施洛斯 Schloss 分散便宜货 | $5,002.40 | $+2.40 | +0.05% | -0.11% | $8.33 | 95% | $248.03 | SPY +32%, MSFT +32%, JNJ +32% | 4 |
| 9 | 3 格雷厄姆 Graham 安全边际 | $5,000.00 | $+0.00 | +0.00% | 0.00% | $0.00 | 0% | $5,000.00 | cash | 0 |
| 10 | 7 卡拉曼 Klarman 现金为王 | $5,000.00 | $+0.00 | +0.00% | 0.00% | $0.00 | 0% | $5,000.00 | cash | 0 |

Prices: BRK-B 584.1700, SPY 728.5660, KO 93.2800, AAPL 341.5400, MSFT 458.9100, JNJ 254.4200, PG 173.9400, V 438.7200, MA 669.8800, HD 330.4400

MaxDD = max drawdown from peak (incl. $5,000 start); Fees paid = cumulative simulated costs; Gross = target gross exposure. Risk detail: python3 analytics.py. Pure paper simulation. No real orders, no leverage (FX 1x gross cap). Costs deducted. Price-based proxies of public ideas, not the named investors' formulas, no endorsement. Not investment advice.
