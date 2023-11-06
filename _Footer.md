{
  entities: {
    restaurants: {
      1: {
        id: 1,
        name: "Tri Dim Shanghai West",
        address: "467 Columbus Ave
 New York, NY 10024",
        phone: "123-456-7890",
        hours: 
        takeout: true,
        delivery: false,
        cuisine: Chinese,
      }
    },
    users: {
      1: {
        id: 11,
        username: "foodie1",
        imgUrl: null,
        reviews: [1, 2, 3, 4, 5]       
      }
    },
    reviews: {
        1: {
           id: 1, 
           reviewId: 1,
           userId: 2,
           restaurantId: 87,
           review: "It was so good!",
           rates: 5
        }
    }
  },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    chirpForm: ["Chirp body cannot be blank"],
  },
  session: { currentUserId: 25 }
}