```javascript
{
  entities: {
    posts: {
      1: {
        id: 1,
        title: "Dancing in the Woods"
        description: "A dark night and a dancing cat",
        authorId: 11,
        imageUrl: "https://pictures.com/cats_dancing_in_woods.jpg"
      },
      2: {
        id: 1,
        title: "my grandchildren"
        description: "Back in 1942, I walked my sister to the local market to fetch some bread for our father, It was...",
        authorId: 22,
        imageUrl: "https://pictures.com/PIC12432523fs.jpg"
      },
      3: {
        id: 1,
        title: "A Study of Color and the Blackness within"
        description: "Existence is suffering",
        authorId: 11,
        imageUrl: "https://pictures.com/Darknesswithin.jpg"
      }
    },
    users: {
      11: {
        id: 11,
        username: "photogurl22",
        imgUrl: "https://pictures.com/coolcats.jpg"       
      },
      22: {
        id: 22,
        username: "mrSnapz",
        imgUrl: "https://pictures.com/dogs.jpg"
      }
    },
    follows: {
        1: {
           id: 1, 
           userId: 22,
           followerId: 11
        }
    }
  },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    postForm: ["Title cannot be blank"],
  },
  session: { currentUserId: 22 }
}
```