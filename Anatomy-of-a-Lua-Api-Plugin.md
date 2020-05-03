## Plugin-Location

A PYTHA-plugin is represented by a folder. The name of that folder is the display name of the plugin. For PYTHA to recognize a plugin, its folder must be located inside `PYTHA-Settings-Directory\plugins`, where PYTHA-Settings-Directory is the folder that you can access from PYTHA-Central. In a standard installation, its full path is `C:\Users\USERNAME\AppData\Roaming\PYTHA25.0`.

## Files

Inside the plugin-folder, you can typically find the following files:

### *.lua

These are the source files of the plugin. PYTHA initially loads all files with a *.lua extension that it can find in the plugin folder (sub-folders are not taken into account, the names of the lua files do not matter). When the plugin is invoked, PYTHA executes the `function main()` (see below).

### config.xml

(Optional) A configuration file for the plugin. 

### *.xliff

(Optional) Translation tables related to the pyui.getstring function.

## Files