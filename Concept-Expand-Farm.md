# Base Expansion: Farm

The **Farm** expansion is dedicated to large-scale crop production. Depending on your needs, you can choose between two distinct variants when surveying the expansion.

## Version 1: Shed and Plots
This version provides massive tracts of tillable land, fences to keep wildlife out, and a small farming shed for tool storage and processing recipes.

### Layout Illustration (End Result)

```text
Expansion: modular_farm/version_1
Recipe ID: faction_base_farm_0
Description: Farm version 1.  Shed, plots, some farming recipes
Size: 24 x 24
Layers applied: 6
Source dir: references/source/Cataclysm-DDA/data/json/mapgen/basecamps/expansion/modular_farm/version_1

######  ######  ######
######  ######  ######
                      
######  ######  ######
######  ######  ######
                      
######  ######  ######
######  ######  ######
                      
                      
                      
                      
                      
              ## ## ##
              ## ## ##
  |||+||      ## ## ##
  |#..#||+||  ## ## ##
  "#...|...|  ## ## ##
  |#.##|..#|  ## ## ##
  "#...|.##|  ## ## ##
  |#.##|||||  ## ## ##
  ||||||              

Legend:
  #  f_counter                                [furniture]  [source: references/source/Cataclysm-DDA/data/json/furniture_and_terrain/furniture-surfaces.json]
  #  f_cupboard                               [furniture]  [source: references/source/Cataclysm-DDA/data/json/furniture_and_terrain/furniture-surfaces.json]
  #  f_hay                                    [furniture]  [source: references/source/Cataclysm-DDA/data/json/furniture_and_terrain/furniture-rural.json]
  "  t_window                                 [terrain]  [source: references/source/Cataclysm-DDA/data/json/furniture_and_terrain/terrain-windows.json]
  #  t_dirtmound                              [terrain]  [source: references/source/Cataclysm-DDA/data/json/furniture_and_terrain/terrain-floors-outdoors.json]
  +  t_door_c                                 [terrain]  [source: references/source/Cataclysm-DDA/data/json/furniture_and_terrain/terrain-doors.json]
  .  t_dirtfloor                              [terrain]  [source: references/source/Cataclysm-DDA/data/json/furniture_and_terrain/terrain-floors-indoor.json]
  |  t_wall_log                               [terrain]  [source: references/source/Cataclysm-DDA/data/json/furniture_and_terrain/terrain-walls.json]

  ⚠ Random terrain at (10,17): used first option t_door_c from ['t_door_c', 't_door_o', 't_door_locked_interior']
  ⚠ Random terrain at (6,16): used first option t_door_c from ['t_door_c', 't_door_o', 't_door_locked_interior']
```


## Version 2: Tractor Farm
This version focuses entirely on maximizing planting space and features an optional wide gate designed to let heavy farming vehicles (like tractors) enter the plots easily. It provides more processing recipes but lacks the storage shed.

### Layout Illustration (End Result)

```text
Expansion: modular_farm/version_2
Recipe ID: faction_base_farm_2_0
Description: Farm version 2.  Just plots, fence (optional gate for tractor), processing recipes
Size: 24 x 24
Layers applied: 15
Source dir: references/source/Cataclysm-DDA/data/json/mapgen/basecamps/expansion/modular_farm/version_2

||||||||||||||||||||
| ################ |
|                  |
| ################ |
| ################ |
|                  |
| ################ |
| ################ |
|                  |
| ################ |
| ################ |
|                  |
| ################ |
| ################ |
|                 ||
| ################ |
| ################ |
|                  |
| ################ |
| ################ |
|                  |
| ################ |
||||||||||||||||||+|

Legend:
  #  t_dirtmound                              [terrain]  [source: references/source/Cataclysm-DDA/data/json/furniture_and_terrain/terrain-floors-outdoors.json]
  +  t_splitrail_fencegate_c                  [terrain]  [source: references/source/Cataclysm-DDA/data/json/furniture_and_terrain/terrain-fences-gates.json]
  |  t_splitrail_fence                        [terrain]  [source: references/source/Cataclysm-DDA/data/json/furniture_and_terrain/terrain-fences-gates.json]
  |  t_palisade_pulley                        [terrain]  [source: references/source/Cataclysm-DDA/data/json/furniture_and_terrain/terrain-mechanisms.json]
```

