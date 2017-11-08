Game Model ![](https://github.com/cps209SpaceAce/Space-Ace/blob/master/SpaceAce/ClassDiagram1.png?raw=true)
[Game Model code](https://github.com/cps209SpaceAce/Space-Ace/tree/master/SpaceAce/Model)

[Unit tests](https://github.com/cps209SpaceAce/Space-Ace/blob/master/SpaceAce/UnitTests/Model_tests.cs)
# Gamecontroller
* Controls the game state and handles user input sent from the window class
## Properties
* Base_speed - the speed to set all basic entities too.
* Current_Enemies - list of hostile entitys on the screen
* difficulty - holds the current diffuclty, is an enum type
* enemie_Que - a list holding the enemies yet to appear on the screen
* player - a reference to the player object
* player_fire - list of bullet objects created by the player
* level - enum holding the current level number 
* world - reference to a class to hold state data; this will probably be removed
* score - a int to hold the players current score
## Methods
* GameController - Creates an instance of GameController and sets the instance vars to the apropreate level
* Load - Loads a game state from disk
* Save - Saves the game state to disk
* Updatplayer - Passes the user input to the player via enum type
* UpdateWorld - Updates the location of every object in the world and check


# Levels
* class to handle creating the levels with correct difficulty
## Methods
* Level1 - Creates level 1
* Level2 - Creates level 2
* Level3 - Creates level 3


# Entity
* Class to handle moving across the screen and handle object destruction.
### Properties

* health - Entity hit points left
* hitbox - Area of collision
* loc - Point of x and y of Entity
* speed - Movement speed of Entity
### Methods

* Hit - Is called when entity is hit by something.
* UpdatePosition - Updates the entity position based on type


# Astroid
* moves across the screen in a straight line

# AI
* Class that controls firing (making bullet objects) and movement
### Properties

* FlightPath - holds an enum type that determins the pattern of flight

# Formation
* Class that flies in special patterns

# Tracker
* Class that tracks the players movement and only fires directly at the player
### Properties

* target - a reference to the another entity being targeted

# Boss
* Class to control the behavior of a boss
# Powerup
* Class to move accros the screen and give the player a powerup for destroying
# Player
* Class to control player movment based on user input and keep track of lives as well as created bullet objects
### Methods
* Powerup - Activates the power when the user presses 'z'

### Properties

* bombs - int number of bombs left
* lives - int number of lives left
* powerup - enum type of powerup the player has

### Methods
* Fire - creates bullet object
* Activate_powerup - use power up
* DropBomb - use bomb
* up - move up
* down - move down
* left - move left
* right - move right
* updateposition - Update position



# Bullet
* Entity that does damage to other entities
### Properties
* ID - Hold
### ID
## Tracking
### target

# Difficulty
* Enum value of difficulties 

Easy, Medium,Hard
# Pattern
* Enum value of type of movement 

Straight, Sin, Cos, Tan
# ID
* Enum value to show who shot the bullet

Friendly, Hostile
# PlayerAction
* Enum value of the player's action

Up, Down, Left, Right, Fire, Bomb, Powerup
# Level
* Enum value the level

Level_1, Level_2, Boss
# Powerup
* Enum value of the type of powerup

Power, ...































