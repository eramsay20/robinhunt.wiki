This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

# GET Routes

## Portfolio Page 

### Symbol Search (Nav Bar)
A logged in user may search for a stock by symbol, name or ISIN
  - GET api/search/:query  | https://finnhub.io/docs/api/symbol-search

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;

### Cash Balance
A logged in user can see their tradeable cash balance stored in their portfolio table
  - GET api/portfolio

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;

### Open Trades
A logged in user can see their open trade positions and value
 - GET api/trades
   - ... 
   - MVP: show open positions (ticker, price, vol) ... OR
   - STRETCH: fetch pricing data for each trade symbol with an open position on Trade table(? stretch)
   - ...
   - then, reduce/aggregate trades with the same symbol for display of each unique position on frontend/redux
   - then, calculate total portfolio value by aggregating position value of each holding on frontend/redux
   - then, render portfolio value line chart (? STRETCH)

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;

 ### Watchlist (? STRETCH)
 A logged in user can easily navigate to the assets they follow in a watch list
   - GET api/watchlists/:watchlist_id
    
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;

 ### Market News (? STRETCH)
 A logged in user can view new market news towards the bottom of their portfolio page
   - GET api/news
   - grab from Finnhub | https://finnhub.io/docs/api/market-news

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;

## Asset/Stock Page

 ### Load page for a selected asset/stock
 A user can search for a ticker in the search bar, which will redirect to the ticker's page
  - GET api/stocks/:ticker 

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;

 ### Finnhub API Calls (3rd party financial data API)
 - grab historical data && subscribe to websocket for given ticker | https://finnhub.io/docs/api/websocket-trades
 - grab company summary data | https://finnhub.io/docs/api/company-profile2
 - grab company news (?) | https://finnhub.io/docs/api/company-news

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;


# POST Routes

### Add ticker to watchlist (? STRETCH)
  - POST api/watchlists/:watchlist_id/stocks/:ticker

### Add trade to portfolio (? STRETCH)
  - POST api/trades


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;


# DELETE Routes

### Delete watchlist (? STRETCH)
  - DELETE api/watchlists/:watchlist_id

### Remove ticker from watchlist (? STRETCH)
  - DELETE api/watchlists/:watchlist_id/stocks/:ticker
