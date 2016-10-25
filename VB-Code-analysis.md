---- This page displays code analysis of VB version -----

DeploymentController.vb
“DeploymentController”
Summary
The DeploymentController controls the player actions during the deployment phase.
“HandleDeploymentInput()”
Summary
Handles user input for the Deployment phase of the game.
Remarks
Involves selecting the ships, deploying ships, changing the direction of the shops to add, randomising deployment, and then ending deployment.
“DoDeployClick()”
Summary
The user has clicked somewhere on the screen, check if it’s a deployment and deploy the current ship if that is the case.
Remarks
If the click is in the grid it deploys to the selected location with the indicated direction.
Line 90: ‘Calculate the row/col clicked
Line 97: ‘If in the area try to deploy
“DrawDeployment()”
Summary
Draws the deployment screen showing the field and the ships that the player can deploy.
Remarks
Line 115: ‘Draw the Left/Right and Up/Down buttons
Codes commented out
Line 118: ‘SwinGame.DrawText(“U/D”, Color.Gray, GameFont(“Menu”), UP_DOWN_BUTTON_LEFT, TOP_BUTTONS_TOP)
Line 119: ‘SwinGame.DrawText(“L/R”, Color.White, GameFont(“Menu”), LEFT_RIGHT_BUTTON_LEFT, TOP_BUTTONS_TOP)
Line 122: ‘SwinGame.DrawText(“U/D”, Color.White, GameFont(“Menu”), UP_DOWN_BUTTON_LEFT, TOP_BUTTONS_TOP)
Line 123: ‘SwinGame.DrawText(“L/R”, Color.Gray, GameFont(“Menu”), LEFT_RIGHT_BUTTON_LEFT, TOP_BUTTONS_TOP)

Remarks
Line 126: ‘DrawShips
Codes commented out
Line 133: 'SwinGame.FillRectangle(Color.LightBlue, SHIPS_LEFT, SHIPS_TOP + i * SHIPS_HEIGHT, SHIPS_WIDTH, SHIPS_HEIGHT)
Line 134: ‘Else
Line 135: 'SwinGame.FillRectangle(Color.Gray, SHIPS_LEFT, SHIPS_TOP + i * SHIPS_HEIGHT, SHIPS_WIDTH, SHIPS_HEIGHT)
Line 138: 'SwinGame.DrawRectangle(Color.Black, SHIPS_LEFT, SHIPS_TOP + i * SHIPS_HEIGHT, SHIPS_WIDTH, SHIPS_HEIGHT)
Line 139: 'SwinGame.DrawText(sn.ToString(), Color.Black, GameFont("Courier"), SHIPS_LEFT + TEXT_OFFSET, SHIPS_TOP + i * SHIPS_HEIGHT)
Line 146: 'SwinGame.FillRectangle(Color.LightBlue, PLAY_BUTTON_LEFT, PLAY_BUTTON_TOP, PLAY_BUTTON_WIDTH, PLAY_BUTTON_HEIGHT)
Line 147: 'SwinGame.DrawText("PLAY", Color.Black, GameFont("Courier"), PLAY_BUTTON_LEFT + TEXT_OFFSET, PLAY_BUTTON_TOP)
“GetShipMouseIsOver()”
Summary
Gets the ship that the mouse is currently over in the selection panel.
Returns
The shop selected or none








DiscoveryController.vb
Main Summary
The battle phase is handled by the DiscoveryController.
“DiscoveryController”
Summary
Handls input during the discovery phase of the game.
Remarks
Escape opens the game menu. Clicking the mouse will attack a location.
“DoAttack()”
Summary
Attack the location that the mouse is over.
Remarks
‘Calculate the row/col clicked
“DrawDiscovery()”
Summary
Draws the game during the attack phase.















EndingGameController.vb
Main Summary
The EndingGameController is responsible for managing the interactions at the end of a game.
“DrawEndOfGame()”
Summary
Draw the end of the game, shows the win/lose state.
“HandleEndOfGameInput()”
Summary
Handle the input during the end of the game. Any interaction will result in it reading in the “highSwinGame”.





















