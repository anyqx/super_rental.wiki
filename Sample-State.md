```js
{
  entities: {
    properties: {
      1: {
        id: 1,
        body: "3b2b house in a nice neighborhoor",
        propertyId: 11,
      },
      2: {
        id: 2,
        body: "2b2b in metropolitan",
        propertyId: 25,
      },
    },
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
  offers: {
    1: {
      id: 1,
      price: 50000,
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