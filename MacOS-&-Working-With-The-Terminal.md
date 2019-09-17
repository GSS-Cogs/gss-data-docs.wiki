
## MacOS & Working With The Terminal

The following is a quick summary of some useful day-1 info for using OSX (the mac operating system, version 10) as well as some common command line functions.

This is provided as an initial reference source only and is in no way intended to be exhaustive.

## Basic UI

* Clicking with two fingers (literally touching each other) is alt-click - the MAC equivalent of right mouse click on windows.

* Hold alt-click and up or down will scroll any given windows (like a mouse wheel).

* If ever in doubt, `Lauchpad` will be on your taskbar and can open any installed software.

* If you want to move your taskbar to another screen. Mouse over the centre of that screen and smoothly pull your pointer
straight down to the bottom of that screen.

* Finder is your standard file/directory viewer (file explorer on Windows), it's typically located in the bottom left of your
screen. You can drag directories directly to the left-hand favourite menu as needed.

* Once a program is running it'll appear on your task bar, use a two-fingered click to pin it here for easy startup.

* OSX supports multi-desktops by default. If you put 3 fingers on the trackpad (or on your mouse) and push up you can orgnise more
than one desktop layout and move different apps/windows to different desktops - 3 fingered on the trackpad/mouse left or right scrolls between them
in a marquee like way.

## Terminal

The command prompt on OSX is referred to as terminal. You'll spend a lot of time here - pin it.

| Command | What it does
| --------------------------- | ---------------------------------
| ls    |  list contents of a directory
| ls -l |  more detailed listing of contents of directory
| ls -a |  list contents of a directory including hidden files
| cd "NAME" | change directory to the directory named "NAME"
| cd .. | go back/up one level in your directory structure
| pwd | prints your full current path to screen
| cd~ | cd to $HOME ($HOME is an environment variable, usually `/Users/Yourname`)
| export THING="foo" | create an env variable. In this case $THING
| echo $THING | view an environment variable, in this case $THING
| env     |  lists all your environment variables
| chmod +x "myfile" | make the file "myfile" executable.

## Python Project Commands

Note - I'm using `atom` as my text editor of choice here, but if you have a
different preference substitute as needed.

| Command | What it does
| --------------------------- | ---------------------------------
| jupyter lab | Open a jupyter lab at the current directory (recommended).
| jupyter notebook |   Open a jupyter notebook at the current directory (not recommended, but will work)
| atom ./ | Open the current directroy as a project in atom.
| atom ./myfile.py | Open a python file in atom.
| pip freeze | List all installed python packages.

### Grep

There are *far* too many useful and powerful shell commands to get into here, though it's
worth taking note of `grep` which allows you to filter command line output. For example:

* Try `pip freeze`
* Then try `pip freeze | grep pandas`


### Relative directory references

If you want to reference a file from your current directory you need to let the OS
know with `./`.

Example: To run `script.py` which was located in your current terminal directory, you
would run `python ./script.py`

The `./` effectively means "starting from where I am".

### Hidden files
Hidden files on OSX start with a period. So to open one from your current directory with (for example)
atom, you'd use `atom ./.my_hidden-file.txt`
