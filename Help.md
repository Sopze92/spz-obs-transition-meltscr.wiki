# Properties

![Properties panel preview](https://github.com/Sopze92/spz-obs-transition-meltscr/blob/main/.github/resources/pp.webp?raw=true)

## - Use original DooM Settings

When **ON**, all properties are ignored and exact DooM settings will be used instead.

## - Slices
The amount of divisions *(individual pieces)* that screen will be divided into

## - Factor
Percentage of the screen the melting effect will scale as a whole

## - Steps
The amount of intermediate steps an individual slice can aim to be (kinda like divisions in height from 0 to Factor)

## - Increment
How much *(as a percentage of Factor)* can the height vary from a slice to the next

## - Direction
The direction of the effect

## - Randomness type
### Doom original
Use DooM's built-in random values to generate the slices offsets so the melting patterns will be the exactly the same that DooM had
### Fixed table
Generate a custom random value list of given **Fixed table Size**, the choice indicates the amount of values, **Auto** will use **Slices** to determine the size.

Note that is recomended to use a **Fixed table size** higher than the number of Slices

Also note that even using 40 slices in a 1024 table will not be a waste, as an internal position is incremented by **Slices** amount after every scene transition, as it will take values as follows: *0-39, 40-79 ... 960-999, 1000-16 (1023 + overflow), 16-55...* and so on. This position is saved upon closing OBS
### Dynamic
Like a **Fixed table** with **Auto** size that regenerates itself every time a scene transition starts

## - Audio transition

### Smooth
The basic ease-in-out transition commonly used
### Linear interpolation
The very basic fast linear transition
### Swap at point
Hard swap of audio streams at the specified **Swap point** along the transition progress

Note that the point when screen stops melting (all slices reached their offsets) and it starts moving like a whole is exactly when progress reaches **Factor**'s value
### Mute until finish
Simply mute all audio until the transition ends

![Properties reference image](https://github.com/Sopze92/spz-obs-transition-meltscr/blob/main/.github/resources/propreference.webp?raw=true)

# Other Info
Fixed Tables will be forced to regenerate upon changing any property that the Table depends on, which includes everything but **Direction** and **Audio transition**


Every time a Random Table generates, it will be automatically written to disk, also, the last used internal position in the random buffer will be stored upon closing OBS


In the very rare case that a power failure or any other reason corrupts the tables file and cannot be read, plugin should automatically fix it, but if that's not the case (weird), you just need to delete the tables file with OBS closed then start it again, that will regenerate all the tables and make a new file, you can find the file by navigating to:
- (Windows) `C:\Users/<YourUsername>/AppData/Roaming/obs-studio/plugin_config/spz-obs-transition-meltscr`, 
- (Linux) `~/.config/obs-studio/plugin_config/spz-obs-transition-meltscr`, 
- (MacOS) `~/Library/Application Support/obs-studio/plugin_config/spz-obs-transition-meltscr`