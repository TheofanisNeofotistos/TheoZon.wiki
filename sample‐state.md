``` JS
{
  entities: {
    Products: {
      1: {
        id: 1,
        itemInfo: "Sony PLaystation 5",
        price: $499.99,
      },
      2: {
        id: 2,
        itemInfo: "DarkSouls",
        price: $49.99,
      },
      3: {
        id: 3,
        itemInfo: "Sony Dualsense Controller",
        price: $79.99,
      }
    },
    users: {
      12: {
        id: 12,
        username: "blue_macaw"       
      },
      25: {
        id: 25,
        username: "gyroboy"
      }
    },
    productReview: {
        1: {
           id: 1, 
           userId: 2,
           itemId: 1
        }
    }
  },
  errors: {
    login: ["Incorrect username/password combination"],
  },
  session: { currentUserId: 2 }
}
```