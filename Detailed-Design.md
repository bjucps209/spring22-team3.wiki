# Microwave Dungeon Detailed Design

## Game Object Model Design

***

## Serialization Design

To implement a saving function, this game will store its data from the level into a text file using the following format:

- Current Score
- Time
### Level
 - Number of Rooms
  - For each Room: 
>    - Room id
>    - Room Position X Value
>    - Room Position Y Value
>    - Boolean isCurrentRoom
>    - Number of Obstacles
>    - For each Obstacle:
>>   - X Value
>>   - Y Value
>    - Number of Enemies
>    - For each Enemy:
>>   - Enemy id
>>   - X Value
>>   - Y Value
>>   - Health
>>   - Speed
>>   - Damage
### Player
  - Player Health
  - Player X Value
  - Player Y Value

Note: Each element or value will be separated by an indent.

***

## High Scores Design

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

enemy,1,400,400,100,20,10,1 //enemy,id,x,y,health,damage,speed,scale

obstacle,2,300,350,20,2//obstacle,id,x,y,speed,scale

End

Room-1-0,1 //id:1-x:0,y:1 this is above Room 0

enemy,1,300,200,30,10,20,2 //id:1,loc:(300,200),health:30,damage:10,speed:20,scale:2

obstacle,2,500,250,10,1 //id:2,loc:(500,250),speed:0,scale:1. Since speed is 0, this obstacle will be a stationary obstacle.

End
```
### Links to code
[LevelData.java](https://github.com/bjucps209/spring22-team3/blob/main/microwaveDungeon/src/model/LevelData.java)

[Room.java](https://github.com/bjucps209/spring22-team3/blob/main/microwaveDungeon/src/model/room.java)

[entity.java](https://github.com/bjucps209/spring22-team3/blob/main/microwaveDungeon/src/model/entity.java)








***