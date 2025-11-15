# First Time Using MTFO

If you have not used MTFO or mods that depend on its Custom folder before, I recommend first following [the wiki's newbie guide](https://gtfo-modding.gitbook.io/wiki/guides/the-complete-newbie-guide) to set up your datablocks.

# Custom Files

WaveSurvival reads in two types of files depending on which subfolder they're in. If the WaveSurvival folder doesn't exist, it will auto-generate these subfolders along with template files. You can create as many files or folders as you want inside these subfolders.

## Objectives

This folder contains objective data. These specify which level to apply to, how the waves start, what waves are used, and more.

## Waves

This folder contains wave data. These primarily specify what enemies to spawn for a wave and are tied to text IDs.

# Live Edit

Live edit is partially supported. Saving a file will automatically update data, but if a wave objective is ongoing, it will *only* update the data the wave system pulls from (if Level and StartEvent are the same). Any ongoing timers/spawns are not guaranteed to change. If you need to modify the current/previous wave you will need to re-drop into the level.