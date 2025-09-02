## Automatic table regeneration
Fixed Tables will be forced to regenerate upon changing any property that the Table depends on, which includes everything but **Direction** and **Audio transition**

## Table persistence
Every time a Random Table generates, it will be automatically written to disk, also, the last used internal position in the random buffer for each table will be stored upon closing OBS

## Table file issue fix
In the very rare case that a power failure or any other reason corrupts the tables file and cannot be read, plugin should automatically fix it, but if that's not the case *(weird)*, you just need to delete the tables file with OBS closed then start it again, that will regenerate all the tables and make a new file, you can find the file by navigating to:
- (Windows) `C:\Users/<YourUsername>/AppData/Roaming/obs-studio/plugin_config/spz-obs-transition-meltscr`, 
- (Linux) `~/.config/obs-studio/plugin_config/spz-obs-transition-meltscr`, 
- (MacOS) `~/Library/Application Support/obs-studio/plugin_config/spz-obs-transition-meltscr`