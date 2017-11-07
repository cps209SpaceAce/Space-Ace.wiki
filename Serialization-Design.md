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

`[enemies]`</br>
`asteroid,100,30,20                     ;ENEMY TYPE, HEALTH, X position,Y position           `
`[end]`
`[queuedEnemies]`
`asteroid,100,30,20                     ;ENEMY TYPE, HEALTH, X position,Y position`
`[end]`
`[playerBullets]`
`30,20                                  ;X position, Y position`
`[end]`
`[powerUp]`
`invisiblast,30,20`
`[enemyBullets]`
`30,20"`
`[end]`
`[player]`
`unnamed,100,0,0,none`
`[end]`
`[defaults]`
`0,DEFAULTSPEED,0`
`[end]`


