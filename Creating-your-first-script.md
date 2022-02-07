Alright, you've installed the mod. Let's make a script.

First, go to the `ProgrammingPlaysCeleste/code` folder.

Next, you're going to want to pick a folder that your code will be stored in. On install, there are two folders: head, and feet. These are purely arbitrary divisions, and each script in each subfolder in the `code` folder is executed according to the `divisions.ini` file. 

For now, all we care about is that head controls the player's Left, Right, Jump, and Climb controls. Feet controls Up, Down, Jump, and Dash controls. I'm going to pick head, but you can pick whatever you want.

So, create a python script in your chosen folder. I've made `ProgrammingPlaysCeleste/code/head/samplescript.py`

Next, go to `ProgrammingPlaysCeleste/divisions.ini` and open that up. Set 
```ini
head = Random
feet = Random
```
to instead be
```ini
head = YourScriptName.py
```
or
```ini
feet = YourScriptName.py
```
depending on the folder where you placed your script.

Here's what my `.ini` file looks like:

```ini
[Input Divisions] ;Add division-NUMBER to create a comma separated list of input divisions and division-NUMBER-name to give the name of the folder to use.
division-1 = Left,Right,Jump,Climb
division-1-name = head
division-2 = Up,Down,Jump,Dash
division-2-name = feet

[Script Selection] ; Change to be "SCRIPTNAME.py" to load a relevant script in the named folder.
head = samplescript.py
feet = Random
; If set to true, then main.py will go through every possible combination of scripts
get-all-script-combos = false
```

Alright, now that we've configured Celeste to use our script every time, let's actually write some code!

Here's what I have for `samplescript.py`:
```python
def update(data, debug_print):
    debug_print(data)
    return "RC"
```

Okay, now run Everest!

If everything was set up, you'll notice that two windows pop up: One is python, the other is Celeste. When you actually start a level (like the intro or Forsaken City), you'll see the python printing text and the player moving to the right (and climbing any surfaces it touches). Congrats! Your script is set up!

The way this works is that the `main.py` file will load your python script according to the `.ini` file that we just modified. It will call your script's update function (every script should have one!) once per frame, and pass in a dictionary (the data parameter) and a printing function for you to use. It expects you to return a string, that has all the inputs you want to provide. Here are some possible inputs (your ability to use these will differ based on what folder your script is in):

* "U" - Up
* "D" - Down
* "L" - Left
* "R" - Right
* "J" - Jump
* "C" - Climb
* "X" - Dash

You can check out a more detailed example of code [here](https://github.com/GDACollab/ProgrammingPlaysCeleste/blob/master/code/head/samplescript.py).