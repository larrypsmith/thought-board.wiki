Our components are organized thusly:
* `Root`
    * `App`
        * `NavBar`
        * (main component)

The following routes, defined in `App`, will render components beneath `NavBar`.
* `/`
    * `Splash page`
* `/login`
    * `SessionForm`
* `/signup`
    * `SessionForm`
* `/users/:userId`
    * `ProfilePage`
* `/boards/new`
    * `NewBoardForm`
* `/decks/:boardId/show`
    * `BoardShow`
