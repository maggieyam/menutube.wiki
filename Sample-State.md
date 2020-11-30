```{
 entities: {
    posts: {
      1: {
        id: 1,
        link: "www.delicious.com",
        image: "http://delicious.com",
        authorId: 11,
        boardId:5,
        saved: false,
        
      },
      2: {
        id: 2,
        link: "www.abc.com",
        image: "http://abc.com",
        authorId: 25,
        boardId:15,
        saved: false,


      },
      3: {
        id: 3,
        link: "www.eataly.com",
        image: "http://eataly.com",
        authorId: 11,
        boardId:5,
        saved: true,
      }
    },

    boards: {
      1: {
         id: 1
         PostIds: [2, 3, 4]
         title: "Thanks giving"
         description: "This is a board for Thanks giving meal ideas"
         private: false
         startDate: null
         endDate: null
      }
    }

    users: {
      11: {
        id: 11,
        createdBoardIds: [1,23,14],
        createdPostIds: [2, 3, 4],
        email: "einstein@spaceX.com",      
      },
      25: {
        id: 25,
        email: "picasso@moma.com",
      }
    },
  },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: ["Incorrect email/password combination"],
    processForm: ["original link cannot be blank"],
  },
  session: { currentUserId: 25 }
}
