# Introduction: 

I always thought that Map-Tilesets are not really hard to delete, but they are... 
They are really weird, for some reason, `gTileset_General` is defined in a different file
than other tilesets. So expect this documentation to be larger. I am trying to articulate as much as possible.

# Lets split the tileset definition

Here is an example of how a tileset is defined (`src/data/tilesets/headers.h`): 

```
const struct Tileset gTileset_General =
{
    .isCompressed = TRUE,
    .isSecondary = FALSE,
    .tiles = gTilesetTiles_General,
    .palettes = gTilesetPalettes_General,
    .metatiles = gMetatiles_General,
    .metatileAttributes = gMetatileAttributes_General,
    .callback = InitTilesetAnim_General,
};
```

`.isCompressed` = As far as I know: This tells if the tileset is LZ compressed  \
`.isSecondary`  = A boolean, telling if this tileset is a secondary tileset     \
`.tiles` = Tells where the tiles are located                                    \
`.palettes` = Tells where palettes are located                                  \
`.metatiles` = Tells where `metatiles.bin` is located                           \
`.metatilesAttributes` = Tells where `metatile_attributes.bin` is located       \
`.callback` = Animation callback                                            

