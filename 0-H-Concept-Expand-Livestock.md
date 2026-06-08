# Base Expansion: Livestock Area

The **Livestock Area** expansion is built for animal husbandry. It provides secure stalls, fencing, and feeding troughs for your tamed cows, horses, pigs, and sheep, protecting them from predators and zombies.

## Version 1: Pasture Layout
This layout features plenty of free space for animals to roam, with modest stalls for sleeping and feeding.

### Layout Illustration (End Result)

```text
Expansion: modular_livestock/version_1
Recipe ID: faction_base_livestock_0
Description: Livestock Area version 1.  Layout with plenty of free space
Size: 24 x 24
Layers applied: 10
Source dir: references/source/Cataclysm-DDA/data/json/mapgen/basecamps/expansion/modular_livestock/version_1

||||||||+|||||||||
|..|..      |....|
|..+..      |....|
||||#.      |....|
|..|#.      |....|
|..+..      ||+|||
||||.|      |    |
|..|..      |    |
|..+..      |    |
||||#.      |    |
|..|#.      |    |
|..+..    |||+||||
||||.|    |       
|..+..    |   |"||
|..|..    +  ||{{|
|..|..    |  +..#"
|..|##    |  "{{{|
||||||||+||  ||"||

Legend:
  #  f_bench                                  [furniture]  [source: references/source/Cataclysm-DDA/data/json/furniture_and_terrain/furniture-seats.json]
  #  f_table                                  [furniture]  [source: references/source/Cataclysm-DDA/data/json/furniture_and_terrain/furniture-surfaces.json]
  {  f_rack                                   [furniture]  [source: references/source/Cataclysm-DDA/data/json/furniture_and_terrain/furniture-storage.json]
  "  t_window_no_curtains                     [terrain]  [source: references/source/Cataclysm-DDA/data/json/furniture_and_terrain/terrain-windows.json]
  +  t_splitrail_fencegate_c                  [terrain]  [source: references/source/Cataclysm-DDA/data/json/furniture_and_terrain/terrain-fences-gates.json]
  +  t_chickenwire_gate_c                     [terrain]  [source: references/source/Cataclysm-DDA/data/json/furniture_and_terrain/terrain-fences-gates.json]
  +  t_door_metal_c                           [terrain]  [source: references/source/Cataclysm-DDA/data/json/furniture_and_terrain/terrain-doors.json]
  .  t_dirtfloor                              [terrain]  [source: references/source/Cataclysm-DDA/data/json/furniture_and_terrain/terrain-floors-indoor.json]
  |  t_sconc_wall                             [terrain]  [source: references/source/Cataclysm-DDA/data/json/furniture_and_terrain/terrain-walls.json]
  |  t_splitrail_fence                        [terrain]  [source: references/source/Cataclysm-DDA/data/json/furniture_and_terrain/terrain-fences-gates.json]
  |  t_chickenwire_fence                      [terrain]  [source: references/source/Cataclysm-DDA/data/json/furniture_and_terrain/terrain-fences-gates.json]
```


## Version 2: Intensive Livestock Layout
This variant features significantly more stalls than Version 1, trading free roaming space for much higher animal capacity.

### Layout Illustration (End Result)

```text
Expansion: modular_livestock/version_2
Recipe ID: faction_base_livestock_2_0
Description: Livestock Area version 2.  More stalls than version 1, less free space
Size: 24 x 24
Layers applied: 12
Source dir: references/source/Cataclysm-DDA/data/json/mapgen/basecamps/expansion/modular_livestock/version_2

|||||||+|||+||||||||
|..+..       |.....|
|..|#.       |.....|
||||#.       |.....|
|..|#.       |.....|
|..+..       |.....|
||||.|       |.....|
|..|..       |||+|||
|..+..       |     |
|..|#.       |     |
||||#.       |     |
|..|#.       |     |
|..+..       |     |
|..|..       |||+|||
||||.|             |
|..|..             +
|..+..             +
|..|#.             |
||||#.         |"|||
|..|#.         |{{{|
|..+..         +..#"
|..|##         "..=|
||||||||+|||+|||"+||

Legend:
  #  f_bench                                  [furniture]  [source: references/source/Cataclysm-DDA/data/json/furniture_and_terrain/furniture-seats.json]
  #  f_table                                  [furniture]  [source: references/source/Cataclysm-DDA/data/json/furniture_and_terrain/furniture-surfaces.json]
  =  f_spinwheel                              [furniture]  [source: references/source/Cataclysm-DDA/data/json/furniture_and_terrain/furniture-tools.json]
  {  f_rack                                   [furniture]  [source: references/source/Cataclysm-DDA/data/json/furniture_and_terrain/furniture-storage.json]
  "  t_window_no_curtains                     [terrain]  [source: references/source/Cataclysm-DDA/data/json/furniture_and_terrain/terrain-windows.json]
  +  t_splitrail_fencegate_c                  [terrain]  [source: references/source/Cataclysm-DDA/data/json/furniture_and_terrain/terrain-fences-gates.json]
  +  t_chickenwire_gate_c                     [terrain]  [source: references/source/Cataclysm-DDA/data/json/furniture_and_terrain/terrain-fences-gates.json]
  +  t_door_metal_c                           [terrain]  [source: references/source/Cataclysm-DDA/data/json/furniture_and_terrain/terrain-doors.json]
  .  t_dirtfloor                              [terrain]  [source: references/source/Cataclysm-DDA/data/json/furniture_and_terrain/terrain-floors-indoor.json]
  |  t_sconc_wall                             [terrain]  [source: references/source/Cataclysm-DDA/data/json/furniture_and_terrain/terrain-walls.json]
  |  t_splitrail_fence                        [terrain]  [source: references/source/Cataclysm-DDA/data/json/furniture_and_terrain/terrain-fences-gates.json]
  |  t_chickenwire_fence                      [terrain]  [source: references/source/Cataclysm-DDA/data/json/furniture_and_terrain/terrain-fences-gates.json]
```

