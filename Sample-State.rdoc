{
  entities: {
    users: {
      1: { 
       id: 1,
       username: "Ozzie Jones", 
       photoIds: [1, 2],
       followerIds: [2, 3]     
      },
      2: {
       id: 1,
       username: "Ruby Anderson", 
       photoIds: [3, 4],
       followerIds: [1, 3]     
      }
    },
    photoLikes: {
      10: {
        likerId: 11,
        photoId: 1,
      },
      11: {
        likerId: 25,
        photoId: 1,
      },
      12: {
        likerId: 25,
        photoId: 3,
      },
    }
  },
    photoComments: {
      10: {
        authorId: 11,
        body: 1
      },
      11: {
        authorId: 11,
        body: 1
      },
      12: {
        authorId: 11,
        body: 1
      },
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    gramForm: [“Must include picture“],
  },
  session: { currentUserId: 25 }