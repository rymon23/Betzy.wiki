```{
  entities: {
    users: {
      8: {
        id: 8,
        username: "john_doe",
        authoredItemIds: [1],  
        authoredRatingIds: [10, 13]
      },
      23: {
        id: 23,
        username: "bob_dob",
        authoredItemIds: [2, 5],  
        authoredRatingIds: [9]
      }
    },
    items: {
      1: {
        id: 1,
        title: "awesome niche item",
        url: "https://photos/2019/09/23/12/awesome-niche-item-60_720.jpg",
        body: "item description",
        price: 999.09,
        author_Id: 8
      },
      2: {
        id: 2,
        title: "crazy art piece",
        url: "https://photos/2019/09/28/12/crazy-art-piece-00923-1080.jpg",
        body: "artwork description",
        price: 15.99,
        author_Id: 23
      },
      5: {
        id: 5,
        title: "crazily painted awesome niche item",
        url: "https://photos/2019/09/28/12/cpani-121223-1080.jpg",
        body: "thing's description",
        price: 9000.99,
        author_Id: 23
      }
    },
    ratings: {
      9: {
        id: 9
        user_id: 23,
        item_id: 1,
        stars: 3,
        body: "cool item. packaging not so great."
      },
      10: {
        id: 10
        user_id: 8,
        item_id: 2,
        stars: 2,
        body: "thought i would like it more"
      },
      13: {
        id: 13
        user_id: 8,
        item_id: 5,
        stars: 5,
        body: "i see you are a man of culture. a nice piece indeed"
      },
    }
  },
  ui: {
    loading_done: true/false
  },
  errors: {
    login: ["Invalid username/password combo"],
    ratingsForm: ["A rating must have a star value between 1 and 5"],
    itemsForm: ["Item must have a title, image, price and description"] / [Invalid title]
  }, 
  session: { currentUserId: 23}
}