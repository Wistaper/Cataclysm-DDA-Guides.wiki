# Base Expansion: Workshop

The **Workshop** is the beating heart of your camp's industry. It provides a dedicated building with forges, anvils, welding rigs, and workbenches, allowing your companions to craft armor, weapons, and mechanical parts.

There are three main variants you can choose from:

## Version 1: Fabrication Workshop
A nice, balanced workshop cottage with essential crafting stations.

### Layout Illustration (End Result)

```text
Expansion: modular_workshop/version_1
Recipe ID: faction_base_workshop_0
Description: Fabrication Workshop version 1.  Nice workshop cottage
Size: 24 x 24
Layers applied: 11
Source dir: references/source/Cataclysm-DDA/data/json/mapgen/basecamps/expansion/modular_workshop/version_1

||||||||"|||"||
|{{{U{|{......|
|{....|.#....."
+..##.+.......|
|{....|{......|
|{....|{......|
||"|"||{......+
  ### |#.....U|
      "H......"
   #  |{.....#|
      "......{|
      |......{|
      ||.....||
      |.......|
      .........
      |.......|
      .........
      |.......|

Legend:
  #  f_stool                                  [furniture]  [source: references/source/Cataclysm-DDA/data/json/furniture_and_terrain/furniture-seats.json]
  #  f_workbench                              [furniture]  [source: references/source/Cataclysm-DDA/data/json/furniture_and_terrain/furniture-surfaces.json]
  #  f_bench                                  [furniture]  [source: references/source/Cataclysm-DDA/data/json/furniture_and_terrain/furniture-seats.json]
  #  f_table                                  [furniture]  [source: references/source/Cataclysm-DDA/data/json/furniture_and_terrain/furniture-surfaces.json]
  #  f_55gal_firebarrel                       [furniture]  [source: references/source/Cataclysm-DDA/data/json/furniture_and_terrain/furniture-fireplaces.json]
  #  f_drophammer                             [furniture]  [source: references/source/Cataclysm-DDA/data/json/furniture_and_terrain/furniture-appliances.json]
  H  f_armchair                               [furniture]  [source: references/source/Cataclysm-DDA/data/json/furniture_and_terrain/furniture-seats.json]
  U  f_clay_kiln                              [furniture]  [source: references/source/Cataclysm-DDA/data/json/furniture_and_terrain/furniture-tools.json]
  U  f_kiln_empty                             [furniture]  [source: references/source/Cataclysm-DDA/data/json/furniture_and_terrain/furniture-tools.json]
  {  f_rack_wood                              [furniture]  [source: references/source/Cataclysm-DDA/data/json/furniture_and_terrain/furniture-storage.json]
  {  f_bookcase                               [furniture]  [source: references/source/Cataclysm-DDA/data/json/furniture_and_terrain/furniture-storage.json]
  "  t_window_no_curtains                     [terrain]  [source: references/source/Cataclysm-DDA/data/json/furniture_and_terrain/terrain-windows.json]
  +  t_door_metal_c                           [terrain]  [source: references/source/Cataclysm-DDA/data/json/furniture_and_terrain/terrain-doors.json]
  .  t_thconc_floor                           [terrain]  [source: references/source/Cataclysm-DDA/data/json/furniture_and_terrain/terrain-floors-indoor.json]
  |  t_sconc_wall                             [terrain]  [source: references/source/Cataclysm-DDA/data/json/furniture_and_terrain/terrain-walls.json]
```


## Version 2: Advanced Fabrication Workshop
A highly detailed workshop built for complex recipe progression. It expands upon Version 1 by adding an extensive fenced outdoor work yard and significantly more heavy fabrication stations.

### Layout Illustration (End Result)

