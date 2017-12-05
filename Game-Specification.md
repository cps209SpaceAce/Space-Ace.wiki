
# Game Specification

Overview
---
Space Ace is a Side-Scroller Space Shooter where you must kill and survive until the end of the level. You can fly around as enemies fly toward you from the right. You can shoot the enemies and destroy them, but they can also shoot (or run into) you. The player will lose a life every hit he takes. Hit or shoot Power Ups to get a boost. Make it through 2 levels and beat the boss to win. The more bombs and lives the player has at the end of a game will increase his score.

Gameplay
---
### Menus
Title Menu
* You can choose a ship skin, set the difficulty level, start a new game, or load the last save. And get to other menus from here.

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
* 'ESC' will open the pause menu.

### Levels and Level Progression

There will be 2 levels and a boss in the game. When the player selects new game it will start him at the beginning of Level 1. If the player survives the whole level (15 Secs), he will continue to the next Level after a short transition. After 2 Levels the boss will appear and the player must kill the boss to be able to win the game. When the player wins or loses all of his lives, the game will end, and the player will be prompted to enter his name for the High Score screen.

### Scoring

Scoring if based on how many kills the player gets,how many bombs and lives are left at the end of each level, what difficulty it is on.

The top players will be recorded on the High Score Page.

| Event        | When           | Points |
| ------------- |:-------------:| -----:|
| Kill| on kill | 50 * Difficulty Bonus|
| Lives| At end of level| Lives Left * 300 * Difficulty Bonus|
| Bombs| At end of level| Bombs Left * 250 * Difficulty Bonus|
| Win| At end of game | + 1000|

| Difficulty        | Bonus|
| ------------- |:-------------:|
|Easy|   Score * 1.0|
|Medium| Score * 1.2|
|Hard|   Score * 1.5|

### Difficulty Levels

There will be 3 levels of Difficulty (Easy, Medium, Hard). From easy to hard the enemies fire more often and different enemies appear. The difficulty will increase the players score.

### Cheat Mode

If the user enables Cheat Mode, he will be able to take damage while playing.

### AI

There will be a few different types of AI.

|Type| Notes|
| ------------- |:-------------:|
|Asteroids|Life is based on size and will slowly move.|
|Mines|Can be destroyed and will track the player.|
|Basic Ships|Can be destroyed, will slowly move in a straight line, and shoot in a straight line.|

|Special Ships - Type| Notes|
| ------------- |:-------------:|
|Special Ships|Can be destroyed, will have different movement and shooting patterns like|
|Sin|Move up/down a little and shoots.|
|Cos|Move up/down a lot and shoots.|
|Tracker|Tracks the player and shoots at the player.|

|Boss Type| Notes|
| ------------- |:-------------:|
|Boss|3 Types based on current difficulty.|
|Easy|First it shoots and move forward to try to hit the player randomly. Then tracks the player and does the same.|
|Medium|First tracks and shoots at the player. Then speed up the attacks and build asteroid walls.   |
|Hard|Moves in a figure eight and shoots at the player.|

### Power Ups

* Extra Life - Adds a life.
* Extra Bomb - Adds a bomb.
* Invincibility - Can not take damage.
* Speed - Ship moves faster.

Only can have one of the bullet power up at a time.

* Rapid Shot - Faster shooting
* Tri-Shot - 3 Spread Shoot
* Hex-Shot - 2 Curving bullets