```
{
  entities: {
    products: {
      1: {
        id: 1,
        name: 'Dog Toy',
        price: 29.99,
        body: 'Your dog will love it',
        category: 'Pets'
      },
      2: {
        id: 2,
        name: 'LED Lamp',
        price: 49.99,
        body: 'An update from a normal lamp',
        category: 'Household'
      },
    },
    users: {
      11: {
        id: 11,
        username: 'taylor',
        email: 'email@gmail.com'
      },
      25: {
        id: 25,
        username: 'swift',
        email: 'email@aol.com'
      }
    },
    reviews: {
        1: {
           id: 1,
           userId: 2,
           productId: 1,
           rating: 3,
           body: 'I love this product!'
        }
    },
    cartItems: {
        1: {
           id: 1,
           userId: 2,
           productId: 1
        }
    }
  },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: ['Incorrect username/password combination']
  },
  session: { currentUserId: 25 }
}