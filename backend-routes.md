# Backend Routes


## HTML
+ GET / StaticPagesController#root


## API Endpoints
### `users`
+ POST /api/users - sign up
### `session`
+ POST /api/session - log in
+ DELETE /api/session - log out
### `watchlists`
+ GET /api/watchlists/:id - returns watchlist
+ PATCH /api/watchlists/:id - edit a watchlist
+ DELETE /api/watchlists/asset_id - remove an asset
### `portfolios`
+ GET /api/portfolios/:id - returns portfolio
+ PATCH /api/portfolios/:id - edit a portfolio
### `orders`
+ POST /api/portfolios/:portfolio_id/orders - instantiates transaction
### `assets`
+ GET /api/assets - returns relevant assets (filtered by data/params)
+ GET /api/assets/:id - returns an asset