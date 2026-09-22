* Based off of Jetlag
* The flow of how a game is made is that there will be a game developer that can use our GUI (Greensnake[Python] User Interface) to:
  * Send notifications to each player individually 
  * Create and interact with lists of players
  * Make and control who has control over/who can name the group chats 
  * Control the user's viewing and messaging permissions 
  * Event handler that sends an event ping when the location is updated 
  * Ask for a poll of last player update 
  * Control what is on a player's map
    * Display points, players, text, and polygons
  * Users should be able to press buttons
    * Option to have the button display a list of all current players
  * Make, control, and display timers
* Separate tabs for map, chatrooms, buttons, scoreboards, and timers.
  * If the tabs are unused, hide them.
* Lobbies that should:
  * Choose which game the lobby is (cannot be switched, make a new lobby)
  * Lobby consists of teams that can be moved between by players
  * Location is obtained by the app all the time, but depending on the lobby can either:
    * Only be shared by the player
    * Be obtained at any time by specific teams
* The person hosting the game/users should be able to:
  * Make a lobby
  * Select a game for the lobby
  * Push buttons
  * Send messages