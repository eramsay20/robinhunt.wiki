
This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## Render Asset/Stock Page

### Local API Calls
 - GET api/stocks/:ticker 

### Finnhub API calls (3rd party financial data API)
- grab partial historical chart data && subscribe to websocket for given ticker | https://finnhub.io/docs/api/websocket-trades
- grab company summary data | https://finnhub.io/docs/api/company-profile2
- grab company news (?) | https://finnhub.io/docs/api/company-news



&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;

### Symbol Search
- A logged in user may search for a stock by symbol, name or ISIN
  - GET api/search/:query  | https://finnhub.io/docs/api/symbol-search

