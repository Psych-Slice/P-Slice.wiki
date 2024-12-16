# Freeplay features

Here's the list of custom features your P-Slice mods can take advantage of.

### Freeplay difficulty image

You can put special difficulty images for freeplay (like the ones in V-Slice) in `mods/your-mod/images/freeplay/freeplayDifficulties`

### Pixel icons

Character heads can have an additional pixel variant:
- as a static image in ``mods/your-mod/images/freeplay/icons/{char}pixel.png``
- as a sparrow sprite in ``mods/your-mod/images/freeplay/icons/{char}pixel(.png/.xml)``

### Song albums

In the metadata file you can set a song's album to use in freeplay.

You can add a new one by creating a file in ``mods/your-mod/registry/ui/freeplay/albums/{albumId}.json``.

[Here's the reference file.](https://github.com/FunkinCrew/funkin.assets/blob/main/preload/data/ui/freeplay/albums/volume1.json)

## User options

In settings there are a few additional options for freeplay:
> Freeplay Dynamic Coloring

|With|Without|
|-|-|
|![](https://github.com/Psych-Slice/misc/blob/main/freeplay/color-on.png?raw=true)| ![](https://github.com/Psych-Slice/misc/blob/main/freeplay/color-off.png?raw=true)
> Special freeplay cards

|With | Without|
|-|-|
|![](https://github.com/Psych-Slice/misc/blob/main/freeplay/pico-normal.png?raw=true) | ![](https://github.com/Psych-Slice/misc/blob/main/freeplay/pico-bf.png?raw=true) |