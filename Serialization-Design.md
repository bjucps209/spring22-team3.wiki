## Format

To implement a saving function, this game will store its data from the level into a text file using the following format:

- Character
- Difficulty
- User-name
- Current Score
- Power-Up bar Threshold
- Primary Cooldown
- Ability Cooldown
- Time
- Number of Levels
- For each Level:
> - Number of Rooms
>  - For each Room: 
>>    - Room Position X Value
>>    - Room Position Y Value
>>    - Stairs? (true/false)
>>    - If Stairs:
>>>    - Stairs Position X Value
>>>    - Stairs Position Y Value
>>    - Number of Doors
>>    - For each Door:
>>>    - Direction
>>>    - X Value
>>>    - Y Value
>>    - Number of Obstacles
>>    - For each Obstacle:
>>>   - X Value
>>>   - Y Value
>>    - Number of Enemies
>>    - For each Enemy:
>>>   - Health
>>>   - Speed
>>>   - Damage
>>>   - Enemy id
>>>   - X Value
>>>   - Y Value
>>>   - Size
  - Player Health
  - Player Speed
  - Player Damage
  - Player Id
  - Player X Value
  - Player Y Value
  - Player Shield
  - Player FireCooldown
  - Player Room Coordinate X
  - Player Room Coordinate Y
  - Player Floor

Note: Each element is written using DataOutputStream.writeType(), reading is done with DataInputStream.readType()

## About Design

When the game saves, each object(i.e. enemy) will have its own save method that receives a PrintWriter to output its data into the save file. The save methods will be set up like a chain. When the save button is pressed, the current score and time will be saved, and then the level's save method will be called. That save method will then output the number of rooms and call the save function of each room. Each room will then save each enemy or obstacle. Finally, the player's data will be saved. 

When the game is loaded, the load function will read each individual line by using a BufferedReader to read each line. Using each line, the load method will build the level starting with each room and its enemies. 

## Links

[Sample Save File](https://github.com/bjucps209/spring22-team3/blob/main/microwaveDungeon/src/Saves/SampleSave.txt)

### Code

[Game.java with implemented Save & Load Methods](https://github.com/bjucps209/spring22-team3/blob/main/microwaveDungeon/src/model/Game.java)

> [Level.java with implemented Save & Load Methods](https://github.com/bjucps209/spring22-team3/blob/main/microwaveDungeon/src/model/Level.java)

>> [room.java with implemented Save & Load Methods](https://github.com/bjucps209/spring22-team3/blob/main/microwaveDungeon/src/model/room.java)

> [player.java with implemented Save & Load Methods](https://github.com/bjucps209/spring22-team3/blob/main/microwaveDungeon/src/model/player.java)

*Note: Every relevant object(staircase, door, obstacle, and enemy) has its own saving method.

[Basic Serialization Unit Test](https://github.com/bjucps209/spring22-team3/blob/main/microwaveDungeon/src/SerializationUnitTest.java)

### Design Review
4/11/2022 - 8:30-8:45 PM Ryan Kuhn
- Format and Save methods look good
- Implement Load method and work on Unit Test.

***