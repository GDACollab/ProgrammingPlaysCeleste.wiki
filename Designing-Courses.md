This is a way to create goals for each level.

WARNING: THIS IS HIGHLY EXPERIMENTAL. I'VE ONLY SORTA-KINDA TESTED THIS OUT ON FORSAKEN CITY. TRY THIS AT YOUR OWN RISK.

Before we begin, you're probably going to want [Ahorn installed](https://github.com/CelestialCartographers/Ahorn).

Here's how to do it. Go to the `courses` folder. Create a filename based on the level's filename.

So Forsaken City, it's `1-ForsakenCity.txt`. For the Intro, it's `0-Intro.txt`. For Old Site, it's `2-OldSite.txt` (You can also do this with B-sides and C-sides, just add the appropriate H or X to indicate the side).

Then, open up the level in Ahorn. From the start, all the way until the end, type in each of the screen names you want the player to progress through, followed by a newline.

So for Forsaken city, the path I gave was:

```
lvl_1
lvl_2
lvl_3
lvl_4
lvl_3b
lvl_5
lvl_6
lvl_6a
lvl_6b
lvl_6c
lvl_7
lvl_8
lvl_8b
lvl_9
lvl_9b
lvl_10
lvl_11
lvl_12
lvl_12a
lvl_12z
```

That's it! When the player enters a new level, the mod will search for the appropriate course to provide goals for.