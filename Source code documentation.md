# C++ source files

Source files are in multiple directories. Header files follow the same structure as source files, but they are in the `include` directory.

## Root directory
* [main.cpp](https://github.com/Open-Typer/Open-Typer/wiki/main.cpp)
* opentyper.cpp
* levelsummary.cpp
* simplecolordialog.cpp
* paperconfigdialog.cpp
* timedialog.cpp

## core
* configfile.cpp
* utils.cpp
* net.cpp
* packs.cpp
* language.cpp

## widgets
* inputlabel.cpp
* languagelist.cpp

## updater
* updater.cpp
* updaterdialog.cpp

## options
* optionswindow.cpp
* behavior.cpp
* keyboard.cpp
* customization.cpp

## packEditor
* packeditor.cpp
* packselector.cpp
* packview.cpp

# Qt UI files

UI files follow the same structure as C++ source files. They are used by C++ source files.

# Resources

## res.qrc
Contains built-in lesson packs, images and translation files (see the `res` and `lang` directories).

## light-theme/light-style.qrc
Contains light theme style sheet and icons (from QDarkStyle).

## dark-theme/dark-style.qrc
Contains dark theme style sheet and icons (from QDarkStyle).
