Src File code descriptions:

DeploymentController.cs
-	The DeploymentController controls the players actions during the deployment phase.

DiscoveryController.cs
-	The battle phase is handled by the DiscoveryController.

EndingGameController.cs
-	The EndingGameController is responsible for managing the interactions at the end of a game.

GameController.cs
-	The GameController is responsible for controlling the game, managing user input, and displaying the current state of the game.

GameLogic.cs
-	NO DESCRIPTION

GameResources.cs
-	No main description. It does import SwinGameSDK and System.Collections.Generic

GameState.cs
-	The GameStates represent the state of the Battleships game play. This is used to control the actions and view displayed to the player.

HighScoreController.cs
-	Controls displaying and collecting high score data.

MenuController.cs
-	The menu controller handles the drawing and user interactions from the menus in the game. These include the main menu, game menu and the settings menu.

UtilityFunctions.cs
-	This includes a number of utility methods for drawing and interacting with the Mouse.




Model Folder File descriptions
AIHardPlayer.cs
-	AIHardPlayer is a type of player. This AI will know directions of ships when it has found 2 ship tiles and will try to destroy that ship. If that ship is not destroyed it will shoot the other way. Ship still not destroyed, then the AI knows it has hit multiple ships. Then will try to destroy all around tiles that have been hit.
AIMediumPlayer.cs
-	The AIMediumPlayer is a type of AIPlayer where it will try and destroy a ship if it has found a ship
AIOption.cs
-	The different AI levels.
AIPlayer.cs
-	The AIPlayer is a type of player. It can read-only deploy ships, it also has the functionality to generate coordinates and shoot at tiles.
AttackResult.cs
-	AttackResult gives the result after a shot has been made.
BattleShipsGame.cs
-	The BattleShipsGame controls a big part of the game. It will add the two players to the game and make sure that both players ships are all deployed before starting the game. It also allows players to shoot and swap turns between player. It will also check if players are destroyed.
Direction.cs
-	The direction the ship can be oriented.
ISeaGrid.cs
-	The ISeaGrid defines the read only interface of a Grid. This allows each player to see and attack their opponents grid.
Player.cs
-	Player has its own _PlayerGrid, and can see an _EnemyGrid, it can also check if all ships are deployed and if all ships are destroyed. A Player can also attach.
ResultOfAttack.cs
-	The result of an attack.
SeaGrid.cs
-	The SeaGrid is the grid upon which the ships are deployed.
-	The grid is viewable via the ISeaGrid interface as a read only grid. This can be used in conjuncture with the SeaGridAdapter to mask the position of the ships.
SeaGridAdapter.cs
-	The SeaGridAdapter allows for the change in a sea grid view. Whenever a ship is presented it changes the view into a sea tile instead of a ship tile.
Ship.cs
-	A Ship has all the details about itself. For example the ship-name, size, number of hits taken and the location. Its able to add tiles, remove, hits taken and if its deployed and destroyed.
-	Deployment information is supplied to allow ships to be drawn.
ShipName.cs
-	The names of all of the ships in the game.
Tile.cs
-	Tile knows its location on the grid, if it is a ship and if it has been shot before.
TileView.cs
-	The values that are visible for a given tile.