GameController.vb
Main Summary
The GameController is responsible for controlling the game, managing user input, and displaying the current state of the game.
“CurrentState() as GameState”
Summary
Returns the current state of the game, indicating which screen is currently being used.
Value
The current state.
Returns
The current state.
“HumanPlayer() as Player”
Summary
Returns the human player.
Value
The human player
Returns
The human player
“ComputerPlayer() as Player”
Summary
Returns the computer player.
Value
The computer player
Returns
The computer player.
Remarks
'bottom state will be quitting. If player exits main menu then the game is over
'at the start the player is viewing the main menu
“StartGame()”
Summary
Starts a new game.
Remarks
Creates an AI player based upon the _aiSetting.
‘Create the game
‘create the players
Codes commented out
Line 84:         'AddHandler _human.PlayerGrid.Changed, AddressOf GridChanged
“EndGame()”
Summary
Stops listening to the old game once a new game is started.
Codes commented out
Line 96: 'RemoveHandler _human.PlayerGrid.Changed, AddressOf GridChanged
“GridChanged”
Summary
Listens to the game grids for any changes and redraws the screen when the grids change.
Parameter Sender: The grid that changed (line 105)
Parameter args: not used (line 106)
“AttackCompleted”
Summary
Listens for attacks to be completed.
Param Sender: The game (line 35)
Param Result: The result of the attack (line 136)
Remarks
Displays a message, plays sound and redraws the screen.
“EndDeployment()”
Summary
Completes the deployment phase of the game and switches to the battle mode (Discovering state).
Remarks
This adds the players to the game before switching state.
“Attack(By Val row”
Summary
Gets the AI to attack,
Remarks
Checks the attack result once the attack is complete.
“CheckAttackResult”
Summary
Checks the results of the attack and switches to Ending the Game if the result was game over.
Param Name: the result of the last (line 225)
Remarks
Gets the AI to attack if the result switched to the AI Player.
“HandleUserInput()”
Summary
Handles the user SwinGame.
Remarks
Reads key and mouse input and converts these into actions for the game to perform. The actions performed depend upon the state of the game.
‘Read incoming input events
“DrawScreen()”
Summary
Draws the current state of the game to the screen.
Remarks
What is drawn depends upon the state of the game.
“AddNewState”
Summary
Move the game to a new state. The current state is maintained so that it can be return to.
Paran State: the new game state (line 305)
“SwitchState”
Summary
End the current state and add in the new state
Param newState: the new state of the game (line 314)
”EndCurrentState()”
Summary
Ends the current state, returning to the prior state.
“SetDifficulty”
Summary
Sets the difficulty for the next level of the game.
Param Setting: the new difficulty level



























“GameLogic.vb”
Commenting
‘Opens a new Graphics Window
‘Load Resources
‘Game Loop
‘Free Resources 

























“GameResources.vb”
Comments
‘Backgrounds
‘Deployment
‘Ships
‘Explosions
“GameFont”
Summary
Gets a Font Loaded in the Resources.
Param font: Name of Font (line 56)
Returns
The Font Loaded with this Name.
“GameImage”
Summary
Gets an image loaded in the Resources
Param font: Name of Image (line 66)
Returns
The image loaded with this name
“GameSound”
Summary
Gets a sound loaded in the Resources
Param Sound: Name of Sound (line 76)
Returns
The sound with this name
“GameMusic”
Summary
Gets the music loaded in the Resources
Param music: Name of music (line 86)
Returns
The music with this name
“LoadResources”
Summary
The Resources Class stores all of the Games Media Resources, such as Images, Fonts, Sounds, Music.





























“GameState.vb”
Main Summary
The GameStates represent the state of the Battleships game play. This is used to control the actions and view displayed to the player.
“GameState”
Summary 1
The players is viewing the main menu.
Summary 2
The player is viewing the game menu.
Summary 3
The player is looking at the high scores
Summary 4
The player is altering the game settings
Summary 5
Players are deploying their ships
Summary 6
Players are attempting to locate each other ships.
Summary 7
One player has won, showing the victory screen
Summary 8
The player has quit. Show ending credits and terminate the game.










“HighScoreController.vb”
Main Summary
Controls displaying and collecting high score data.
Remarks
Data is saved to a file.
“Score”
Summary
The score structure is used to keep the name and score of the top players together.
“CompareTo(ByVal”
Summary
Allows score to be compared to facilitate sorting.
Param obj: the object to compare to
Returns
A value that indicated the sort order
”LoadScores()”
Summary
Loads the scores from the highscores text file.
Remarks
The format is # of scores NNNSSS
Where NNN is the name and SSS is the score
“SaveScores()”
Summary
Saves the scores back to the highscores text file.
Remarks
The format is # of scores NNNSSS
Where NNN is the name and SSS is the score
“DrawHighScores()”
Summary
Draws the high scores to the screen.
Comment
‘For all of the scores
‘for scores 1 – 9 use 01 – 09
“HandleHighScoreInput()”
Summary
Handles the user input during the top score screen.
“ReadHighScore”
Summary
Read the users name for their highSwinGame.
Param value: the players sSwinGame. (line 145)
Remarks
This verifies if the score is a highsSwinGame.
Comment
‘is it a high score
‘Read the text from the user


















“MenuController.vb”
Main Summary
The menu controller handles the drawing and user interactions from the menus. In the game. These includes the main menu, game menu and the settings menu.
“_menuStructure”
Summary
The menu structure for the game.
Remarks
These are the text captions for the menu items.
“HandleMainMenuInput()”
Summary
Handles the processing of user input when the main menu is showing.
“HandleSetupMenuInput()”
Summary
Handles the processing of user input when the main menu is showing.
“HandleGameMenuInput()”
Summary
Handle input in the game menu.
Remarks
Player can return to the game, surrender, or quit entirely.
“HandleMenuInput(ByVal”
Summary
Handles input for the specified menu.
Param menu: the indentifier of the menu being processed
Param level: the vertical level of the menu
Param xOffset: the xoffset of the menu
Returns
Falce if a clicked missed the buttons. This can be used to check prior menus.
Comment
‘IsMouseOver the i’th button of the menu
‘none clicked – so end this sub menu
“DrawmainMenu()”
Summary
Clears the Screen to Black
Codes commented out
Line 117: 'SwinGame.DrawText("Main Menu", Color.White, GameFont("ArialLarge"), 50, 50)
“DrawGameMenu()”
Summary
Draws the Game menu to the screen
Comments
‘Clears the Screen to black
Codes Commented Out
Line 127: 'SwinGame.DrawText("Paused", Color.White, GameFont("ArialLarge"), 50, 50)
”DrawSettings()”
Summary
Draws the settings menu to the screen.
Remarks
Also shows the main menu
Comments
‘Clears the screen to Black
Codes commented out
'SwinGame.DrawText("Settings", Color.White, GameFont("ArialLarge"), 50, 50)
“Private Sub DrawButtons(ByVal”
Summary
Draw the buttons associated with a top level menu.
Param menu: the index of the menu to draw. (line:149)
“Private Sub DrawButtons(ByVal menu As Integer, ByVal level As Integer, ByVal xOffset As Integer)”
Summary
Draws the menu at the indicated level.
Param menu: the menu to draw (line 157)
Param level: the level (height) of the menu (line 158)
Param xOffset: the offset of the menu (line 159)
Remarks
The menu text comes from the _menuStructure field. The level indicated the height of the menu, to enable sub menus. The xOffset repositions the menu horizontally to allow the submenus to be positioned correctly.
Codes commented out
Line 173: SwinGame.FillRectangle(Color.White, btnLeft, btnTop, BUTTON_WIDTH, BUTTON_HEIGHT)
“Private Function IsMouseOverButton(ByVal button As Integer) As Boolean”
Summary
Determined if the mouse is over one of the button in the main menu.
Param button: the index of the button to check
Returns
True if the mouse is over that button
“IsMouseOverMenu(ByVal”
Summary
Checks if the mouse is over one of the buttons in a menu.
Param button: the index of the button to check
Param level: the level of the menu
Paral xOffset: the xOffset of the menu
Returns
True if the mouse is over the button.
“PerformMenuAction(ByVal”
Summary
A button has been clicked, perform the associated action.
Param menu: the menu that has been clicked
Param button: the index of the button that was clicked
“PerformMainMenuAction(ByVal”
Summary
The main menu was clicked, perform the buttons action.
Param button: the button pressed
“PerformSetupMenuAction(ByVal”
Param button: the button pressed
Comment
‘Always end state – handles exit button as well
“PerformGameMenuAction(ByVal”
Summary
The game menu was clicked, perform the buttons action.
Param button: the button pressed
Comments
‘end game menu
‘end game






















“UtilityFunctions.vb”
Main Summary
This includes a number of utility methods for drawing and interacting with the Mouse.
“ÍsMouseInRectangle”
Summary
Determine if the mouse is in a given rectangle
Param x: the x location to check
Param y: the y location to check
Param w: the width to check
Param h: the height to check
Return
True if the mouse is in the area checked
Comments
‘If the mouse is inline with the button horizontally
‘Check vertical position
“DrawField(ByVal”
Summary
Draws a large field using the grid and the indicated players ships.
Param grid: the grid to draw
Param thePlayer: the players ships to show
Param showShips: indicates if the ships should be shown
“DrawSmallField(ByVal”
Summary
Draws a small field, showing the attacks made and the locations of the players ships
Param grid: the grid to show
Param thePlayer: the player to show the ships of
“DrawCustomField(ByVal”
Summary
Draws the players grid and ships
Param grid: the grid to show
Param thePlayer: the player to show the ships of 
Param small: true if the small grid is shown
Param showShips: true if ships are to be shown
Param left: the left side of the grid
Param top: the top of the grid
Param width: the width of the grid
Param height: the height of the grid
Param cellWidth: the width of each cell
Param cellHeight: the height of each cell
Param cellGap: the game between the cells
Comments
‘Draw the grid
‘Draw the ships
‘Up down
Codes commented out
Line 101: 'SwinGame.FillRectangle(Color.Blue, left, top, width, height)
Line 121: 'If small Then fillColor = _SMALL_SHIP Else fillColor = _LARGE_SHIP
“Message()”
Summary
The message to display
Value
The message to display
Returns
The message to display
“DrawMessage()”
Summary
Draws the background for the current state of the game


