```js

{
  entities: {
    users: {
      1: {
        id: 1,
        email: "stark@westeros.com",
        created_at: 01/12/18,
        updated_at: 03/23/19
      },
      2: {
        id: 2,
        email: "lannister@westeros.com",
        created_at: 01/12/18,
        updated_at: 03/23/19
      },
      3:  {
        id: 3,
        email: "baratheon@westeros.com",
        created_at: 01/12/18,
        updated_at: 03/23/19
      },
    },
    reviews: {
      11: {
        id: 11,
        author_id: 1,
        body: "The things we do for love.",
        rating: 4/5 crowns,
        created_at: 05/24/18       
      },
      53: {
        id: 53,
        author_id: 23,
        body: "A man likes the food",
        rating: 2/5 crowns,
        created_at: 08/11/18       
      },
    },
    followers: {
      10: {
        follower_id: 1,
        followed_id: 21
      },
      11: {
        follower_id: 3,
        followed_id: 4
      },
      12: {
        follower_id: 3,
        followed_id: 21
      },
    }
     businesses: {
      15: {
        id: 15,
        name: "Jon Snow's Pizzaria",
        location_id: 2    
      },
      36: {
        id: 36,
        name: "Daenary's Dragonfruit shop",
        location_id: 6    
      },
      2: {
        id: 2,
        name: "Baratheon Boba",
        location_id: 4    
      },
    },
    locations: {
      7: {
        id: 7,
        name: "Winterfell" 
      },
      1: {
        id: 1,
        name: "King's Landing"   
      },
      2: {
        id: 2,
        name: "Casterly Rock"   
      },
    },
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    reviewForm: ["body cannot be blank"],
  },
  session: { currentUserId: 29 }
}