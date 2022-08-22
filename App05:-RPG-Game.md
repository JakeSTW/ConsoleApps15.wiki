# Introduction
This app will a create a simple 2D game similar to PacMan where the player moves a character around the screen eating, picking up or shooting some item, whilst other actors (objects that also move around) hinder or get in the way of the player's character completing their mission.    

The app must be developed using Visual Studio, C# and [MonoGame](https://www.monogame.net/) for any suitable platform such as Mobile Phone, Tablet, Games Console or Desktop using IOS, Android, Windows, Linux, PS4, XBox.  If you are working on a Mac with IOS please watch the first 7 minutes of [Getting Started with MonoGame using Visual Studio for Mac](https://www.youtube.com/watch?v=Hxo9A0-qcVo&ab_channel=TheDarksideofMonoGame)

[Please watch the following YouTube Video Series over the Easter Break](https://github.com/BNU-CO453/ConsoleApps15/wiki/Introduction-to-MonoGame)     

Come back from Easter with a selected game outline.   You can start the game from scratch with a new MonogGame project (see the videos for week 9) or take a copy of this 

[ App05 MonoGame Template created by Derek and Andrei by clicking on the **Use this Template** Button](https://github.com/BNU-CO453/App05MonoGame) 
or    
[ App05 MonoGame Template for Mac IOS](https://github.com/BNU-CO453/MacApp05Game)      
[Blank MonoGame using OpenGL for Mac and Windows](https://github.com/BNU-CO453/MonoGameOpenGL.git)
   
![MonoGame](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/App05%20MonoGame.jpg)
# General Game Requirements
*The student must remove these general features and replace them with a specific game summary and list of proposed specific game features to gain the marks.  The deadline is Week 11*

The repository for APP05MonoGame (https://github.com/JakeSTW/App05MonoGame)

The game must contain the following basic general features
## Basic Features
1. The player can move a character around the screen to accomplish some objective.
2. Other moving objects/characters will try to stop the player accomplishing their objective.
3. As the player proceeds their score can be increased by certain acts.
4. As the player proceeds their time/health/energy or some other attribute will be decreased by certain acts.
5. There should be graphical setting or background for the game.

## Advanced Features
6. The game contains fixed objects such as walls, trees, rocks.
7. The game should contain collision detection between the player object and other objects
8. Some of the moving characters are animated.
9. The game contains projectiles
10. The game can spawn enemies
## Outstanding Features
11. The game contains sound effects
12. The game contains music

# Game Use Case Diagram (20 Marks)
*This must include all the proposed features, your tutor must mark it in week 11 before coding starts*
# Use Case Descriptions (20 Marks)
* Run game-It will load the game and the player will be shown a screen.
* Select from the menu- The player will be shown a menu and two buttons to load two different games.
* Load Game "Coins"- This loads the game named coins, it will load the attributes to the game, it will load background music, background image and sprites.
* Quit game- Press the esc key.
* Pause game- There is a button in the bottom left that will freeze the game.
* Load Sprite- loading the sprites will load a player and an enemy that walks around, if touched the player will freeze and not be able to move.
* Load background image- The game will load up with a background.
* Load background music- Once the game is loaded, background music will play.

* Load game "Asteroids"- This loads a different game named "Asteroids", it will load the background image and music. it will also load in the sprites.
* Pause game- There is a button bottom right to pause the game.
* Quit game- Press esc to quit out the game.
* Load sprite- Loading the sprites will load up the player and the enemy, the player can move around to avoid the incoming asteroid.
* Load background image- The game will load up with a background.
* Load background music- Once the game is loaded, background music will play.

# Game Class Diagram (10 marks)
*Game Class and Controllers: This must be reverse engineered after coding is completed*
# Game Class Diagram (10 marks)
*Sprites Inheritance: This must be reverse engineered after coding is completed*
# Game Testing
## Screen Shots (16 Marks)
## Game Menu
![Menu](https://github.com/JakeSTW/ConsoleApps15/blob/master/Game%20Menu.png)
## Start of Coin game
![Start](https://github.com/JakeSTW/ConsoleApps15/blob/master/Start%20of%20coin%20game.png)
## Failed Coin Game
![Fail](https://github.com/JakeSTW/ConsoleApps15/blob/master/Failed%20coin%20game%20.png)
## Win Coin Game
![Win](https://github.com/JakeSTW/ConsoleApps15/blob/master/Win%20coin%20game.png)
## Start of Asteroid Game
![Start](https://github.com/JakeSTW/ConsoleApps15/blob/master/Start%20of%20Asteroid%20game.png)
## Failed Asteroid
![Failed](https://github.com/JakeSTW/ConsoleApps15/blob/master/Failed%20Asteroid%20Game.png)
## Win Coin Game
![Win](https://github.com/JakeSTW/ConsoleApps15/blob/master/Win%20Asteroid%20game.png)

## Game Walkthrough (46 Marks awarded in Testing)
You must download the video to view it.
## Winning and losing of coin game
*https://github.com/JakeSTW/ConsoleApps15/blob/master/Winning%20coin%20game.mp4*
*https://github.com/JakeSTW/ConsoleApps15/blob/master/Losing%20coin%20game.mp4*
## Winning and losing of Asteroid game
*https://github.com/JakeSTW/ConsoleApps15/blob/master/Winning%20asteroid%20game.mp4*
*https://github.com/JakeSTW/ConsoleApps15/blob/master/Losing%20asteroid%20game.mp4*
# Evaluation (20 Marks)
*The student should add five limitations or useful extensions that could be added to the application*
1. Game could be more difficult with more enemies to avoid/combat.
2. Game could have a timer, this would make the game time restricted and add even more difficulty.
3. The game could have levels so the player could have more engagement and difficulty. 
4. Having an accessibility option would allow for more players to play the two games. 
5. The game not having a pause menu could cause confusion.