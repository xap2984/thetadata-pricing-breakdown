# ThetaData API pricing: what $40, $80 and $160 buy, the real first-year cost, and a lower-cost API that skips the Java Terminal (full plan table)

ThetaData charges **$40, $80 or $160 a month** for its three retail options plans, or **$32, $64 and $128 a month** if you pay for a year up front. Options Standard at $80 is where most backtesters land, because it is the first tier that includes trade prints and first-order Greeks, and its options history starts on 1 January 2016.

Three things the headline price doesn't tell you: an options subscription does not include index underlying prices, nothing is refundable, and the REST API only works through a Java program running on your own machine. Add the index plan you need for SPX and VIX and Standard costs **$1,248 in year one** rather than $768.

> **In a hurry?** ThetaData Options Standard runs $80/month, or $64/month billed annually. Market Data's Starter plan is **$12/month billed annually** ($30 month to month) with 10,000 API credits a day, 5 years of option history and 15-minute delayed OPRA quotes. Real-time option quotes start on its Trader plan at **$30/month billed annually** ($75 monthly), and there's a **30-day free trial with no credit card**.
> 👉 [Start the Market Data free trial and compare plans](https://www.marketdata.app/marketdata/aff/go/frvpsa)

## ThetaData's three options plans, line by line

| Plan | Monthly | Annual (per month) | What the tier adds | Options history from |
| --- | --- | --- | --- | --- |
| Value | $40 | $32 | 1-minute intervals only; no trade prints, no IV, no Greeks | 1 Jan 2020 per the docs; the pricing page rounds it to "4 years" |
| Standard | $80 | $64 | Tick data, trade prints, first-order Greeks, option chain snapshots | 1 Jan 2016 (a hands-on test pulled SPY and XSP end-of-day chains back to 4 Jan 2016) |
| Pro | $160 | $128 | Second- and third-order Greeks, Greeks computed on trades, every option trade streamed, last 7 days of flat files | 1 Jun 2012 per the docs; the pricing page says 12 years, another listing says 14 |

Annual billing takes 20% off, and paying quarterly takes 5% off. Switching to annual is the only discount mechanism on the retail side.

Concurrency is set per account at **2, 4 and 8 simultaneous requests** for Value, Standard and Pro. It applies to the whole account, so adding a second asset class gives you more data without giving you more throughput. That detail matters if you plan to run option and stock pulls in parallel.

History depth is the messiest part of ThetaData's documentation. The subscriptions page dates Value to 1 January 2020, Standard to 1 January 2016 and Pro to 1 June 2012; the pricing page converts those to "4, 8 and 12 years"; a third-party listing says 6, 10 and 14 years. Only the Standard date has independent confirmation. The same hands-on test that reached January 2016 was refused a 2013 options request with a message naming a higher tier, which lines up with Pro's June 2012 start.

## What the first year actually costs

The $80 number is the options feed alone. An options subscription does not carry index underlying prices, so anyone backtesting SPX or VIX options has to add the indices plan, and real-time SPX and VIX only appear on Index Standard.

| What you're buying | Monthly | Annual (per month) | Year one |
| --- | --- | --- | --- |
| Options Standard | $80 | $64 | $768 |
| Index Standard (needed for SPX/VIX underlyings) | $50 | $40 | $480 |
| Options + Index Standard | $130 | $104 | **$1,248** |
| Add Stocks Standard | +$80 | +$64 | **$2,016** |

Paying monthly for the same options-plus-index combination runs $1,560 a year. The annual discount is real, but it also means committing twelve months to a product with no refund path.

If you want real-time streaming you need Standard or Pro, so the cheapest configuration that does options plus indices in real time is $104 a month billed annually. Market Data's equivalent entry point is its Trader plan at $30/month billed annually, which includes real-time option quotes and unlimited history but is priced for a single user's API work rather than for tick-level market-wide streams.

## Market Data's plans in full

Market Data sells the same underlying idea, OPRA option chains with quotes, IV and Greeks, through a hosted REST API and a Google Sheets add-on, without a local process. Here is every plan on its pricing page.

| Plan | Core limits and features | Price | Billing | Sign up |
| --- | --- | --- | --- | --- |
| Free | 100 Sheets formulas/day, 100 API credits/day, 1 year history, 24-hour delayed stocks and options | $0 | Free | [ Open a free account](https://www.marketdata.app/marketdata/aff/go/frvpsa) |
| Starter | 10,000 formulas and 10,000 API credits/day, 5 years history, real-time stock quotes in Sheets, 15-minute delayed option quotes and chains | $12/mo | Annual (60% off); $30 month to month | [ Start Starter at $12/month](https://www.marketdata.app/marketdata/aff/go/frvpsa) |
| Trader | 100,000 formulas and 100,000 API credits/day, unlimited history, real-time option quotes and chains, real-time stock quotes in Sheets | $30/mo | Annual (60% off); $75 month to month | [ Start Trader at $30/month](https://www.marketdata.app/marketdata/aff/go/frvpsa) |
| Quant | WebSocket streaming plus REST, tick-level and historical data, commercial use and display license, no exchange licensing fees or per-user fees | $125/mo | Monthly list price | [ See the Quant plan](https://www.marketdata.app/marketdata/aff/go/frvpsa) |

Two footnotes to that table, both from the same pricing page. Prices are for non-professional users where exchange entitlements are involved, and real-time options require the Trader plan or above. A cached snapshot of the full US stock market or a complete option chain costs one credit, which makes the 10,000-credit Starter allowance go further than the per-request counting suggests.

There is one inconsistency worth knowing before you buy. The plan bullets advertise real-time stock data on Trader, while the feature table lists stock quotes via API as 15-minute delayed on both Starter and Trader, with real-time quotes available in Sheets for non-professional users. Real-time SmartMid stock prices are available on every plan, including Free, without exchange entitlements. If your strategy needs consolidated real-time stock quotes over the API rather than in a spreadsheet, confirm that detail with support before paying.

## Four things nobody mentions before you pay ThetaData

**You are running a server.** The REST API is not a hosted HTTPS endpoint. Requests go to a Java 21 program called the Theta Terminal on `127.0.0.1:25503`, which speaks a proprietary compressed protocol upstream. The same program serves the Excel add-in and the MCP server. The official Python library (`thetadata`, version 1.0.11, Python 3.12+) connects over gRPC and skips the Terminal entirely, which makes it the only client that behaves like a normal hosted API.

**The Terminal has real operational edges.** One session per account, so a second login boots the first. Changing your plan requires restarting the Terminal before the new entitlements appear. The default network bind is `0.0.0.0`, and a test found the process listening on IPv6 `::` even after the host was set to localhost. The local REST endpoints have no per-request password, which is fine on a laptop and not fine on a shared machine.

**Nothing is refundable and there is no paid trial.** Payments are non-refundable and not pro-rated, and cancellation has to happen before the next billing cycle. Intraday data, real-time snapshots and Greeks have no trial tier at all.

**History comes in chunks.** Requests spanning more than about a year fail with a "Too many days" error, future dates return HTTP 400, and permission failures return HTTP 403 with a text body even though the error docs describe HTTP 471. The API also can't tell you when your subscription expires; `/v3/terminal/subscriptions` returns tiers only. Plan on writing a chunking loop and keeping your renewal date in a calendar.

If the local-process requirement is the part you object to, that's the whole argument for a hosted endpoint.
👉 [Use Market Data's hosted REST API with no local Java process](https://www.marketdata.app/marketdata/aff/go/frvpsa)

## The Greeks are model output, and the model has limits

ThetaData computes Greeks on its servers rather than redistributing exchange-published values, which is normal for this price bracket and worth understanding before you build signals on them.

The default model is European Black-Scholes applied to American-style equity options. Dividends are ignored unless you pass a dividend yield, and the risk-free rate is SOFR. Deep in-the-money and out-of-the-money contracts return a rising `iv_error` field instead of a clean implied volatility solve, and Greeks are computed per request, so a Greeks call is slower than a quote call. Since 13 October 2026 there are also binomial Greeks aimed at American-style options, which fixes part of the early-exercise problem.

For end-of-day research on liquid near-the-money contracts, this rarely matters. For 0DTE work or deep wings, check `iv_error` before you trust the number.

Other coverage gaps that show up in the docs rather than the pricing page: NDX underlying history starts 11 May 2026, so earlier NDX option Greeks need an underlying price you supply. Extended-hours SPX, VIX, DJI and RUT option data has a gap from 2019 into 2022, which the vendor attributes to the source it bought that history from. RUT and DJX index history stops at 1 July 2024. There is no futures data, and the FAQ says the company is in talks with CME.

The free tier is end-of-day only: daily stock and option summaries from 1 June 2023, one day late, one concurrent request, no Greeks. The rate limit is written as 20 requests a minute in one place and 30 in another, and the documentation set disagrees with itself in a few other spots too.

## Who should buy ThetaData, and who shouldn't

Buy Pro at $160/month if you need tick-level OPRA history back to 2012, third-order Greeks, a stream of every option trade, and you're comfortable maintaining a Java process and a chunked download pipeline. That combination is genuinely hard to assemble at this price, and it's the reason the vendor shows up in algorithmic trading threads as a source for historical options bid/ask data.

Buy Standard at $80/month if 2016 onward is enough and you need trade prints plus first-order Greeks. Budget $1,248 for the first year once the index plan is included, and expect to add Stocks Standard if you also need equity data.

Skip ThetaData if you need a hosted endpoint with no local install, if you need futures, if you need a refund window to evaluate the product, or if your entire use case is pulling a few hundred chains a month. For that last group the credit-based pricing on Market Data's Starter plan ($12/month annually, 10,000 credits a day) is a fraction of the cost and covers 15-minute delayed chains with IV and Greeks.

The wider field, for context only: ORATS sells smoothed volatility surfaces with history back to 2007 at a higher entry price; Cboe DataShop prices OPRA history per file or dataset, which suits a one-off dump; Polygon.io offers hosted REST and WebSocket access with stocks and options split across its own tiers and real-time quotes usually reserved for the upper ones; Databento and IVolatility cover raw ticks and long-history IV respectively. None of them require a local Java process the way ThetaData's REST path does.

## FAQ

**What does ThetaData's free tier include?**
End-of-day stock and options summaries from 1 June 2023, delayed one day, with one concurrent request. No intraday data, no real-time snapshots, no Greeks, and no trial of those features.

**Is the $40 Value plan enough for backtesting?**
Only if 1-minute bars are enough. Value has no trade prints, no implied volatility and no Greeks, so any strategy that needs to know what a contract was bid at, or what delta was, needs Standard at $80.

**What's the difference between Standard and Pro?**
Standard adds trade data and first-order Greeks to Value. Pro adds second- and third-order Greeks, Greeks computed from trades rather than quotes, an unlimited trade stream, whole-market flat files for the last 7 days, and history from June 2012 instead of January 2016.

**Can I use a retail plan for a business or an app?**
No. Individual plans are licensed for personal investing, and showing the data to anyone else requires the commercial license. The commercial page lists options at **$1,600/month billed annually**; the same page's monthly-billing equivalent works out to roughly $2,000/month, which is how the two published figures reconcile. Stocks, indices and rates are $1,200, $400 and $200 a month billed annually.

**Is there a refund or a trial?**
No refunds, no pro-rated refunds, no paid trial. Cancel before the next billing cycle if you don't want to renew.

**Do I have to install Java?**
For the REST API, the Excel add-in and the MCP server, yes, Java 21 or newer. The Python library connects over gRPC without the Terminal.

**Does ThetaData have futures?**
No. US options, US stocks, indices and interest rates only.

## Picking one

Match the plan to the job. If your research needs tick-level options history before 2016, third-order Greeks or a full trade stream, ThetaData Pro at $160/month is the shortest path, and the annual price of $128/month is worth taking only once you've confirmed the entitlement ladder on a single month. If you need 2016-onward chains with trade prints and first-order Greeks, Standard plus the index plan is the realistic configuration at $1,248 for the year. If you want OPRA chains, IV and Greeks through a hosted API with a spreadsheet option and a trial you can walk away from, Market Data's Starter plan at $12/month billed annually covers 5 years of history and 10,000 daily credits.

Before you enter a card number anywhere, confirm two things in writing: whether the plan includes the index underlying prices your strategy reads, and what the renewal price is after any first-term discount. ThetaData's annual price is a straight 20% off with no teaser rate, which makes it easy to model. Market Data's annual discount is larger, so check the month-to-month price ($30 for Starter, $75 for Trader) against what you'd pay if you ever switch to monthly billing.

👉 [Check Market Data's current plans and start the 30-day free trial](https://www.marketdata.app/marketdata/aff/go/frvpsa)
