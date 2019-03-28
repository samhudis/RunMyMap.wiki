##Frontend Routes
Our components are organized as follows:
+ `Root`
  + `App`
    + (main component goes here)
    + `Footer`

The following routes, defined in `App`, will render components between `NavBar` and `Footer`.

+ `/`
  + `Splash`
+ `/login`
  + `SessionForm`
+ `/signup`
  + `SessionForm`
+ `/runs`
  + `RunIndex`
    + `RunIndexItem`
+ `/users/:userId
  + ProfileComponent
+ `/runs/new
  + RunForm
+ `/runs/:runId
  + RunShow
+ /runs/:runId/edit
  + RunForm