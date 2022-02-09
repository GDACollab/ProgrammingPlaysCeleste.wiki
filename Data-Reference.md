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
up. So a y-value of -100 is higher up on the screen than a y-value of 0. 

The positions provided should also all be centered, with maybe a few exceptions. I'd check in [debug mode](https://github.com/GDACollab/ProgrammingPlaysCeleste/wiki/Pro-Debugging-Tips) just to be sure what positions are and aren't centered.

Here's the actual layout of the dictionary:

```javascript
{
  "time": float, //Represents the in-game time.

  "player": { //Dictionary that stores information about the player.

    "position": float[2], // Stores the [X position, Y position] of the player.

    "size": float[2], //Stores the [Hitbox width, Hitbox height] of the player.

    "speed": float[2], //Stores the [X speed, Y speed] of the player.

    "onGround": bool, //Tells you whether or not the player is currently on the ground.

    "jumpTimer": float, //Tells you whether or not you are currently jumping (if > 0.0), and how long you 
                       // can continue to hold the jump button for (if > 0.0).

    "wallJump": float, //Tells you if you are facing a wall. -1 means you are next to a left wall, 
                       // 1 means you are a right wall, and 2 means you are somehow colliding with 
                       // both (if you somehow can manage that).

    "stamina": float, //Tells you how long you can climb for before you lose grip.

    "currentState": string, // A string that tells you what the player is currently doing. There are 
                            // quite a few, but here are some worth mentioning:
                            /* 
                             * Player.StNormal: Normal.
                             * Player.StClimb: Player is climbing.
                             * Player.StDash: Player is dashing.
                             * Player.StSwim: Player is swimming.
                             * Player.StIntro...: Player is currently in an intro or respawning.
                             */

    "dead": bool //Tells you whether or not the player is dead.
  },

  "levelData": { // A dictionary that stores information about the current screen 
                 // (also called levels in the game's code)

    "name": string, //Stores the name of the level/screen.

    "solids": float[][2], // A 2D array that stores the [X position, Y position] for all 
                          // of the level's solid tiles (tiles that you can stand on, climb, etc).
                          // This key-value pair will only exist when a screen/level loads or when 
                          // the player transitions to a new level. You can verify that this key 
                          // exists if the level name is different from the past frame's level name.

    "tileSize": float[2], //Stores the [Hitbox width, Hitbox height] for each tile.

    "levelSize": float[2], //Stores the [Width, Height] of the level.

    "levelOffset": float[2], //Stores the [X position, Y position] of the level. You can subtract 
                             // this from any position to get that position in local space.

    "goal": float[2], //Stores the [X position, Y position] for where ProgrammingPlaysCeleste thinks 
                      // the transition to the next screen is, and thus, where it thinks you want to go.
                      // This only works in the Forsaken City level and is also probably entirely optional
                      // if you're clever enough. I recommend using it, though. Will be [0, 0] if ProgrammingPlaysCeleste
                      // cannot create a goal. Will be set to "end" if you're at the last screen of Forsaken City.

    "end": float[2], // Stores the [X position, Y position] for where ProgrammingPlaysCeleste thinks
                     // the end of the chapter is, in coordinates. This should work on all levels.
                     // Will be set to 0 if ProgrammingPlaysCeleste cannot find the end screen.

    "platforms": [{ // Stores platform data. Platforms are different from solids in that 
                    // they can move or be one way. Each dictionary is as follows:

      "position": float[2], //Stores the [X position, Y position] of the platform.

      "size": float[2], //Stores the [Hitbox width, Hitbox height] of the platform.

      "type": string, //Stores the type of platform.

      "target": float[2] // This key-value pair only exists if the type of the platform is a ZipMover 
                         // (a traffic light in the Forsaken City level). This contains the 
                         // [X position, Y position] of where the ZipMover will move on activation.

    }, ...],

    "hazards": [{ // Stores hazard data. Hazards are objects that will kill you on collision.
                  // Each dictionary is as follows:
      
      "position": float[2], //Stores the [X position, Y position] of the hazard.

      "size": float[2] //Stores the [Hitbox width, Hitbox height] for each hazard.

    }, ...],

    "entities": [{ //Stores entity data. Entities are miscellaneous objects not covered by solids, 
                   // hazards, or platforms, and they can be things like: Springs, Dash Refills, or 
                   // Strawberries. Each dictionary is as follows:

      "position": float[2], //Stores the [X position, Y position] of the entity.

      "size": float[2], //Stores the [Hitbox width, Hitbox height] for each entity.

      "type": string, //Stores the type of the entity.

      "winged": bool // Only exists if the type of the entity is a Strawberry,
                     // that indicates if the Strawberry has wings.

    }]
  }
}
```