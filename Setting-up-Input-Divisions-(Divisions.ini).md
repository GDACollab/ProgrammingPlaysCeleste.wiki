The divisions.ini file is a way of divvying up allowed script inputs to different folders.

Here's what the division.ini file looks like:
```ini
[Input Divisions] ;Add division-NUMBER to create a comma separated list of input divisions and division-NUMBER-name to give the name of the folder to use.
division-1 = Left,Right,Jump,Climb
division-1-name = head
division-2 = Up,Down,Jump,Dash
division-2-name = feet

[Script Selection] ; Change to be "SCRIPTNAME.py" to load a relevant script in the named folder.
head = Random
feet = Random
; If set to true, then main.py will go through every possible combination of scripts
get-all-script-combos = false
```

## Input Divisions
The [Input Divisions] category lists all of the possible input divisions and their folder names. You can add more input divisions by writing
```ini
division-NUMBER = comma,separated,input,list (Left,Right,Up,Down,Jump,Climb,Dash)
division-NUMBER-name = FolderName
```
And for that input division, python will load scripts from the folder ProgrammingPlaysCeleste/code/FolderName based on [Script Selection] and filter their update() function's return statements based on the comma separated input list.

## Script Selection
This sets the script to get input to read from. Use Random to select a random script each time, or use ScriptName.py to select the script FolderName/ScriptName.py

get-all-script-combos is if you want to go through ALL possible combinations of scripts every time you restart the game (set = true). Use Ctrl+F10 to reload the game and reset the level quickly.