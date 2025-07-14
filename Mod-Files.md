Mod files are stored in the AppData directory. You can access it by either typing `%localappdata%low/Questline/Fall of Avalon/Mods` in Windows Explorer or selecting `TG/Modding/Open Directory` in Unity's top toolbar. In there you can find all your installed mods split into directories. 

Each mod has the same structure.
- one or more directories containing Asset Bundles
- catalog.json
- mod.meta

To share your mod, you need to only share its directory. Users must put it in their AppData directories.

While building the mod using `TG/Modding/Build`, it builds to its directory in AppData.