## Allowed Inputs
These are all of the allowed inputs that the mod will accept from python scripts:

* "U" - Up
* "D" - Down
* "L" - Left 
* "R" - Right
* "J" - Jump
* "C" - Climb
* "X" - Dash

## The Dictionary
This is a breakdown of all the data dictionary passed to script.

Of important note, the way Celeste stores coordinates is... unique. In terms of in-game units, lesser Y values are actually further
up. So a y-value of -100 is higher up on the screen than a y-value of 0. Just something to keep in mind:

* time: A float that represents the in-game time.
* player: This is a dictionary that stores information about the player.
  * position: An array of length 2 that stores the [X position, Y position] of the player.
  * size: An array of length 2 that stores the [Hitbox width, Hitbox height] of the player.
  * speed: An array of length 2 that stores the [X speed, Y speed] of the player.
  * onGround: A boolean that tells you whether or not the player is currently on the ground.
  * jumpTimer: A float that tells you whether or not you are currently jumping (if > 0.0), and how long you can continue to hold the jump button for (if > 0.0).
  * wallJump: A float that tells you if you are facing a wall. -1 means you are next to a left wall, 1 means you are a right wall, and 2 means you are somehow colliding with both (if you somehow can manage that).
  * stamina: A float that tells you how long you can climb for before you lose grip.
  * currentState: A string that tells you what the player is currently doing. There are quite a few, but here are some worth mentioning:
    * Player.StNormal: Normal.
    * Player.StClimb: Player is climbing.
    * Player.StDash: Player is dashing.
    * Player.StSwim: Player is swimming.
    * Player.StIntro...: Player is currently in an intro or respawning.
  * dead: A boolean that tells you whether or not the player is dead.
* levelData: A dictionary that stores information about the current screen (also called levels in the game's code)
  * name: A string storing the name of the level/screen.
  * solids: A 2D array that stores the [X position, Y position] for all of the level's solid tiles (tiles that you can stand on, climb, etc). This key-value pair will only exist when a screen/level loads or when the player transitions to a new level. You can verify that this key exists if the level name is different from the past frame's level name.
  * tileSize: An array of length 2 that stores the [Hitbox width, Hitbox height] for each tile.
  * levelSize: An array of length 2 that stores the [Width, Height] of the level with in-game units.
  * levelOffset: An array of length 2 that stores the [X position, Y position] of the level. You can subtract this from any position to get that position in local space.
  * goal: An array of length 2 that stores the [X position, Y position] for where ProgrammingPlaysCeleste thinks the next screen is. This only works in the Forsaken City level and is also probably entirely optional. Maybe.
  * platforms: An array of dictionaries that stores platform data. Platforms are different from solids in that they can move or be one way. Each dictionary is as follows:
    * position: An array of length 2 that stores the [X position, Y position] of the platform.
    * size: An array of length 2 that stores the [Hitbox width, Hitbox height] of the platform.
    * type: A string that stores the type of platform.
    * target: This key-value pair only exists if the type of the platform is a ZipMover (a traffic light in the Forsaken City level). This contains the [X position, Y position] of where the ZipMover will move on activation.
  * hazards: An array of dictionaries that store hazard data. Hazards are objects that will kill you on collision. Each dictionary is as follows:
    * position: An array of length 2 that stores the [X position, Y position] of the hazard.
    * size: An array of length 2 that stores the [Hitbox width, Hitbox height] for each hazard.
  * entities: An array of dictionaries that stores entity data. Entities are miscellaneous objects not covered by solids, hazards, or platforms, and they can be things like: Springs, Dash Refills, or Strawberries. Each dictionary is as follows:
    * position: An array of length 2 that stores the [X position, Y position] of the entity.
    * size: An array of length 2 that stores the [Hitbox width, Hitbox height] for each entity.
    * type: A string that stores the type of the entity.
    * winged: A boolean that only exists if the type of the entity is a Strawberry, that indicates if the Strawberry has wings.