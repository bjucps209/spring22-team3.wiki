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
Room 0:1,2,3,4 //North,East,South,West what rooms it connects to. If there is no room in that direction the value is -1.

enemy,400,400,100,20,10,1 //enemy,x,y,health,damage,speed,scale

obstacle,300,350,20,2//obstacle,x,y,speed,scale

End

Room 1:-1,-1,0,-1 //in this case only the South path is open

enemy,300,200,30,10,20,2 //loc:(300,200),health:30,damage:10,speed:20,scale:2

obstacle,500,250,10,1 //loc:(500,250),speed:0,scale:1. Since speed is 0, this obstacle will be a stationary obstacle.

End





***