```
{
  entities: {
    posts: {
      10: {
        id: 10,
        userId: 1,
        postCaption: "Life's a Beach",
        likerIds: [2, 3]
      },
      11: {
        id: 11,
        userId: 2,
        postCaption: "Only a Sith deals in absolutes" 
        likerIds: []
      },
      12: {
        id: 12,
        userId: 3,
        postCaption: "" 
        likerIds: [1]
      }
    },
    users: {
      1: {
        id: 1,
        userName: "Death Star",
        fullName: Apocalypse III,
        email: "wentlikeBOOM@starwars.com",
        bio: ""
        postPostedIds: [10],
        likedIds: [12]
      },
      2: {
        id: 2,
        userName: "Darth_Vader66",
        fullName: "Anakin Skywalker",
        email: "raginginferno@starwars.com",
        bio: "I hate lava",
        postPostedIds: [11],
        likedIds: [10]
      },
      3: {
        id: 3,
        userName: "EmoKid21",
        fullName: "Kylo Ren"
        email: "kyloBen@starwars.com"
        bio: "Suicide if you eva try to let go..I'm sad and low.."
        postPostedIds: [12],
        likedIds: [10]
      }
    },
    comments: {
      1: {
        id: 1,
        userId: 1,
        body: "Blew me up once, shame on you; blew me up twice, shame on me; blow me up again, who
        keeps building a vulnerable spot in me?"
      },
      2: {
        id: 2,
        userId: 2,
        body: "Luke, I am yo father."
        
      },
      3: {
        id: 3,
        userId: 3,
        body: "AHHHHHHHHHHHHH!!!"
      }
    },
    stories: {
      1: {
        id: 1,
        userId: 1,
        videoUrl: "https://somevideourl.jpeg",
        fileSize: 66
      },
      2: {
        id: 2,
        userId: 2,
        videoUrl: "https://somevideourl.jpeg",
        fileSize: 43
      },
      3: {
        id: 3,
        userId: 3,
        videoUrl: "https://somevideourl.jpeg",
        fileSize: 12
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    commentForm: ["Comment body cannot be blank"],
  },
  session: { currentUserId: 3 }
}
```