Game Model ![](https://github.com/cps209SpaceAce/Space-Ace/blob/master/diagram/ClassDiagram1.png?raw=true)

# Gamecontroller: Controls the game state and handles user input sent from the window class
## instance vars and proporties
* Base_speed: the speed to set all basic entities too.
* Current_Enemies: list of hostile entitys on the screen
* difficulty: holds the current diffuclty, is an enum type
* enemie_Que: a list holding the enemies yet to appear on the screen
* player: a reference to the player object
* player_fire: list of bullet objects created by the player
* level: enum holding the current level number 
* world: reference to a class to hold state data; this will probably be removed
* score: a int to hold the players current score
## Methods
* GameController: creates an instance of GameController and sets the instance vars to the apropreate level
* Load: Loads a game state from disk
* Save: saves the game state to disk
* Updatplayer: passes the user input to the player via enum type
* UpdateWorld: updates the location of every object in the world and check
*


# Entity
* INFO
### Properties
* health - Entity hit points left
* hitbox - Area of collision
* loc - Point of x and y of Entity
* speed - Movement speed of Entity
### Methods
* Entity - Constructor
* Hit - Is called when entity is hit by something.
* UpdatePosition - Updates the entity position based on type

# Astroid
# AI
### FlightPath
## Formation
## Tracker
### target

# Bullet
### ID
## Tracking
### target
# Boss
# Powerup
# Player
### bombs
### lives
### powerup































