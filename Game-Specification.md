
# Game Specification

Overview
---
Space Ace is a Side-Scroller Space Shooter where you must kill and survive until the end of the level. You can fly around as enemies fly toward you from the right. You can shoot the enemies and destroy them, but they can also shoot (or run into) you. The player will lose a life every hit he takes. Make it to the end of the level without losing all of your lives to continue to the next level. The more bombs and lives the player has at the end of a level will increase his score.

Gameplay
---
### Menus
Title Menu
* You can choose a ship skin, set the difficulty level, start a new game, or load the last save.

About Menu
* Information about the game creators.

Help Menu
* Game Instructions on how to play.

High Score Menu
* The list of High Scores based on score.


### Interface and Controls

The game screen displays the player's current lives left, bombs left, current score, level name, and a power-up if the player has picked one up.
* The player can control his ship with the arrow keys. 
* Space will make the player's ship shoot toward the right. 
* 'X' will use one of the player's bombs. 
* 'Z' will use the player's stored power-up.
* 'ESC' will open the pause menu.

### Levels and Level Progression

There will be 2 levels and a boss in the game. When the player selects new game it will start him at the beginning of Level 1. If the player survives the whole level (1-2 mins), he will continue to the next Level. After 2 Levels the boss will appear and the player must kill the boss to be able to win the game. When the player wins or loses all of his lives, the game will end, and the player will be prompted to enter his name for the High Score screen.

### Scoring

Scoring if based on how many kills the player gets,how many bombs and lives are left at the end of each level, what difficulty it is on.

The top players will be recorded on the High Score Page.

| Event        | When           | Points |
| ------------- |:-------------:| -----:|
| Kill| on kill | 50 * Difficulty Bonus|
| Lives| At end of level| Lives Left * 300 * Difficulty Bonus|
| Bombs| At end of level| Bombs Left * 250 * Difficulty Bonus|
| Win| At end of game | 1000|

| Difficulty        | Bonus|
| ------------- |:-------------:|
|Easy|   Score * 1.0|
|Medium| Score * 1.2|
|Hard|   Score * 1.5|

### Difficulty Levels

There will be 3 levels of Difficulty (Easy, Medium, Hard). From easy to hard the enemies fire more often, projectiles move faster, and more enemies appear. The difficulty will increase the players score.

### Cheat Mode

If the user enables Cheat Mode, he will be able to take damage while playing. He will also be granted an unlimited amount of bombs. This will disable the ability to be placed on the High Score when the user wins.

### AI

There will be a few different types of AI.

* Asteroids - Cannot be destroyed and will slowly move.

* Mines - Can be destroyed and will blow up if the players comes close enough.

* Basic Ships - Can be destroyed, will slowly move in a straight line, and shoot in a straight line.

* Special Ships - Can be destroyed, will have different movement and shooting patterns like

   Move in a group formation.

   Shoot homing missiles.

   Move rapidly up and down.

   Extra Health

* Boss - Will stay on the right side of the screen and have special aiming patterns. Will have a lot of health.