```text
Expansion: modular_workshop/version_2
Recipe ID: faction_base_workshop_2_0
Description: Fabrication Workshop version 2.  More detailed recipe progression
Size: 24 x 24
Layers applied: 19
Source dir: references/source/Cataclysm-DDA/data/json/mapgen/basecamps/expansion/modular_workshop/version_2

            . ||||||
            . |.#.{"
            & +.#.{|
              |...{"
              |+|"||
                    
                    
||"|"|              
|{.U.|              
|{...+              
|{H#.|              
||"|+|              
                    
     #              
                |UU|
    ###         ....
|||+||"||||"|+|||"||
|{{.{{{{|#H{{.##U#{|
|U......|....#....#"
|{.###..+.......^.#|
|{..#...|...{.....#|
|{......|{{#{......|
||||"||||||"||"||+"|

Legend:
  #  f_table                                  [furniture]  [source: references/source/Cataclysm-DDA/data/json/furniture_and_terrain/furniture-surfaces.json]
  #  f_stool                                  [furniture]  [source: references/source/Cataclysm-DDA/data/json/furniture_and_terrain/furniture-seats.json]
  #  f_workbench                              [furniture]  [source: references/source/Cataclysm-DDA/data/json/furniture_and_terrain/furniture-surfaces.json]
  #  f_55gal_firebarrel                       [furniture]  [source: references/source/Cataclysm-DDA/data/json/furniture_and_terrain/furniture-fireplaces.json]
  #  f_bench                                  [furniture]  [source: references/source/Cataclysm-DDA/data/json/furniture_and_terrain/furniture-seats.json]
  #  f_fireplace                              [furniture]  [source: references/source/Cataclysm-DDA/data/json/furniture_and_terrain/furniture-fireplaces.json]
  #  f_bellows                                [furniture]  [source: references/source/Cataclysm-DDA/data/json/furniture_and_terrain/furniture-appliances.json]
  #  f_drophammer                             [furniture]  [source: references/source/Cataclysm-DDA/data/json/furniture_and_terrain/furniture-appliances.json]
  H  f_armchair                               [furniture]  [source: references/source/Cataclysm-DDA/data/json/furniture_and_terrain/furniture-seats.json]
  U  f_forge_rock                             [furniture]  [source: references/source/Cataclysm-DDA/data/json/furniture_and_terrain/furniture-tools.json]
  U  f_kiln_empty                             [furniture]  [source: references/source/Cataclysm-DDA/data/json/furniture_and_terrain/furniture-tools.json]
  U  f_clay_kiln                              [furniture]  [source: references/source/Cataclysm-DDA/data/json/furniture_and_terrain/furniture-tools.json]
  ^  f_anvil                                  [furniture]  [source: references/source/Cataclysm-DDA/data/json/furniture_and_terrain/furniture-tools.json]
  {  f_rack_wood                              [furniture]  [source: references/source/Cataclysm-DDA/data/json/furniture_and_terrain/furniture-storage.json]
  {  f_bookcase                               [furniture]  [source: references/source/Cataclysm-DDA/data/json/furniture_and_terrain/furniture-storage.json]
  {  f_rack                                   [furniture]  [source: references/source/Cataclysm-DDA/data/json/furniture_and_terrain/furniture-storage.json]
  {  f_dresser                                [furniture]  [source: references/source/Cataclysm-DDA/data/json/furniture_and_terrain/furniture-storage.json]
  "  t_window_no_curtains                     [terrain]  [source: references/source/Cataclysm-DDA/data/json/furniture_and_terrain/terrain-windows.json]
  &  t_salt_water_pump                        [terrain]  [source: references/source/Cataclysm-DDA/data/json/furniture_and_terrain/terrain-manufactured.json]
  +  t_door_metal_c                           [terrain]  [source: references/source/Cataclysm-DDA/data/json/furniture_and_terrain/terrain-doors.json]
  .  t_dirt                                   [terrain]  [source: references/source/Cataclysm-DDA/data/json/furniture_and_terrain/terrain-floors-outdoors.json]
  .  t_thconc_floor                           [terrain]  [source: references/source/Cataclysm-DDA/data/json/furniture_and_terrain/terrain-floors-indoor.json]
  .  t_dirtfloor                              [terrain]  [source: references/source/Cataclysm-DDA/data/json/furniture_and_terrain/terrain-floors-indoor.json]
  |  t_sconc_wall                             [terrain]  [source: references/source/Cataclysm-DDA/data/json/furniture_and_terrain/terrain-walls.json]
```

