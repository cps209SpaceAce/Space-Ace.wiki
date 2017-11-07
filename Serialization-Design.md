Link to corresponding code:
* [GameController](Space-Ace/SpaceAce/Model/GameController.cs)
* [Unit tests](Space-Ace/SpaceAce/UnitTests/SaveLoadTests.cs)

The load file contains the following information:
* Enemies left in list that have not been created and each of their types, their health, and location.
* Enemies on screen and each of their types, their health, and location.
* Player's bullets and their locations.
* Enemy's bullets and their locations.
* Power ups on screen (if there are any), their location and type
* Name of player and player's location, lives left, current power-up.
* Current level.
* Current score.
* Speed.

_Note: Formation type AIs will also include their FlightPath instance variable_

Data will be saved into a file named "**SaveData.txt**".
Example format for a SaveData.txt file (Based on SaveManager Unit Tests)

[enemies]
<br>asteroid,100,30,20        
[end]<br>
[queuedEnemies]<br>
asteroid,100,30,20<br>
[end]<br>
[playerBullets]<br>
30,20<br>
[end]<br>
[enemyBullets]<br>
30,20<br>
[end]<br>
[powerUp]<br>
invisiblast,30,20<br>
[end]<br>
[player]<br>
unnamed,100,0,0,none<br>
[end]<br>
[defaults]<br>
0,DEFAULTSPEED,0<br>
[end]<br>

At the end of retreaving the data from the file, the Save() function returns a GameController class with the
updated information to replace the current one.
