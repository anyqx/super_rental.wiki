```js
{
  entities: {
    users: {
      11: {
        id: 11,
        email: "hello_world@gmail.com",       
      },
      25: {
        id: 25,
        email: "nicetry@gmail.com",
      }
    },
    properties: {
      20: {
        id: 20,
        title: "3b2b house in a nice neighborhood",
        bedroom: 3,
        bathroom: 2,
        sqft: 1500,
        address: 2021 happy lane,
        city: wonderland,
        state: california,
        zipcode: 12345,
        longitude: 22.1234,
        latitude: 22.1234,
        price: 100000,
        rent: 800,
        cap_rate: 0.08,
        annualized_return: 0.08,
        total_return: 46000,
        gross_yield: 0.12,
      },
    },
  favorites: {
    6: {
      id: 6,
      user_id: 10,
      property_id: 15,
    }
  }

  offers: {
    1: {
      id: 1,
      user_id: 19,
      property_id: 24,
      offer_price: 50000,
      down_payment: 20000,
      loan: 30000,
    }
  }
  },
  ui: {
    modal: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    OfferForm: ["price not be blank"],
  },
  session: { currentUserId: 25 }
}
```