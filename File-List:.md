Page detailing function of visual basic files within repo:

# Resources:
**Contains resources necessary for the game**

### Animations:
    *splash.txt*
    This animation file contains the splash and explosion animation.
    *startup.txt*
    This animation file contains the SwinGame splash screen animation. 

### Bundles:
    *FileDialog.txt*
    Contains 32x32px images used for folders, font for text, and sound effects played on error.
    *splash.txt*
    Loads all of the resources used by the splash screen.

### Fonts:
    Contains all fonts used by the program.

### Images:
    Contains png and jpg files used for ships, explosions, splashes, menus etc.

### Panels:
    *FileDialog.txt*
    Contains images used for the panel.

### Sounds:
    Contains ogg, wav and mp3 files for the program.

### SwinGame.icns:
    An icon file used by mac operating systems. The file stores images used for displaying the application icon in the macOS Finder.
### SwinGame.ico
    An icon file used by windows operating systems. The file stores images used for displaying the application icon in the windows file explorer.
### highscores.txt
    A text file containing highscores.

# Src:
    *DeploymentController.vb*
    Controls player's actions during deployment phase
***

    *DiscoveryController.vb*
    Handles the battle phase
***

    *EndingGameController.vb*
    Is responsible for managing the interactions at the end of the game
***

    *GameController.vb*
    Responsible for controlling the game, managing user input, and displaying the current state of the game.
***

    *GameLogic.vb*
    Handles game logic and decision making
***

    *GameResources.vb*
    Imports resources from resource folder
***

    *GameState.vb*
    Represent the state of the Battleships game play. This is used to control the actions and view displayed to the player.
***

    *HighscoreController.vb*
    Controls displaying and collecting high score data
***

    *MenuController.vb*
    The menu controller handles the drawing and user interactions from the menus in the game.
***

    *UtilityFunctions.vb*
    This includes a number of utility methods for drawing and interacting with the Mouse.


## Model:
    *AIHardPlayer.vb*
    Class which controls an ai battleship that will try to destroy ships with difficulty set to hard
***

    *AIMediumPlayer.vb*
    Class which controls an ai battleship that will try to destroy ships with difficulty set to medium
***

    *AIOption.vb*
    Sets difficulty of ai controller
***

    *AIPlayer.vb*
    Class which controls an ai battleship that will try to destroy ships
***

    *AttackResult.vb*
    Gives the result after a shot has been made
***

    *BattleShipsGame.vb*
    Adds both players to the game and ensures ships have been placed before starting the game. This class allows players to fire and swap between turns, while checking whether either player has lost their ships.
***

    *Direction.vb*
    Determines the directions the ships can face
***

    *ISeaGrid.vb*
    Determines the interface of the sea grid
***

    *Player.vb*
    Can see player grid and enemy grid, and determines if all ships deployed/destroyed
***

    *ResultOfAttack.vb*
    Determines the result of a shot
***

    *SeaGrid.vb*
    Viewable via sea grid interface
***

    *SeaGridAdapter.vb*
    Allows the grid to be redrawn in case of ship deployment/destruction
***

    *Ship.vb*
    Contains details about a ship instance
***

    *ShipName.vb*
    Enumeration containing the names of ships in the game
***

    *Tile.vb*
    Represents a tile on the grid that could be a ship or sea
***

    *TileView.vb*
    Represents the values that are visible for a tile

