# Game API
The Game API is how people design new games to be run on RPI Games. This will be a guide explaining how to implement a game and what parts of the API do. 

The API is broken up into to multiple parts:

* [Player](https://github.com/RPIGames/RPIGames/wiki/Game-API#player) Class: Which handles the updating of individual players like updating what chatroom that they have. Stopping and starting of Timers is also through Players  _(temp move to own class)_

* [Button](https://github.com/RPIGames/RPIGames/wiki/Game-API#button) Class: Which handle the buttons the game should not change how button works just create button Objects

* [Scoreboard](https://github.com/RPIGames/RPIGames/wiki/Game-API#scoreboards) Class: **TODO** Stores the data of the scoreboard and allows incrementation. 

* [Markers](https://github.com/RPIGames/RPIGames/wiki/Game-API#markers) Struct: It will store the location of the given Marker.

* **_Game_** Class: Is broken up into four parts and when making a game will inherit from this class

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
