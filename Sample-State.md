# Sample State

```js
{
  entities: {
    runs: {
      1: {
        id: 1,
        name: "My Run",
        route: "",
        user_id: 1,
      },
    },
    users: {
      1: {
        id: 1,
        username: "Running Man",
        email: "example@example.com"
        session_token: "12324m234hj2k23"
        runs: [1]
        comments: [1]
        friends: [1]
      },
    },
   comments: {
      1: {
        id: 1,
        body: "Nice route!",
        user: 1,
        run: 1
      },
    },
  },

  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
  },
  session: { currentUserId: 1 }
}
```