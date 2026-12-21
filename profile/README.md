# Relative Investing

![Relative intelligence for portfolio selection. Compare the market with your holdings across return, risk and diversification. In this example a fund beats the existing holding, trails the index and has a smaller drawdown than either.](https://raw.githubusercontent.com/RelativeInvesting/.github/main/profile/relative-intelligence.svg)

> “I would argue that one filter that’s useful in investing is the simple idea of opportunity cost.”
>
> — Charlie Munger, [Berkshire Hathaway annual meeting, 1997](https://buffett.cnbc.com/video/1997/05/05/afternoon-session---1997-berkshire-hathaway-annual-meeting.html)

## Investment decisions involve an opportunity cost

Opportunity cost is the value of the best available alternative an investor gives up when committing capital. Which alternative is most attractive depends on the investor’s objectives, time horizon, need for liquidity and willingness to bear risk.

Relative Investing applies this principle to portfolio selection. We study three questions together. What other investments could serve the same purpose? What risks accompany their expected returns? How would each choice change the portfolio as a whole?

## The choice of benchmark determines what a comparison can tell us

A broad market index measures how an investment performed relative to the market. A group of funds with similar mandates helps assess how it performed among its peers. For an investor considering a switch, the existing holding provides a measure of what keeping the portfolio unchanged would have delivered.

Each comparison answers a different question. A fund can outperform its peers, trail the market and still improve on the holding it replaced.

## Researching investments in isolation can reinforce selection bias

The first source of bias is the choice of investments to study. In a [study of trading records](https://academic.oup.com/rfs/article-abstract/21/2/785/1607197), Brad Barber and Terrance Odean found that individual investors were net buyers of stocks that attracted attention through news coverage, unusually high trading volume or extreme one-day returns.

Research tools can reinforce this tendency when they make it easy to examine a familiar security in depth but difficult to compare a broad set of alternatives. A recent gain may both draw an investor’s attention to a fund and become the principal argument for buying it. Defining the selection criteria in advance gives less familiar investments a chance to qualify on the same terms.

## Historical returns must be evaluated alongside risk

Two investments with the same annualized return can differ substantially in the size of their losses and the time required to recover. Comparing volatility, peak-to-trough declines and recovery periods helps establish how much risk accompanied each return. Comparing several starting dates helps reveal whether an apparent advantage depended on a single favorable period.

The distinction between expected and realized returns matters. The investment that subsequently earned the most may have carried risks that were inconsistent with the investor’s objectives when the decision was made.

## Diversification depends on how holdings behave together

A holding’s contribution to portfolio risk depends on its weight, its volatility and how its returns move in relation to the other holdings. Two funds with different names may own many of the same companies. Conversely, an asset with a lower historical return may have reduced portfolio losses during periods of market stress.

### Example — Measuring concentration across two funds

Suppose a broad market fund has 30% of its assets in technology stocks and a technology fund has 100%. An investor moves 20% of a portfolio previously invested entirely in the broad market fund into the technology fund.

| Holding | Portfolio weight | Share invested in technology | Contribution to technology exposure |
| --- | ---: | ---: | ---: |
| Broad market fund | 80% | 30% | 24% |
| Technology fund | 20% | 100% | 20% |
| **Portfolio** | **100%** | | **44%** |

The number of funds doubled while technology exposure rose from 30% to 44%. The allocation decision is whether the expected benefit of that additional 14 percentage points of sector exposure justifies the concentration risk. Comparing the two funds’ past returns alone cannot answer that question.

## A quantitative framework for portfolio selection

The starting point for portfolio selection is the investor’s objective. An investor seeking to limit losses during market declines may reasonably choose a different allocation from one seeking to maximize long-term growth. The objective determines which comparisons matter and how to interpret them.

1. **Define the alternatives.** Specify the investment horizon, liquidity needs and acceptable level of risk. Identify the portfolios that meet those requirements, including the current allocation when it qualifies.
2. **Estimate the change in return.** Compare each proposed portfolio with the current one over the same dates, including reinvested income and accounting for costs. State the assumptions behind any estimate of future returns separately.
3. **Measure the change in risk.** Compare portfolio volatility, maximum drawdown and recovery time. Examine how the proposed weights change exposure to individual companies, sectors and common sources of risk.
4. **Test the sensitivity of the decision.** Repeat the comparison across different starting dates and market conditions. Estimate how much expected returns or trading costs would have to change to reverse the preference between portfolios.

In the example above, shifting 20% of the portfolio into the technology fund gives the investor one-fifth of the difference between the two funds’ returns over a single period. If the technology fund outperforms by five percentage points, the portfolio gains one percentage point relative to the original allocation before trading costs. If it trails by the same margin, the portfolio gives up one point.

The increase in technology exposure is known at the time of the decision. The return earned in exchange is uncertain. Relative Investing aims to make that trade-off explicit so investors can judge whether the potential reward warrants the additional risk.

## Research in practice

[**Awesome Quant Investing**](https://github.com/RelativeInvesting/awesome-quant-investing) brings together tools, books and courses organized around questions investors can investigate.

- [How much do two ETFs overlap?](https://github.com/RelativeInvesting/awesome-quant-investing#etf-holdings-and-costs)
- [How does rebalancing change a portfolio’s return?](https://github.com/RelativeInvesting/awesome-quant-investing/blob/main/free-portfolio-backtesting-tools.md)
- [Which economic figures were available at the time?](https://github.com/RelativeInvesting/awesome-quant-investing#economic-history)

## Who builds this

[Ashish Gupta](https://github.com/ashishgup) maintains Relative Investing and builds two tools included in the directory. [Better Than SPY](https://betterthanspy.com/app) finds stocks and ETFs that outperformed an existing holding. [EasyCompare](https://easycompare.io/) compares returns, risk and correlations across groups of investments.

[Suggest a resource or challenge a listing](https://github.com/RelativeInvesting/awesome-quant-investing/blob/main/CONTRIBUTING.md). A specific example that changes a conclusion is especially welcome.
