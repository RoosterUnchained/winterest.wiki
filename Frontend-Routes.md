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
        ◦ StudyIndex
            ▪ StudyIndexItem
    • /users/:userId
        ◦ ProfileComponent
        ◦ StudyIndex
            ▪ StudyIndexItem
    • /studies/new
        ◦ StudyForm
    • /studies/:studyId
        ◦ StudyShow
    • /studies/:studyId/edit
        ◦ StudyForm
```