#Usage

To make use of [[PrefabParser]] you must first setup the settings object.
![](http://i.imgur.com/q7OBmym.png)

Folder paths are relative to Resources folder

Asset Tools are integrated solution to automate asset organization and import.
It is a simple set of scripts that:



* Uses [[PrefabType]] script to identify assets in scene
* Uses folder structure specified in [[PrefabToolsSettings]] to assign PrefabType script. (automated)
* Uses asset Type to organize entities in the scene, moving them in corresponding GameObjects
* Creates LevelStructure from code.