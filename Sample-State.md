```javascript
{
  entities: {
    posts: {
      1: {
        id: 1,
        title: "Dancing in the Woods"
        description: "A dark night and a dancing cat",
        location: "Alaska, USA",
        dateTaken: "August 10th, 2020"
        authorId: 11,
        imageUrl: "https://pictures.com/cats_dancing_in_woods.jpg"
      },
      2: {
        id: 1,
        title: "my grandchildren"
        description: "Back in 1942, I walked my sister to the local market to fetch some bread for our father, It was...",
        location: "",
        dateTaken: "",
        authorId: 22,
        imageUrl: "https://pictures.com/PIC12432523fs.jpg"
      },
      3: {
        id: 1,
        title: "A Study of Color and the Blackness within"
        description: "",
        dateTaken: "February 17th, 1993"
        authorId: 11,
        imageUrl: "https://pictures.com/Darknesswithin.jpg"
      }
    },
    users: {
      11: {
        id: 11,
        username: "photogurl22",
        city: "Anchorage",
        country: "USA",
        about: "I like to take photos of ghosts",
        imgUrl: "https://pictures.com/coolcats.jpg"       
      },
      22: {
        id: 22,
        username: "mrSnapz",
        city: "Phoenix",
        country: "USA",
        about: "They don't call me Mr. Snapz no more",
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
    postForm: ["Title cannot be blank"]
  },
  session: { currentUserId: 22 }
}
```