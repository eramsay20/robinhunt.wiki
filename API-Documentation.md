This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

-------------- GET ROUTES --------------

# Render Home/Portfolio Page

## Symbol Search (Nav Bar)
A logged in user may search for a stock by symbol, name or ISIN
  - GET api/search/:query  | https://finnhub.io/docs/api/symbol-search

### Grab cash balance from Portfolio table to store in redux state
A logged in user can see their tradeable cash balance stored in their portfolio table
  - GET api/portfolio

### Grab open Trade positions from Trade table
A logged in user can see their open trade positions and value
  - GET api/trades
    - ... 
    - MVP: show open positions (ticker, price, vol) ... OR
    - STRETCH: fetch pricing data for each trade symbol with an open position on Trade table(? stretch)
    - ...
    - then, reduce/aggregate trades with the same symbol for display of each unique position on frontend/redux
    - then, calculate total portfolio value by aggregating position value of each holding on frontend/redux
    - then, render portfolio value line chart (? STRETCH)

### Grab watchlist tickers (? STRETCH)
  - GET api/watchlists/:watchlist_id
   
### Grab market news(? STRETCH)
  - GET api/news
    - grab from Finnhub | https://finnhub.io/docs/api/market-news

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;

# Render Asset/Stock Page
 - GET api/stocks/:ticker 

### Finnhub API calls (3rd party financial data API)
- grab historical data && subscribe to websocket for given ticker | https://finnhub.io/docs/api/websocket-trades
- grab company summary data | https://finnhub.io/docs/api/company-profile2
- grab company news (?) | https://finnhub.io/docs/api/company-news

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;

-------------- POST ROUTES --------------

### Add ticker to watchlist (? STRETCH)
  - POST api/watchlists/:watchlist_id/stocks/:ticker

### Add trade to portfolio (? STRETCH)
  - POST api/trades

-------------- DELETE ROUTES --------------

### Delete watchlist (? STRETCH)
  - DELETE api/watchlists/:watchlist_id

### Remove ticker from watchlist (? STRETCH)
  - DELETE api/watchlists/:watchlist_id/stocks/:ticker
