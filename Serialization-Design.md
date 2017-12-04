Link to corresponding code:
* [GameController](https://github.com/cps209SpaceAce/Space-Ace/blob/master/SpaceAce/Model/GameController.cs)
* [Unit tests](https://github.com/cps209SpaceAce/Space-Ace/blob/master/SpaceAce/UnitTests/SaveLoadTests.cs)

The load file contains the following information:
* Enemies on screen and each of their types, their health, and location.
* Name of player and player's location, lives left, current power-up, and flags.
* Player's bullets and their locations and types.
* Current level.
* Current score.
* Speed.

_Note: Formation type AIs will also include their FlightPath instance variable_

Data will be saved into a file named "**SaveData.txt**".
Example format for a SaveData.txt file (Based on SaveManager Unit Tests)

[defaults]<br>
Level_1,200,0,15.5099999999997,False<br>
[end]<br>
[player]<br>
640,740,Empty,3,3,True,260.29,False,player2.png,False,False,False,True,False<br>
[end]<br>
[playerBullets]<br>
bullet,normal,9830,730<br>
bullet,normal,9635,750<br>
[end]<br>
[enemies]<br>
powerup,451,598,TripleShot<br>
asteroid,3,88,112<br>
formation,304,385.07089931583,Sin<br>
asteroid,7,412,570<br>
asteroid,1,520,448<br>
formation,628,123.840734910343,Sin<br>
powerup,952,251,ExtraSpeed<br>
[end]<br>


At the end of retreaving the data from the file, the Save() function returns a GameController class with the
updated information to replace the current one.

# ISerilizable:
The Entity class implements the ISerializable interface, meaning that every object inheriting from entity must have a Serialize() method that returns a string that consists of all of the objects save-able componenets.

Within the Entity class there is a static factory method called Deserialize() that takes in a string sequence(from the file reader) and deciphers it to create the object specified by the string sequence.