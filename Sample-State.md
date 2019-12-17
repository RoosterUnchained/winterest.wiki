```{
  entities: {
    gameMoves: {
      1: {
        id: 1,
	   img-url: www.imgur.com/slav_defense,
        caption: "famous opening, the slav defense",
        posterId: 11,
      },
      2: {
        id: 2,
	   img-url: www.imgur.com/kings_gambit,
        caption: "famous opening, the kings gambit",
        posterId: 11,
      },
      3: {
        id: 3,
	   img-url: www.imgur.com/torre_attack,
        body: "famous opening, the torre attack",
        posterId: 11,
      }
    },
    users: {
      11: {
        id: 11,
        username: "dark_knight_killer",
        gameMoveIds: [1,2,3],        
      },
      25: {
        id: 25,
        username: "pawnage",
        authoredChirpIds: [2],
        imgUrl: "https://cdn.pixabay.com/photo/2015/10/01/16/43/toucan-967334_960_720.jpg"
      }
    },
    gameMoveLikes: {
      10: {
        likerId: 11,
        gameMoveId: 1,
      },
      11: {
        likerId: 25,
        gameMoveId: 1,
      },
      12: {
        likerId: 25,
        gameMoveId: 3,
      },
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    gameMoveForm: ["Game move img_url cannot be blank"],
  },
  session: { currentUserId: 25 }
}
```
