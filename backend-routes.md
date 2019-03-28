Backend Routes
HTML

    GET / StaticPagesController#root

API Endpoints

users

    GET /api/users - returns all users
    GET /api/users/:id - returns a single user
    POST /api/users - sign up
    PATCH /api/users/:id - edits user info
    DELETE /api/usrs/:id - deletes account
    

session

    POST /api/session - log in
    DELETE /api/session - log out

runs

    GET /api/runs - returns all runs
    GET /api/runs/:id - returns a single run
    POST /api/runs - creates a new run
    PATCH /api/runs/:id - modifies a run
    DELETE /api/runs/:id - deletes a run

comments

    GET /api/users/:user/comments - returns all of a user's comments
    GET /api/runs/:run/comments - returns all of a run's comments
    POST /api/comments - posts a comment
    PATCH /api/comments - edits a comment
    DELETE /api/comments - deletes a comment

friends

    GET /api/friends/ - returns all friends
    GET /api/friends/:id - returns a single friend
    POST /api/friends - creates new friend request
    PATCH /api/friends/:id - changes a friend (necessary for accepting a friend request)
    DELETE /api/friends/:id - deletes friend

    
