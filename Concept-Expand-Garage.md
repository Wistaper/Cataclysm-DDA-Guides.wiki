# Base Expansion: Garage

The **Garage** expansion provides a sheltered, structured area for parking, repairing, and modifying vehicles.

## Version 1: Standard Garage
Fits reasonably sized vehicles and leaves plenty of free space around it for walking and small storage.

### Layout Illustration (End Result)

```text
Expansion: modular_garage/version_1
Recipe ID: faction_base_garage_0
Description: Garage version 1.  Fits reasonably sized vehicles, free space around it
Size: 24 x 24
Layers applied: 8
Source dir: references/source/Cataclysm-DDA/data/json/mapgen/basecamps/expansion/modular_garage/version_1

|||||            
|.##|||.......|||
|...|..........O|
|...+............
|##.|............
|##{|{..........|
|||||{...........
    |#...........
    |#...........
    |{...........
    |{..........|
    |............
    .............
    |...........|
    |||.......|||

Legend:
  #  f_straw_bed                              [furniture]  [source: references/source/Cataclysm-DDA/data/json/furniture_and_terrain/furniture-sleep.json]
  #  f_bench                                  [furniture]  [source: references/source/Cataclysm-DDA/data/json/furniture_and_terrain/furniture-seats.json]
  #  f_table                                  [furniture]  [source: references/source/Cataclysm-DDA/data/json/furniture_and_terrain/furniture-surfaces.json]
  #  f_counter                                [furniture]  [source: references/source/Cataclysm-DDA/data/json/furniture_and_terrain/furniture-surfaces.json]
  O  f_crate_o                                [furniture]  [source: references/source/Cataclysm-DDA/data/json/furniture_and_terrain/furniture-storage.json]
  {  f_rack                                   [furniture]  [source: references/source/Cataclysm-DDA/data/json/furniture_and_terrain/furniture-storage.json]
  +  t_door_c                                 [terrain]  [source: references/source/Cataclysm-DDA/data/json/furniture_and_terrain/terrain-doors.json]
  .  t_dirtfloor                              [terrain]  [source: references/source/Cataclysm-DDA/data/json/furniture_and_terrain/terrain-floors-indoor.json]
  |  t_wall_log                               [terrain]  [source: references/source/Cataclysm-DDA/data/json/furniture_and_terrain/terrain-walls.json]

  ⚠ Random terrain at (6,9): used first option t_door_c from ['t_door_c', 't_door_o', 't_door_locked_interior']
```


## Version 2: Extended Garage
Maximum width with two-lane size, capable of being built in three different lengths. Fits large mobile bases and military vehicles.

### Layout Illustration (End Result)

```text
Expansion: modular_garage/version_2
Recipe ID: faction_base_garage_2_0
Description: Garage version 2.  Maximum width, two lane size, three different lengths
Size: 24 x 24
Layers applied: 18
Source dir: references/source/Cataclysm-DDA/data/json/mapgen/basecamps/expansion/modular_garage/version_2

                  | 
|#++++++++++++++++#|
|..................|
|..................|
|..................|
||................||
|.................."
|..................|
|..................|
|.................."
||................||
|..................|
|.................."
|..................|
|..................|
|.................."
||................||
|#.................|
|#................."
|..................|
|{.................+
|{.................|
|||"||"||"||"||"|+||

Legend:
  #  f_counter                                [furniture]  [source: references/source/Cataclysm-DDA/data/json/furniture_and_terrain/furniture-surfaces.json]
  {  f_rack                                   [furniture]  [source: references/source/Cataclysm-DDA/data/json/furniture_and_terrain/furniture-storage.json]
  "  t_window_no_curtains                     [terrain]  [source: references/source/Cataclysm-DDA/data/json/furniture_and_terrain/terrain-windows.json]
  #  t_palisade                               [terrain]  [source: references/source/Cataclysm-DDA/data/json/furniture_and_terrain/terrain-walls.json]
  +  t_palisade_gate                          [terrain]  [source: references/source/Cataclysm-DDA/data/json/furniture_and_terrain/terrain-fences-gates.json]
  +  t_door_metal_c                           [terrain]  [source: references/source/Cataclysm-DDA/data/json/furniture_and_terrain/terrain-doors.json]
  .  t_dirtfloor                              [terrain]  [source: references/source/Cataclysm-DDA/data/json/furniture_and_terrain/terrain-floors-indoor.json]
  |  t_palisade_pulley                        [terrain]  [source: references/source/Cataclysm-DDA/data/json/furniture_and_terrain/terrain-mechanisms.json]
  |  t_sconc_wall                             [terrain]  [source: references/source/Cataclysm-DDA/data/json/furniture_and_terrain/terrain-walls.json]
```

