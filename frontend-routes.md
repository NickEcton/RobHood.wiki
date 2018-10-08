# Frontend Routes
Our components are organized as follows:

+ Root
   + App
      + NavBar
      + (main component goes here)
      + Footer


The following routes, defined in App, will render components between NavBar and Footer.

+ /
   + main
+ /login
   + SessionForm
+ /signup
   + SessionForm
+ /assets/:assetId
   + AssetShow
+ /users/:userId
   + ProfileComponent
   + PortfolioComponent
      + PortfolioIndex
+ /orders/new
   + OrderForm
+ /portfolios/:portfolioId
   + portfolioShow