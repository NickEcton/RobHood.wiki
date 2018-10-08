# Sample State


```javascript
{
  entities: {
    portfolios: {
      15: {
        id: 15,
        user_id: 11
        order_Ids: [1,6,17]
      },
      6: {
        id: 6,
        user_id: 25
        order_Ids: [47,182,203]
      }
    },
    users: {
      11: {
        id: 11,
        username: "Elon_4_life",
        portfolioId: 17,
        watchlistId: 5
      },
      25: {
        id: 25,
        username: "day_trade_by_trade",
        portfolioId: 1,
        watchlistId: 10
      }
    },
    portfolioSnapshots: {
       72: {
         id: 72,
         portfolioId: 15
       }
    },
    watchLists: {
       17: {
          user_id: 11,
          asset_ids: [1,12,42]
       }
    },
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    orderForm: ["Order quantity cannot be 0"],
    insufficientFunds: ["You do not have enough capital to facilitate this transaction"]
  },
  session: { currentUserId: 25 }
}

```