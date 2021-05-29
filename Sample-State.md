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
        commentIds: [3,4]
      },
      75: {
        id: 12,
        authorId: 2,
        wallId: 1,
        body: 'Nananananananana Batman',
        commentIds: [1]
      }
    },
    comments: {
      3: {
        id: 3,
        authorId: 1,
        postId: 12,
        body: 'I'm commenting on my own post',
        childIds: []
      },
      4: {
        id: 3,
        authorId: 2,
        postId: 12,
        body: 'Superman is commenting on batman's post',
        childIds: []
      },
      3: {
        id: 3,
        authorId: 1,
        postId: 12,
        body: 'I'm commenting on my own post',
        childIds: []
      },
    },
    likes: {

    },
    relationshipStatuses: {

    },
    genders: {

    },  
  }
}
```


