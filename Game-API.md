# Game API
The Game API is how people design new games to be run on RPI Games. This will be a guide explaining how to implement a game and what parts of the API do. 

The API is broken up into to multiple parts:

* [Player](https://github.com/RPIGames/RPIGames/wiki/Game-API#player) Class: Which handles the updating of individual players like updating what chatroom that they have. Stopping and starting of Timers is also through Players  _(temp move to own class)_

* [Button](https://github.com/RPIGames/RPIGames/wiki/Game-API#button) Class: Which handle the buttons the game should not change how button works just create button Objects

* [Scoreboard](https://github.com/RPIGames/RPIGames/wiki/Game-API#scoreboards) Class: **TODO** Stores the data of the scoreboard and allows incrementation. 

* [Markers](https://github.com/RPIGames/RPIGames/wiki/Game-API#markers) Struct: It will store the location of the given Marker.

* [Game](https://github.com/RPIGames/RPIGames/wiki/Game-API#game) Class: Is broken up into four parts and when making a game will inherit from this class

  * Function each Game must implement individually so that it works

  * Function that each Game can choose to change: These functions each game can add onto but can not change what they do at the current moment.
 
  * Function that should not be touched and the Game Should not Call

  * Functions that should not be changed but the Game should call.

## Player

This Class handles the updating of individual players like updating what chatroom that they have. Stopping and starting of Timers is also through Players  _(temp move to own class)_. Player is used to send into function so that info is updated correctly. The functions that it has that the game should be available to call is:

* `get_name()` which returns the Name of the user of the given player

* `assign_chatroom(
        chatroom_id: UUID,
        chatroom_name: str,
        read_permission: bool =True,
        send_permission: bool =True,
    ):` assigns the player it is called on to the room given with the following permissions which default to True for both. 

* `unassign_chatroom(
        chatroom_id: UUID,
    ):` Removes the player from the chatroom

* `stop_timer(timer_id: UUID):` stops the timer that is given 

* `send_notification(
        self,
        notification: str,
        native: bool = False,
    ):` send a notification to the given player


## Button 
This class handle the buttons the game should not change how button works just create button Objects

* `Button(
        uuid: UUID,
        button_function: Callable[[Player, list[str]], Any],
        button_name: str = "Unnamed Button",
        selection_function: Callable[[Player], list[list[str]]] | None = None,
    ):` Initialize the button. Button function is the function being called when button is pressed. Selection function is the function to get the argument types of the given function. 

* `make_button_data()` makes the button into the form of the button data model.

## Scoreboards
_TODO_ 

Stores the score board and makes it so the scoreboards increment correctly.

## Markers
Is the markers that are on the map that players might have to go to. 

Create markers with the following code snippet `MarkerData(id=UUID,name = str,
    latitude = float,
    longitude = float)`


## Game

This is what people designing a game would inherit and is broken up into 4 parts.
* Function each Game must implement individually so that it works

   * `async def start_game(config: dict[str, Any]) -> None` defines what a game does when the game starts.

* Function that each Game can choose to change: These functions each game can add onto but can not change what they do at the current moment.
 
   * `add_scoreboard(new_scoreboard: ScoreboardData)` adds the scoreboard must call the parent function so that the scoreboard can be added correctly

   * `join_lobby(player: Player) -> None` anything that would happen when someone joins the game. 

   * `leave_lobby(player: Player) -> None` anything that would happen when someone leaves the game.

   * `parse_message(player_id: UUID, room_id: UUID, message: str) -> None` parse a message that the someone would send into chat

* Function that should not be touched and the Game Should not Call

    * `scoreboard_get_all(player_UUID: UUID) -> list[ScoreboardData]` this is called by the web sockets so is not needed to be called by the game itself

* Functions that should not be changed but the Game should call.

   * `assign_mass_timer(
        players: list[Player],
        timer_id: UUID,
        timer_end: datetime,
        timer_name: str = "Untitled Timer",
        timer_end_function: Callable[[], Awaitable[Any]] | None = None,
        disappear_on_completion: bool = True,
    ) -> bool` assign timers to a wide amount of people _(will be replaced)_

   * `remove_mass_timer(timer_id: UUID, players: list[Player]) -> bool` removes timers from a list of players and returns if successful

   * `get_room(room_id: UUID) -> list[UUID]` gets the players in this chatroom.

   * `create_room(room_name: str) -> UUID` creates a room and returns the room UUID.

   * `remove_from_room(room_id: UUID, players: list[Player])` removes all the players given from the chatroom

   * `mass_notification_send(
        players: list[Player],
        body: str,
        native: bool = False,
    )` send notifications to a wide amount of players  

   * `mass_scoreboard_update(
        players: list[Player],
        scoreboard: list[ScoreboardData],
    ) -> None` updates all of players scoreboards

   * `mass_scoreboard_delete(
        players: list[Player],
        scoreboard: list[ScoreboardData],
    ) -> None` deletes a alot of scoreboards for a hoard of players

   * `mass_marker_update(
        players: list[Player],
        markers: list[MarkerData],
    ) -> None` Updates the markers for all the players 

   * `mass_marker_delete(
        players: list[Player],
        markers: list[MarkerData],
    ) -> None` deletes the markers given from the given players

   * `mass_button_update(
        players: list[Player],
        buttons: list[Button],
    ) -> None` updates the buttons listed for the listed players

   * `mass_button_delete(
        players: list[Player],
        buttons: list[Button],
    ) -> None` delete the buttons listed for the listed players