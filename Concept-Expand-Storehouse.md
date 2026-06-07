# Base Expansion: Storehouse

The **Storehouse** expansion is a logistics hub. It provides an enclosed building absolutely packed with shelving units, pallets, and lockers to keep your faction's immense amount of loot organized.

## Version 1: Standard Storehouse
A nice building with free space for ease of movement.

### Layout Illustration (End Result)

```text
Expansion: modular_storehouse/version_1
Recipe ID: faction_base_storehouse_0
Description: Central Storage Building version 1.  Nice building with free space
Size: 24 x 24
Layers applied: 17
Source dir: references/source/Cataclysm-DDA/data/json/mapgen/basecamps/expansion/modular_storehouse/version_1

      |....|      
       ....       
       ....       
   |"||"++"||"|   
  #|..........|#  
###|..........|###
||||..........||||
|................|
|................|
|................|
|................|
||||..........||||
###|..........|###
  #|..........|#  
   |"||"++"||"|   
       ....       
       ....       
      |....|      

Legend:
  #  f_bench                                  [furniture]  [source: references/source/Cataclysm-DDA/data/json/furniture_and_terrain/furniture-seats.json]
  "  t_window_no_curtains                     [terrain]  [source: references/source/Cataclysm-DDA/data/json/furniture_and_terrain/terrain-windows.json]
  +  t_door_metal_c                           [terrain]  [source: references/source/Cataclysm-DDA/data/json/furniture_and_terrain/terrain-doors.json]
  .  t_thconc_floor                           [terrain]  [source: references/source/Cataclysm-DDA/data/json/furniture_and_terrain/terrain-floors-indoor.json]
  |  t_sconc_wall                             [terrain]  [source: references/source/Cataclysm-DDA/data/json/furniture_and_terrain/terrain-walls.json]
```


## Version 2: Dense Storehouse
Focuses entirely on maximum storage. Can only be placed in N, E, S, W slots. Packed wall-to-wall with shelves.

### Layout Illustration (End Result)

```text
Expansion: modular_storehouse/version_2
Recipe ID: faction_base_storehouse_2_0
Description: Central Storage Building version 2.  Focus on storage.  Place in N, E, S, W only
Size: 24 x 24
Layers applied: 29
Source dir: references/source/Cataclysm-DDA/data/json/mapgen/basecamps/expansion/modular_storehouse/version_2

||||||||||||||||||||
|{.{{.{{.{{.{{.{{.{|
|{.{{.{{.{{.{{.{{.{|
|{.{{.{{.{{.{{.{{.{|
|{.{{.{{.{{.{{.{{.{|
|.................."
|{.{{.{{.{{.{{.{{.{|
|{.{{.{{.{{.{{.{{.{|
|{.{{.{{.{{.{{.{{.{|
|{.{{.{{.{{.{{.{{.{|
|.................."
|||||+|||||||||||+||
|{.{{.{{.{{.{{.{{.{|
|{.{{.{{.{{.{{.{{.{|
|{.{{.{{.{{.{{.{{.{|
|{.{{.{{.{{.{{.{{.{|
|.................."
|{.{{.{{.{{.{{.{{.{|
|{.{{.{{.{{.{{.{{.{|
|{.{{.{{.{{.{{.{{.{|
|{.{{.{{.{{.{{.{{.{|
|.................."
|"||"+||"||"|||"|+"|

Legend:
  {  f_dresser                                [furniture]  [source: references/source/Cataclysm-DDA/data/json/furniture_and_terrain/furniture-storage.json]
  "  t_window_no_curtains                     [terrain]  [source: references/source/Cataclysm-DDA/data/json/furniture_and_terrain/terrain-windows.json]
  +  t_door_metal_c                           [terrain]  [source: references/source/Cataclysm-DDA/data/json/furniture_and_terrain/terrain-doors.json]
  .  t_thconc_floor                           [terrain]  [source: references/source/Cataclysm-DDA/data/json/furniture_and_terrain/terrain-floors-indoor.json]
  |  t_sconc_wall                             [terrain]  [source: references/source/Cataclysm-DDA/data/json/furniture_and_terrain/terrain-walls.json]
```

