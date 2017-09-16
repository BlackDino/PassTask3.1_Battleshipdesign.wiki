# Team and Title Details
***
## Team Members
**Name:** Jackson Jong Zhi Sen

**ID:** 4330153

**Name:** Ngu Heng Yow

**ID:** 4318501

**Name:** Jocelyn Ng Shien Lin

**ID:** 100077826

***

## Title of the Game: 
**Battleship**

# Overview of the gameplay

***
**Battleship** is a board game played by 2 players on a 10 by 10 square board. Each player has 10 ships of different lengths. For example, one ship may cover 6 squares while another covers only 2. The visual style is very simplistic since it's made up of squares. As for the audio style, there is no audio necessary since it is a board game.

# Game screens and flow
![](wiki/gameflow.jpg)

First, we go into main menu, there is four options available there which are “Game Screen”, “Setup”, “Quit” and “Highest Score”.
* Game Screen: Where the gameplay and function happened, when the game is finished it will enter “game over” interface.
* * Game over interface will inform the user game is over and will record the score.
* Setup: When you enter the setup interface, it will display 3 option of difficulty
* * Easy mode selection
* * Medium mode selection
* * Hard mode selection
* Quit: Exit the game.
* Highest Score: Review the highest score holder in this game.


***

# User interface
![](wiki/MainMenu.jpg)

The first screen of the game. It provides 4 option to the users which are:
Start: Direct the users go into gamescreen, which is where the gameplay happened
Setup: Allow the users have adjustment before the game start. Users able to adjust the game volume or difficulty of AI. 
Highest Score: Allow the users can view the previous player's record and the highest score holder
Quit: Exit the game

![](wiki/gamescreen.jpg)
The gameplay is happening in this screen. 

At the Left panel:

Player Score: Default score is 1000, every hit will help the player gain 10 score, if destroy a ship gain 100 score, else 
if the player miss shot, it will minus 10 score.

Player Move Count: Count player has hit how many times

AI Difficulty: Display the current AI difficulty

Player game board: It represents the player's board, every AI turn it will display where the AI hit and show the player's ship get destroyed or not.

At Mid Panel:

Enemy game board: Which represent AI's game board and where you place your move at.

At Right Panel:

Legend: Display what kind of image is representing "Hit" or "Miss"

Instruction: A basic instruction to lead how to play this game


![](wiki/score.jpg)
The screen shows the previous player's record and who are the highest score holder


![](wiki/Setup.jpg)
The screen allows the player can do some configuration


***

# Gameplay
## Game Mechanics
The game starts of with a 10 x 10 grid board with alphabets and numbers as columns and rows for players to identify the board locations

There 5 different types of ships, each with different sizes, one of each is allowed as shown below:
* Carrier ship that takes up five space (may be presented as a blue image)
* Battleship that takes up four space (may be presented as a yellow image)
* Cruise ship that takes up three space (may be presented as a green image)
* Submarine that takes up three space (may be presented as a purple image)
* Destroyer ship that takes up two space (may be presented as a orange image)

Each player are to position each type of ship in the board according to their own will.

Each players are to take turns guessing a location to fire to attack an enemy ship. The location is called by calling out the row and column of the board. Given that the location does not have any ships or part of the ship, the opponent will be notified with a miss (water splash sound), otherwise a hit will be notified (metal clashing sound).

Each players guesses are recorded with white markers which will be used for miss location (white circle image), while red markers will be used to mark hit location (red triangle image) for each players board. 

The goal of the game is to see who sinks the entire fleet of ships first will win the game.

## Game Rules
Ships are to be placed horizontally or vertically only, diagonal or across grid space are not allowed. Furthermore, over the game board or hanging off the board is not allowed (grey colour ships will be used when an illegal move is made).

Only one of each type of ship is allowed:
* Carrier ship, five space
* Battleship, four space
* Cruise ship, three space
* Submarine, three space
* Destroyer, two space

The types and sizes of ships could not be altered, all ships must be placed in the board before the game starts (e.g. 5 types of ships must be present on board before game starts).

Players can only guess once per turn, skipping turns is not permitted.

Once the game is started both players are NOT allowed to move or relocate their positioned ships.

***

# Assets
## Images
Background image:
* Start screen background image
* Game board image 

Ship images:
* A blue image for Carrier ship 
* A yellow image for Battleship 
* A green image for Cruise ship
* A purple image for Submarine
* A orange image for Destroyer ship

Marker images:
* White circle image for miss marker
* Red triangle image for a hit marker

Illegal images:
* Grey colour for illegal move (regarding ship size or board location)

## Sounds
Menu screen sounds
* Background music
* Select sound (user feedback when button is pressed)

In Game sounds
* water splash sound (when missed)
* metal clash sound (when hit)
* Trumpet sound (when player achieves victory)
* Low trumpet sound (when player loses)
* Background in-game music 

***
