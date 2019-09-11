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
    Fully Documented.
***

    *DiscoveryController.vb*
    Handles the battle phase
    Fully Documented
***

    *EndingGameController.vb*
    Is responsible for managing the interactions at the end of the game
    Fully Documented
***

    *GameController.vb*
    Responsible for controlling the game, managing user input, and displaying the current state of the game.
    Fully Documented (updated 2:50pm 11/09/2019)
***

    *GameLogic.vb*
    Handles game logic and decision making
    Fully Documented
***

    *GameResources.vb*
    Imports resources from resource folder
    Fully Documented (updated 2:50pm 11/09/2019)
***

    *GameState.vb*
    Represent the state of the Battleships game play. This is used to control the actions and view displayed to the player.
    Fully Documented
***

    *HighscoreController.vb*
    Controls displaying and collecting high score data
    Fully Documented
***

    *MenuController.vb*
    The menu controller handles the drawing and user interactions from the menus in the game.
    Fully Documented
***

    *UtilityFunctions.vb*
    This includes a number of utility methods for drawing and interacting with the Mouse.
    Fully Documented (updated 2:50pm 11/09/2019)

## Model:
    *AIHardPlayer.vb*
    Class which controls an ai battleship that will try to destroy ships with difficulty set to hard
    Fully Documented
***

    *AIMediumPlayer.vb*
    Class which controls an ai battleship that will try to destroy ships with difficulty set to medium
    Fully Documented (updated 2:50pm 11/09/2019)
***

    *AIOption.vb*
    Sets difficulty of ai controller
    Fully Documented
***

    *AIPlayer.vb*
    Class which controls an ai battleship that will try to destroy ships
    Fully Documented (updated 2:50pm 11/09/2019)
***

    *AttackResult.vb*
    Gives the result after a shot has been made
    Fully Documented
***

    *BattleShipsGame.vb*
    Adds both players to the game and ensures ships have been placed before starting the game. This class allows players to fire and swap between turns, while checking whether either player has lost their ships.
    Fully Documented
***

    *Direction.vb*
    Determines the directions the ships can face
    Fully Documented
***

    *ISeaGrid.vb*
    Determines the interface of the sea grid
    Fully Documented
***

    *Player.vb*
    Can see player grid and enemy grid, and determines if all ships deployed/destroyed
    Fully Documented (updated 3:10pm 11/09/2019)
***

    *ResultOfAttack.vb*
    Determines the result of a shot
    Fully Documented
***

    *SeaGrid.vb*
    Viewable via sea grid interface
    Fully Documented
***

    *SeaGridAdapter.vb*
    Allows the grid to be redrawn in case of ship deployment/destruction
    Fully Documented
***

    *Ship.vb*
    Contains details about a ship instance
    Fully Documented (updated 3:10pm 11/09/2019)
***

    *ShipName.vb*
    Enumeration containing the names of ships in the game
    Fully Documented
***

    *Tile.vb*
    Represents a tile on the grid that could be a ship or sea
    Fully Documented
***

    *TileView.vb*
    Represents the values that are visible for a tile
    Fully Documented

