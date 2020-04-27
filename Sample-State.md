```javascript
{
  entities: {
    comments: {
      1: {
        id: 1,
        body: "this video is awesome!",
        author_id: 11,
        video_id: 7,
      },
      2: {
        id: 2,
        body: "thanks for making this great video",
        author_id: 25,
        video_id: 23,
      },
      3: {
        id: 3,
        body: "please like and share",
        author_id: 11,
        video_id: 99,
      }
    },
    users: {
      11: {
        id: 11,
        username: "demo_user",
        email: "demo_user@youcast.com",
        createdVideoIds: [1, 3],
        likedVideoIds: [2, 4, 6]        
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
            creator_id: 1,
            title: "How to make a YouTube clone",
            description: "Follow along to make a YouTube clone using react, redux, and rails",
            length: 60
        },
        2: {
            id: 2,
            creator_id: 3,
            title: "How to create flappy bird in Javascript",
            description: "Let's create an awesome game together using Javascript",
            length: 30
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
    login: ["Incorrect username/password combination"],
    comment: ["comment body cannot be blank"],
  },
  session: { currentUserId: 25 }
}
```