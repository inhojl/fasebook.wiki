# Sample State

```javascript
{
  entities: {
    users: {
      1: {
        id: 1,
        email: 'batman@gotham.com',
        firstName: 'Bruce',
        lastName: 'Wayne',
        birthdate: '12/9/1980',
        currentCity: 'Gotham',
        hometown: 'Gotham',
        relationshipStatusId: 1,
        genderId: 1,
        friendIds: [2]
      },
      2: {
        id: 2,
        email: 'superman@krypton.com',
        firstName: 'Clark',
        lastName: 'Kent,
        birthdate: '10/9/1500',
        currentCity: 'Earth',
        hometown: 'Krypton',
        relationshipStatusId: 2,
        genderId: 1,
        friendIds: [1]
      },
    },
    posts: {
      12: {
        id: 12,
        authorId: 1,
        wallId: 2,
        body: "Let's go Superman",
        likeCount: 104,
        commentIds: [3,4]
      },
      75: {
        id: 12,
        authorId: 2,
        wallId: 1,
        body: 'Nananananananana Batman',
        likeCount: 92,
        commentIds: [1]
      }
    },
    comments: {
      1: {
        id: 1,
        authorId: 1,
        postId: 12,
        body: 'I, Superman, am commenting on my own post',
        likeCount: 5,
        childIds: []
      },
      3: {
        id: 3,
        authorId: 1,
        postId: 12,
        body: 'I, Batman, am commenting on my own post',
        likeCount: 20,
        childIds: []
      },
      4: {
        id: 4,
        authorId: 2,
        postId: 75,
        body: 'Superman is commenting on batman's post',
        likeCount: 40,
        childIds: []
      }
    },
    relationshipStatuses: [
      {
        id: 1,
        label: 'Single',
      },
      {
        id: 2,
        label: 'In a relationship'
      },
      //...more relationship statuses (used to populate dropdown options)
    ],
    genders: [
      {
        id: 1,
        label: 'Male',
        parent_id: null
      },
      {
        id: 2,
        label: 'Female',
        parent_id: null
      },
      {
        id: 3,
        label: 'Custom',
        parent_id: null
      },
      {
        id: 4,
        label: 'Transgender',
        parent_id: 3
      }
      // ...more genders (used to populate dropdown options)
    ],  
  },
  ui: {
    loading: true/false,
  },
  errors: {
    session: {
      login: ["Invalid credentials"],
      logout: [],
      signup: []
    },
    postForm: ["Post body cannot be blank"],
  },
  session: {
    currentUserId: 2
  }
}
```


