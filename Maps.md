# Introduction: 

The feature of deleting maps is probably the first feature, which will get people into actually using my tool. In this page, you will see how you can delete a map on your own and it shows you how my tool deletes the map as well. Before we start: I used Archies map deletion tutorial on his Youtube channel called [Team Aquas Hideout](https://www.youtube.com/@TeamAquasHideout/videos). This is the [video tutorial](https://www.youtube.com/watch?v=keBGCVpUii0). However, he told me that he got the information from Lunos. So special thanks to Lunos as well. \
\
Not like tilesets, maps are certainly easy to delete. Let's start.

# Deletion

### Step 1: Deleting resources

In Step 1, we have to delete the folders of the map that contains the map headers, scripts and the layout. To do that, delete these two directories:

```
./data/maps/<mapname>
./data/layouts/<mapname>
```

### Step 2: Deleting the scripts include

In Step 2, we have to delete the line in `./data/event_scripts.s` which includes the `scripts.inc` file in `./data/maps/<mapname>`. To do that open the file `./data/event_scripts.s`, and remove this line:

```
    .include "data/maps/<mapname>/scripts.inc"
```

### Step 3: Removing the layouts object

In Step 3, we have to delete the object of the map you want to delete, in `./data/layouts/layouts.json`. To do that, open the file in `./data/layouts/layouts.json` and remove the object in `"layouts":` which should look something like this: 

```
{
      "id": "LAYOUT_<MAP_NAME>",
      "name": "<mapname>_Layout",
      "width": 30,
      "height": 30,
      "primary_tileset": "gTileset_General",
      "secondary_tileset": "gTileset_Petalburg",
      "border_filepath": "data/layouts/<mapname>/border.bin",
      "blockdata_filepath": "data/layouts/<mapname>/map.bin"
},
```

*Note: Make sure that you place the comma correctly or even have to remove the comma at the end. Otherwise, the compiler gives errors.*

### Step 4: Remove map from map groups

In Step 4, you have to remove the map, you want to delete, from the map groups. To do that, open `./data/maps/map_groups.json` and remove the line conataining the map name. \
\
\
After you've done that, you're done! Other maps will most likely have the map name stored in the connections or warps. This will cause compiler errors, so you have to fix those errors manually. 
