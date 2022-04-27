# Overview
The Level Builder is going to have the main screen in the middle. 


On the left and right side of the screen, there will be buttons to add a room in that particular direction. The max level size will be 1x5. 
He will be able to place enemies and obstacles in the room that he is currently viewing. He will be able to change speed, health, and damage of the enemy. He will also be able to change the scale of the enemy or obstacle. He will be able to put stairs in any room to go to the next level. He will be able to load and change a level that was saved to the level directory.
### File Format
The level will be stored in a .txt file. The rooms will have an id with a x and y coordinate. Then under a room will be the entities in that specific room. The end of a room is signaled by an "End" line. The end of a room is signaled by an empty line.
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
- Load the room using the x and y coordinate (complete)










***