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

Note: Formation type AIs will also include their FlightPath instance variable

Data will be saved into a file named "SaveData.txt".

Example format for a SaveData.txt file:

[enemies]
asteroid,100,20,30                     ;ENEMY TYPE, HEALTH, X position,Y position
formation,100,22,50,SinWave            
[end]
[queuedEnemies]
asteroid,100,35,1700                   ;ENEMY TYPE, HEALTH, X position,Y position
[end]
[playerBullets]
30,22                                  ;X position, Y position
[end]
[enemyBullets]
56,20
[end]
[powerUps]
Extra Life, 54, 43
[player]
Player Name,20,20,3,Phantom Drive


