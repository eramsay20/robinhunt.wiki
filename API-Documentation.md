
This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## Render Asset/Stock Page

### Local API Calls
 - GET api/stocks/:ticker 

### Finnhub API calls (3rd party financial data API)
- grab historical data && subscribe to websocket for given ticker | https://finnhub.io/docs/api/websocket-trades
- grab company summary data | https://finnhub.io/docs/api/company-profile2
- grab company news (?) | https://finnhub.io/docs/api/company-news



&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;

## Render Home/Portfolio Page

### Grab cash balance from portfolio table to store in state
  - GET api/portfolio

### Grab open Trade positions from Trade table (reduce and aggregate for display on frontend)
  - GET api/trades
  - ... 
  - then, reduce/aggregate like symbols for display of each unique position on frontend/redux
  - then, calculate total portfolio value by aggregating position value of each holding on frontend/redux


## Symbol Search (Nav Bar)
- A logged in user may search for a stock by symbol, name or ISIN
  - GET api/search/:query  | https://finnhub.io/docs/api/symbol-search

### Portfolio
- A logged in user can see their portfolio value, cash balance, and view open holdings
  - GE
- A logged in user can see their cash balance 
  - GET api/search/:query 

