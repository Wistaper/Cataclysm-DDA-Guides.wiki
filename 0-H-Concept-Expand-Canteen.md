# Base Expansion: Canteen

The **Canteen** expansion is dedicated to food preparation, dining, water extraction, and food preservation. 

## Version 1: Standard Kitchen
Constructing it gives your camp a reliable water source (well) and advanced cooking recipes.

### Layout Illustration (End Result)

```text
Expansion: modular_canteen/version_1
Recipe ID: faction_base_canteen_0
Description: Canteen version 1.  Provides cooking recipes, stoves, well, cellar
Size: 24 x 24
Layers applied: 20
Source dir: references/source/Cataclysm-DDA/data/json/mapgen/basecamps/expansion/modular_canteen/version_1

 ^^^ ^^^   ^^^ ^^^
 ^^^ ^^^ & ^^^ ^^^
                  
|||||||"|+|"|.|.| 
|.....|.....|.... 
"...........".... 
|.....|.....+..#| 
"...........".... 
|.....|.....|.... 
|||||||||+|||||.| 
 ###|.........|   
    |.........|   
  o "........."#  
    +.........|#  
    "........."#  
    ||.......||   
     ||"|+|"||    

Legend:
  #  f_stool                                  [furniture]  [source: references/source/Cataclysm-DDA/data/json/furniture_and_terrain/furniture-seats.json]
  #  f_bench                                  [furniture]  [source: references/source/Cataclysm-DDA/data/json/furniture_and_terrain/furniture-seats.json]
  ^  f_planter                                [furniture]  [source: references/source/Cataclysm-DDA/data/json/furniture_and_terrain/furniture-domestic_plants.json]
  o  f_birdbath                               [furniture]  [source: references/source/Cataclysm-DDA/data/json/furniture_and_terrain/furniture-decorative.json]
  "  t_window_no_curtains                     [terrain]  [source: references/source/Cataclysm-DDA/data/json/furniture_and_terrain/terrain-windows.json]
  &  t_water_pump                             [terrain]  [source: references/source/Cataclysm-DDA/data/json/furniture_and_terrain/terrain-manufactured.json]
  +  t_door_metal_c                           [terrain]  [source: references/source/Cataclysm-DDA/data/json/furniture_and_terrain/terrain-doors.json]
  .  t_dirtfloor                              [terrain]  [source: references/source/Cataclysm-DDA/data/json/furniture_and_terrain/terrain-floors-indoor.json]
  .  t_thconc_floor                           [terrain]  [source: references/source/Cataclysm-DDA/data/json/furniture_and_terrain/terrain-floors-indoor.json]
  |  t_sconc_wall                             [terrain]  [source: references/source/Cataclysm-DDA/data/json/furniture_and_terrain/terrain-walls.json]
```


## Version 2: Enhanced Canteen
This upgrade adds a windmill, a still for alcohol production, and even more planters for herbs and minor crops.

### Layout Illustration (End Result)

```text
Expansion: modular_canteen/version_2
Recipe ID: faction_base_canteen_2_0
Description: Canteen version 2.  Version 1 plus still, windmill, and more planters
Size: 24 x 24
Layers applied: 39
Source dir: references/source/Cataclysm-DDA/data/json/mapgen/basecamps/expansion/modular_canteen/version_2

 ^^^ ^^^ ^^^ ^^^ ^^^
 ^^^ ^^^ ^^^ ^^^ ^^^
                    
 ^^^ ^^^ ^^^ ^^^ ^^^
 ^^^ ^^^ ^^^ ^^^ ^^^
                    
 ^^^ ^^^ ^^^ ^^^ ^^^
 ^^^ ^^^ ^^^ ^^^ ^^^
                    
||||||||||"|+|"| ^^^
|{{{{{{{{{##.##| ^^^
|O............."    
|{{{{{{{.|.###.+    
|O............."#   
|{{{{{{{{...{{{|#  o
||||||||||+|||||#   
|O{{{|.........| & T
|O...|.###.###."    
|O...+.###.###.|.U.|
|O..^|.###.###."...=
|O..#|.###.###.+...=
|O#.#|........."...=
||||"|||"|||"|+|^#.|

Legend:
  #  f_counter                                [furniture]  [source: references/source/Cataclysm-DDA/data/json/furniture_and_terrain/furniture-surfaces.json]
  #  f_woodstove                              [furniture]  [source: references/source/Cataclysm-DDA/data/json/furniture_and_terrain/furniture-fireplaces.json]
  #  f_bench                                  [furniture]  [source: references/source/Cataclysm-DDA/data/json/furniture_and_terrain/furniture-seats.json]
  #  f_chair                                  [furniture]  [source: references/source/Cataclysm-DDA/data/json/furniture_and_terrain/furniture-seats.json]
  #  f_table                                  [furniture]  [source: references/source/Cataclysm-DDA/data/json/furniture_and_terrain/furniture-surfaces.json]
  #  f_stool                                  [furniture]  [source: references/source/Cataclysm-DDA/data/json/furniture_and_terrain/furniture-seats.json]
  =  f_smoking_rack                           [furniture]  [source: references/source/Cataclysm-DDA/data/json/furniture_and_terrain/furniture-tools.json]
  O  f_standing_tank                          [furniture]  [source: references/source/Cataclysm-DDA/data/json/furniture_and_terrain/furniture-storage.json]
  O  f_fvat_empty                             [furniture]  [source: references/source/Cataclysm-DDA/data/json/furniture_and_terrain/furniture-tools.json]
  T  f_wind_mill                              [furniture]  [source: references/source/Cataclysm-DDA/data/json/furniture_and_terrain/furniture-tools.json]
  U  f_kiln_empty                             [furniture]  [source: references/source/Cataclysm-DDA/data/json/furniture_and_terrain/furniture-tools.json]
  ^  f_planter                                [furniture]  [source: references/source/Cataclysm-DDA/data/json/furniture_and_terrain/furniture-domestic_plants.json]
  ^  f_still                                  [furniture]  [source: references/source/Cataclysm-DDA/data/json/furniture_and_terrain/furniture-tools.json]
  ^  f_butcher_rack                           [furniture]  [source: references/source/Cataclysm-DDA/data/json/furniture_and_terrain/furniture-tools.json]
  o  f_birdbath                               [furniture]  [source: references/source/Cataclysm-DDA/data/json/furniture_and_terrain/furniture-decorative.json]
  {  f_rack_wood                              [furniture]  [source: references/source/Cataclysm-DDA/data/json/furniture_and_terrain/furniture-storage.json]
  {  f_rack                                   [furniture]  [source: references/source/Cataclysm-DDA/data/json/furniture_and_terrain/furniture-storage.json]
  "  t_window_no_curtains                     [terrain]  [source: references/source/Cataclysm-DDA/data/json/furniture_and_terrain/terrain-windows.json]
  &  t_water_pump                             [terrain]  [source: references/source/Cataclysm-DDA/data/json/furniture_and_terrain/terrain-manufactured.json]
  +  t_door_metal_c                           [terrain]  [source: references/source/Cataclysm-DDA/data/json/furniture_and_terrain/terrain-doors.json]
  .  t_thconc_floor                           [terrain]  [source: references/source/Cataclysm-DDA/data/json/furniture_and_terrain/terrain-floors-indoor.json]
  .  t_dirtfloor                              [terrain]  [source: references/source/Cataclysm-DDA/data/json/furniture_and_terrain/terrain-floors-indoor.json]
  |  t_sconc_wall                             [terrain]  [source: references/source/Cataclysm-DDA/data/json/furniture_and_terrain/terrain-walls.json]
```

