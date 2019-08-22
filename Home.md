# Welcome to the NavalAttack wiki!
Please use the following pages to learn more about how Naval Attack works:

## 1. Team and title details
### Team members and roles
* [Alex](https://github.com/DeadPixelz01) - Team leader/Team and title details/Overview of gameplay/Assets
* [Charlie](https://github.com/slurpswetnoodle) - Gameplay/Assets
* [Jordan](https://github.com/JH-Swin) - User interface
* [Nick](https://github.com/nicholasmhicks) - Game screens and flow

## 2. Overview of the gameplay
Similar to the classic board game Battleship, NavalAttack is a turn base strategy type guessing game made for two players.
The locations of the player's battleships are concealed, therefore each player alternates turns and takes a 'shot in the dark' with the hopes to finally sink all of the opposing player's battleships.

## 3. Game screens and flow
<strong>Flow Diagram</strong><br>
![Flow Chart](https://i.postimg.cc/pTKNR512/flow-diagram.jpg)

<strong>Main Page</strong><br>
Upon opening the game screen will load.<br>
![Main Page](https://i.postimg.cc/qg9kRH0n/main-page.jpg)<br>
The main screen after loading for the game.<br><br>
<strong>Deployment Page</strong><br>
This screen will lead into the deployment view once the game has begun, allowing the player to place their ships on the game grid.<br>
![Deploy](https://i.postimg.cc/MMLzVhQC/deploy.jpg)<br>
The deployment page<br><br>
<strong>Discover View</strong><br>
After the deployment page the game will go to the discover view which is the main game screen when the game is being played, allowing the player to select elements in the grid to attack, and giving feed back on whether or not the grid was a hit or miss.<br>
![Discover](https://i.postimg.cc/4mVXH2N0/discover.jpg)<br>
The discover view<br><br>
<strong>Game Play</strong><br>
This game will update as the game progresses.<br>
![Gameplay](https://i.postimg.cc/DwZjf4Yq/Capture.png)<br>
Further game play preview.

## 4. User interface
The game is going to have a number of different screens with interactive clickable buttons. The game opens up to main menu. There will be a number of submenues.

***

## Menues
### Intro/Splash Screen:
A single visual image that acts as a loading menu.

* background image asset
* loading bar
* "press enter to continue" text

### Main menu:
The main menu will be what the game opens up to. It will consist of:

* Play
    * Single-Player
    * Hot-Seat Multi-Player
* Options
    * background image { }
    * text colour { }
    * difficulty (easy) (normal) (hard)
    * Save
    * Cancel\
* High Score
* Help
* Exit

![](https://i.imgur.com/NRQh9rF.png)

#### Options Menu:
The options menu should include:

* title banner
* background image setting
* text colour setting
* difficulty (easy) (normal) (hard)
* save
* cancel

![](https://i.imgur.com/4LqV8iN.png)

#### Play menu
the play menu serves mainly to declutter the main menu. it directs people who wish to play to select to play single-player against an ai, or 2-player via hot-seat.

* Single-Player
* Hot-Seat Multi-Player
* Back

![](https://i.imgur.com/JLbr0Y4.png)

### Loading menu:
To provide users feedback and keep the game from immediately launching, a loading menu with "press enter to play" holding users back form immediately starting the game should appear.

***

## Game Menues
### Placing ship interface:
When a game is started, users will be asked to place their battleships, consisting of a carrier (5 long), battleship (4 long), destroyer (3 long), submarine (3 long) and patrol boat (2 long).
The interface must allow users to turn the ships vertical and horizontal. Users should not be given a time limit to do this

* CLICKABLE PLAYER GAMEBOARD
* Instruction text: "Place your (carrier/battleship/etc)"
* Help Button

### Bombing interface:
The user is required to bomb a square on their opponent's side of the board. they do this by clicking the enemy board.
The user should also be able to view their own game board and see where has been bombed.
The user must complete this within the 30sec(?) timer.
The help button should pause the timer.

* CLICKABLE ENEMY GAMEBOARD
* PLAYER GAMEBOARD
* Timer (30sec countdown?)
* Switch Board
* Help button

![](https://i.imgur.com/nzRwa70.png)

### Hot-Seat Between-Players screen:
This screen needs to blend between the players, updating the secondary player what has taken place, but not showing any critical information.

* "Hit" or "Miss" text with circle around where was clicked AND text stating where on the grid eg "D4"
* Text with "Player #'s Turn"
* Text with "Press enter to begin turn"

***

## Closing Menues
### High-Score
A title stating that youre on the high-score menu. A scoreboard retrieved from saved data. 

* title text
* score board

### Credits

## 5. Gameplay
### Players:
2 players.

### Aim:
The goal of Naval Attack is to destroy your opponents ships and emerge victorious.

### Setup:
Each player will have two boards: a horizontal board and a vertical board. Both boards have coordinates and empty slots for ships to be placed. A player's boards will be placed against their opponent's boards such that neither player can see the other's surface.
Each player has a certain amount of each type of battleship. The players are required to place all their ships in the field in whatever configuration they so choose.
Each player will have an amount of red and white pegs which they will use to mark hits or misses.

### Rules:
* A player can't place a ship in a space that is already occupied by one of their own ships.
* Players will attack each others battleships in turns by calling out grid coordinates. 
* If a player calls out a grid coordinate that is occupied by their opponents ship, the opponent must confirm that the player's attack landed. If the player's attack missed, the opponent must confirm that the player's attack missed.
* Red pegs are placed for hits, and white pegs are placed for misses.
* When a player fires a shot, they mark the vertical board with a peg in the coordinates specified. (Either red or white)
* When a player is shot at, they mark the horizontal board with a peg in the coordinates specified. (Either red or white)
* Players must announce when one of their ships sink.
* Once all of a player's ships have sunk, the game ends.

## 6. Assets
Below is a short list of assets Naval Attack uses:

### Video assets:
* ShipSink.mp4
* GameOver.mp4
 
### Picture assets:
* MainMenu.png
* PlayBtn.png
* QuitBtn.png
* Hit.png
* Miss.png

### Audio assets:
* MainTheme.mp3
* OpeningTheme.mp3
* HitShip.mp3
* MissShip.mp3
* Timer.mp3
