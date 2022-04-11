# Microwave Dungeon Detailed Design

## Game Object Model Design

***

## Serialization Design

To implement a saving function, this game will store its data from the level into a text file using the following format:

- Current Score
- Time
- Number of Levels
- For each Level:
> - Number of Rooms
>  - For each Room: 
>>    - Room id
>>    - Room Position X Value
>>    - Room Position Y Value
>>    - Stairs? (true/false)
>>    - If Stairs:
>>>    - Stairs Position X Value
>>>    - Stairs Position Y Value
>>    - Number of Obstacles
>>    - For each Obstacle:
>>>   - X Value
>>>   - Y Value
>>    - Number of Enemies
>>    - For each Enemy:
>>>   - Enemy id
>>>   - X Value
>>>   - Y Value
>>>   - Health
>>>   - Speed
>>>   - Damage
>>>   - Size
### Player
  - Player Health
  - Player X Value
  - Player Y Value
  - Player Damage
  - Player Room Coordinate X
  - Player Room Coordinate Y
  - Player Floor

Note: Each element or value will be separated by an indent.

When the game saves, each object(i.e. enemy) will have its own save method that receives a DataOutputStream to output its data into the save file. The save methods will be set up like a chain. When the save button is pressed, the current score and time will be saved, and then the level's save method will be called. That save method will then output the number of rooms and call the save function of each room. Each room will then save each enemy or obstacle. Finally, the player's data will be saved. 

When the game is loaded, the load function will read each individual line by using the readInt/readUTF methods. Using each line, the load method will build the level starting with each room and its enemies. 

[Sample Save File](https://github.com/bjucps209/spring22-team3/blob/main/microwaveDungeon/src/Saves/SampleSave.txt)

[Basic Serialization Unit Test](https://github.com/bjucps209/spring22-team3/blob/main/microwaveDungeon/src/SerializationUnitTest.java)

***

## High Scores Design

### Overview
The High Score design will have two classes:
* Score class - contains the information for each entry (name & score) 
* ScoreList class - contains the methods and functions for the list as a whole.

### File Format
* The high scores will be stored in a .txt file which will contain a name and a score for each entry.

### Sample High Score File
```
JJ|2100
Paul|1920
StarBoi29|1500
asdf1234|850
NinjaNurse2004|500
```

## Links
### Scoring
- [Scores File](https://github.com/bjucps209/spring22-team3/blob/main/microwaveDungeon/src/model/Scores.java)
- [ScoreList File](https://github.com/bjucps209/spring22-team3/blob/main/microwaveDungeon/src/model/ScoreList.java)

### Unit Tests
- [ScoreTest](https://github.com/bjucps209/spring22-team3/blob/main/microwaveDungeon/src/model/ScoresTest.java)

***

## Level Builder Design

### Overview
The Level Builder is going to have the main screen in the middle. 


On all the sides of the screen, there will be buttons to add a room in that particular direction. The max level size will be 5x5. The user will be able to set the starting room.
He will be able to place enemies and obstacles in the room that he is currently viewing. He will be able to change speed, health, and damage of the enemy. He will also be able to change the scale of the enemy or obstacle. He will be able to put stairs in any room to go to the next level.
### File Format
The level will be stored in a .txt file. The rooms will have an id with a x and y coordinate. 
```
Room-0-0,0 //room-id-x and y coordinate

enemy,1,400,400,100,20,10,1,0 //enemy,id,x,y,health,damage,speed,scale,roomId

obstacle,2,300,350,0,0,20,2,0//obstacle,id,x,y,health,damage,speed,scale,roomId

End

Room-1-0,1 //id:1-x:0,y:1 this is above Room 0

enemy,1,300,200,30,10,20,2,1 //id:1,loc:(300,200),health:30,damage:10,speed:20,scale:2,roomId:1

obstacle,2,500,250,0,0,10,1,1 //id:2,loc:(500,250),health:0,damage:0,speed:0,scale:1,roomId:1. Since speed is 0, this obstacle will be a stationary obstacle. Damage and health are also 0 since it is an obstacle

start,3,300,400,0,0,0,0,1 //id:3,loc(300,400),roomId:1,only the location, entityId, and roomId apply. 

End

Room-2-0,2 //id:2-x:0,y:2 this is above Room 1

staircase,1,300,400,0,0,0,0,2 //id:1,loc(300,400),roomId:2,only the location, entityId, and roomId apply. 

End
```
### Links to code
[LevelData.java](https://github.com/bjucps209/spring22-team3/blob/main/microwaveDungeon/src/model/LevelData.java)

[Room.java](https://github.com/bjucps209/spring22-team3/blob/main/microwaveDungeon/src/model/room.java)

[entity.java](https://github.com/bjucps209/spring22-team3/blob/main/microwaveDungeon/src/model/entity.java)
### Design Review
4/8/2022 - 11:50-12:20 PM Mr. Taylor
Revisions
- Load the room using the x and y coordinate (partially complete)










***