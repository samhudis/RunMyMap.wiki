# Sample State

```js
{
  entities: {
    runs: {
      1: {
        id: 1,
        username: "My Run",
        user_id: 1,
      },
    },
    users: {
      1: {
        id: 1,
        username: "Running Man",
        session_token: "12324m234hj2k23"
      },
    }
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