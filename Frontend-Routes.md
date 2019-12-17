```
Frontend Routes
Our components are organized as follows:
    • Root
        ◦ App
            ▪ NavBar
            ▪ (main component goes here)
            ▪ Footer
The following routes, defined in App, will render components between NavBar and Footer.
    • /
        ◦ Splash
    • /login
        ◦ SessionForm
    • /signup
        ◦ SessionForm
    • /feed
        ◦ MoveIndex
            ▪ MoveIndexItem
    • /users/:userId
        ◦ ProfileComponent
        ◦ MoveIndex
            ▪ MoveIndexItem
    • /studies/new
        ◦ MoveForm
    • /studies/:studyId
        ◦ MoveShow
    • /studies/:studyId/edit
        ◦ MoveForm
```