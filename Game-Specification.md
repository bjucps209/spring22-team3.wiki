# Microwave Dungeon Game Specification

## Game Details
### Game Play

On opening the game, the story is presented along with a host of microwavable food-themed characters to choose from. Next, the player appears in a room in the microwave, and the fun begins.

Each room in the dungeon will have a varied number and types of enemy "waves", and of varying difficulty based on the player's selected difficulty. The objective of the game is to get to the end of the dungeon without dying. There will be multiple rooms for the player to get through, once the player finds the staircase in one of the rooms, the player can advance to the next level.

### Controls
WASD as basic movement keys (up, left, down, right respectively). Shift triggers a special ability (I. e. evade, or railgun). Left clicking will have your character shoot projectiles towards wherever the cursor is. Shooting initially has a cooldown of 1 second. 

### Save system
At any point in the game, the player will be able to save the game and quit. This is made possible by a pause function that opens a menu enabling the user to resume, save, quit to the main menu, or quit to the desktop. On starting the game the player will simply click "Load Save" and be able to start where they left off. 

### Power ups
At the end of each wave/level, the player may choose one of the following powerups: +health (recovers or raises the player's health), +fire-rate(improves the player's fire-rate by cutting the cooldown in half), and +mobility (improves the players base speed and evade)

### Scoring
What goes into the score*

### Cheats
Outside of the Pane in the bottom-right corner, there will be an invisible button that when clicked will enable invincibility. With this in effect, the player will have infinite health.

### Characters

Different Characters include:

* Hot Pocket

* Instant Ramen

* Mac & Cheese

* Left-over Pizza

### Special abilities
On starting the game there will be a list of special abilities to choose from:

* Evade (Dash forward with temporary damage immunity: 5s cooldown)

* Magic missiles (Homing projectiles: 10s cooldown)

* Rail gun (Powerful beam that destroys everything in its path: 40s cooldown)

* Pepperoni shield (A shield that repels projectiles: lasts 6 seconds w/ 20s cooldown)

### Enemies
There will be a few types of enemies to fend off as you move through the dungeon:
* Microwaves: Small enemies, low health, moderate speed, low damage, melee or ranged attacks.

* Waves: Moderate size, moderate health, moderate speed, moderate damage, melee or ranged.

* Macro waves: Large size, high health, low movement speed, high damage, melee or ranged.

Over time, depending on the difficulty levels, these enemies will be upgraded with higher stats & attributes

For enemy behavior, melee enemies will constantly approach the player if the player is close enough and inflict damage upon impact. Ranged enemies will try to keep a distance away from the player as it shoots at the player.

## Levels

### Difficulty

* Warm it up! (Easy difficulty): fewer enemies with lower health, player attacks have increased damage, more player health

* Getting a bit toasty! (Medium difficulty): a few more enemies with higher damaging attacks and increased health, player health decreased

* Now we're cookin'! (Hard difficulty): Lots of enemies with high damage, and greater health.

* NUKE IT! (Hardest difficulty): A lot of enemies with high damage, high health, and the player has a significant health decrease.


## Technical Aspects
This game will be capable of running on a Windows 10 or Windows 11 system. This game will use a GUI to create a title screen that will allow the user to: start the game, select a difficulty, open a screen to show the user how to play, open an about screen, and quit the game.

## Level Designer
The level designer will be in the layout of a pane, with controls beside it. The controls can be used to spawn obstacles and enemies (which can be dragged and dropped). These player-created levels will be savable and played on their own. On opening the level designer, there will be a tutorial level already built that shows what is possible. 


## UML Diagram for classes

![Screenshot (41)](https://user-images.githubusercontent.com/89662943/163099479-40c846c2-60b6-42c0-9cdf-68c47b62ce66.png)

## Assets

### Title Screen
![alt text](https://github.com/bjucps209/spring22-team3/blob/main/microwaveDungeon/src/imgs/title3.gif)

### Characters
![alt text](https://github.com/bjucps209/spring22-team3/blob/main/microwaveDungeon/src/imgs/Legendary%20hotpocket.png) <br>
![alt text](https://github.com/bjucps209/spring22-team3/blob/main/microwaveDungeon/src/imgs/pizza.png) <br>
![alt text](https://github.com/bjucps209/spring22-team3/blob/main/microwaveDungeon/src/imgs/pixil-frame-0%20(3).png) <br>
![alt text](https://github.com/bjucps209/spring22-team3/blob/main/microwaveDungeon/src/imgs/pixil-frame-0%20(4).png) <be>

### Enemies

![alt text](https://github.com/bjucps209/spring22-team3/blob/main/microwaveDungeon/src/imgs/microwave.gif)

### Backround/Obstacle/Staircase
![alt text](https://github.com/bjucps209/spring22-team3/blob/main/microwaveDungeon/src/imgs/room.png) <br>
![alt text](https://github.com/bjucps209/spring22-team3/blob/main/microwaveDungeon/src/imgs/pixil-frame-0%20(2).png) <br>
![alt text](https://github.com/bjucps209/spring22-team3/blob/main/microwaveDungeon/src/imgs/staircase.png) <br>

### Sound
[Sound Assets](https://github.com/bjucps209/spring22-team3/tree/main/microwaveDungeon/src/audio)

***