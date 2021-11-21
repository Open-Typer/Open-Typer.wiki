# main.cpp

Contains the main function, which:
* checks for recent updates (if the program was recently updated, it removes the old version and renames the executable)
* sets the window icon
* maximizes the window
* shows the main window (see opentyper.cpp)

## Command line arguments
Command line arguments are only used by the updater (see updater/updater.cpp) right now.

The only argument is the old executable name. The main function uses it to remove the old executable after an update.
