# Game API
The Game API is how people design new games to be run on RPI Games. This will be a guide explaining how to implement a game and what parts of the API do. 

The API is broken up into to multiple parts:

* **_Player_** Class: Which handles the updating of individual players like updating what chatroom that they have. Stopping and starting of Timers is also through Players  _(temp move to own class)_

* **_Button_** Class: Which handle the buttons the game should not change how button works just create button Objects

* **_Scoreboard_** Class: **TODO** Stores the data of the scoreboard and allows incrementation. 

* **_Markers_** Struct: It will store the location of the given Marker.

* **_Game_** Class: Is broken up into four parts and when making a game will inherit from this class

  * Function each Game must implement individually so that it works

  * Function that each Game can choose to change: These functions each game can add onto but can not change what they do at the current moment.
 
  * Function that should not be touched and the Game Should not Call

  * Functions that should not be changed but the Game should call.
