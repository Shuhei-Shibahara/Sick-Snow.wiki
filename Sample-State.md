# Sample State

```js

{
  entities: {

    users: {
      1: {
        id: 1,
        email: "wipeout@mail.com",
      },
      2: {
        id: 2,
        username: "pipped@mail,com",
      }
    },

    products: {
      1: {
        id: 1,
        name: "Mens Atkins Snowboard Jacket",
        price: 50,
        description: "Insulated all mountain snowboarding jacket",
      },
      2: {
        id: 2,
        name: "Womens Atkins Snowboard Pants",
        price: 80,
        description: "Insulated all mountain snowboarding pants",
      },
    },

    cart_items: {
        1: {
           id: 1, 
           userId: 1,
           productId: 2,
           quantity: 4,
        },
        2: {
           id: 2, 
           userId: 1,
           productId: 16,
           quantity: 2,
        }
    }
  },
    reviews: {
        1: {
           id: 1, 
           body: "Comfortable and got many compliments on the mountain",
           userId: 3,
           productId: 14,
           rating: 5,
        },
        2: {
           id: 2, 
           body: "Size was a little bigger than expected"
           userId: 14,
           productId: 7,
           rating: 4,
        }
    }
  },
    favorites: {
        1: {
           id: 1, 
           userId: 1,
           productId: 15,
        },
    }
  },

  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    reviews: ["The ratings cannot be blank"]
  },
  session: { currentUserId: 1 }
}

```