```Backend Routes
HTML
    • GET / StaticPagesController#root
API Endpoints
users
    • GET /api/users - returns the user information of displayed  and for the User Search feature
    • POST /api/users - sign up
session
    • POST /api/session - log in
    • DELETE /api/session - log out
studies
    • GET /api/studies - returns relevant studies (filtered by data/params)
    • GET /api/studies/:id - returns study
    • POST /api/studies - creates a study
    • PATCH /api/studies/:id - edit a study
    • DELETE /api/studies/:id - remove a study

comments
    • POST /api/studies/:study_id/comments - like a study
    • DELETE /api/studies/:study_id/comments - unlike a study

likes
    • POST /api/studies/:study_id/likes - like a study
    • DELETE /api/studies/:study_id/likes - unlike a study
```
