```javascript
{
  entities: {
    comments: {
      1: {
        id: 1,
        body: "this video is awesome!",
        authorId: 11,
        videoId: 7,
      },
      2: {
        id: 2,
        body: "thanks for making this great video",
        authorId: 25,
        videoId: 23,
      },
      3: {
        id: 3,
        body: "please like and share",
        authorId: 11,
        videoId: 99,
      }
    },
    users: {
      11: {
        id: 11,
        username: "demo_user",
        email: "demo_user@youcast.com",
        createdVideoIds: [1, 3],
        likedVideoIds: [2, 4, 6],
        commentedVideoIds: [23,33,45]        
      },
      25: {
        id: 25,
        username: "joe_deng",
        createdVideoIds: [2],
        email: "joe_deng@gmail.com",
        commentedVideoIds: [1,3,5]
      }
    },
    videos: {
       1: {
            id: 1,
            creatorId: 1,
            title: "How to make a YouTube clone",
            description: "Follow along to make a YouTube clone using react, redux, and rails",
            length: 60,
            viewCount: 500
        },
        2: {
            id: 2,
            creatorId: 3,
            title: "How to create flappy bird in Javascript",
            description: "Let's create an awesome game together using Javascript",
            length: 30,
            viewCount: 200
        },
    },
    likes: {
      10: {
        likerId: 11,
        videoId: 1,
      },
      11: {
        likerId: 25,
        videoId: 1,
      },
      12: {
        likerId: 25,
        videoId: 3,
      },
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    session: ["Incorrect username/password combination"],
    comment: ["comment body cannot be blank"],
  },
  session: { currentUserId: 25 }
}
```