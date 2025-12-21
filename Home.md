# First Time Using MTFO

If you have not used MTFO or mods that depend on its Custom folder before, I recommend first following [the wiki's newbie guide](https://gtfo-modding.gitbook.io/wiki/guides/the-complete-newbie-guide) to set up your datablocks.

# Custom Files

WaveSurvival contains two primary folders. If the WaveSurvival folder doesn't exist, it will auto-generate these folders along with template files. You can create as many files or folders as you want inside these subfolders.

## [Main](https://github.com/Dinorush/WaveSurvival/wiki/Main)

This folder contains the data that defines a wave survival objective. These specify which level to apply to, how the waves start, what waves are used, and more.

## Data

This folder contains subfolders for certain objects ([Enemies](https://github.com/Dinorush/WaveSurvival/wiki/Enemies), [Spawns](https://github.com/Dinorush/WaveSurvival/wiki/Spawns), [Waves](https://github.com/Dinorush/WaveSurvival/wiki/Waves), [Events](https://github.com/Dinorush/WaveSurvival/wiki/Events)). Within these subfolders, you can create the corresponding objects with text IDs.

These text IDs can be used in place of an object of the same type anywhere else. For instance, instead of defining an Event object with the same information for every wave in Main, you could create an Event with ID "Baseline" in Data/Events and use "Baseline" in Main instead.

The Data folder is entirely optional, but is useful to reduce tedious duplication and keep your main files slim.

# Live Edit

Live edit is partially supported. Saving a file will automatically update data, but if a wave objective is ongoing, it will *only* update the data the wave system uses later (if Level and StartEvent are the same). Any ongoing timers/spawns are not guaranteed to change. If you need to modify the current/previous wave you will need to re-drop into the level.