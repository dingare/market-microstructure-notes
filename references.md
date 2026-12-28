# Where the ideas came from

[Research map](README.md#research-map) · [Cost comparisons](costs.md)

My observations from manual trading suggested three questions. These papers and public projects helped shape the tests. The study by Snowberg and Wolfers provides additional background for Favorite. All strategy results in this portfolio come from our own historical simulations.

## Jump and the problem of two clocks

**[1]** G. Young (2026). [OpenMarket: A Synchronized Polymarket-Binance Dataset for High-Frequency Prediction-Market Research](https://arxiv.org/abs/2607.26245). See the [author's project and paper sources](https://github.com/gregyoung14/openmarket). The study reports an apparent lead on source timestamps and a null out-of-sample forecasting result. That distinction motivated two separate questions in [Jump](studies/jump.md). When did the quote change, and what price was still available to a buyer?

## Continuation and the next price change

**[2]** M. D. Gould and J. Bonart (2016). [Queue Imbalance as a One-Tick-Ahead Price Predictor in a Limit Order Book](https://arxiv.org/abs/1512.03492). This study of equities considers the direction of the next midpoint change. A correct prediction at that horizon can still leave too little movement to cover a round trip.

**[3]** R. Cont, A. Kukanov and S. Stoikov (2014). [The Price Impact of Order Book Events](https://arxiv.org/abs/1011.6402). The relationship between book events, depth and price changes suggested a competing explanation for apparent momentum. Activity can explain a move that has already occurred. [Continuation](studies/continuation.md) asks what happened afterward.

## Favorite and the cost of buying certainty

**[4]** Poly Tick Tape. [Polymarket BTC 5-Minute Backtest](https://github.com/polyticktape/polymarket-btc-5m-backtest). This public project compares favorites, momentum, apparent lag and reversals. It supplied concrete benchmarks to question. Its use of historical prints differs from replaying an order book. We did not pool its results with ours.

**[5]** Additional economic background. E. Snowberg and J. Wolfers (2010). [Explaining the Favorite-Long Shot Bias: Is It Risk-Love or Misperceptions?](https://doi.org/10.1086/655844) Journal of Political Economy, 118(4), 723-746. Their setting is horse racing. It supplies a possible reason for expensive long shots. The [Favorite study](studies/favorite.md) tests whether buyers of the other side earned enough to cover the price and fees in these Bitcoin markets.

## Market design and data

**[6]** M. Avellaneda and S. Stoikov (2008). [High-frequency trading in a limit order book](https://math.nyu.edu/inmemoriam/avellaneda/HighFrequencyTrading.pdf). This background reading helped frame the cost of providing liquidity and holding inventory. It supplies no performance evidence for these strategies.

**[7]** Kalshi [API documentation](https://docs.kalshi.com/welcome) and [order book updates](https://docs.kalshi.com/websockets/orderbook-updates). The Kalshi studies used exchange records and KACData archives. See the [replay and reconciliation checks](methods.md#reconstructing-the-order-book) and [Polymarket source credits](studies/polymarket.md#why-use-another-venue-for-the-next-phase).
