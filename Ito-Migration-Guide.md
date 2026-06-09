# Migration Guide: 0.H to 0.I

Cataclysm-DDA generally does not guarantee full compatibility across major stable releases without some data loss. However, `0.I` contains several built-in fallback and conversion mechanisms specifically designed to migrate legacy `0.H` save files seamlessly.

If you are loading a `0.H` save in `0.I`, the game performs the following automatic migrations to stabilize your save:

## 1. Overmap Mapgen Cleanup
In `0.H`, the serialization of linear map features (like roads) sometimes caused "bad mapgen data" where multiple overlapping roads would be saved as stacked predecessors. This could lead to overloaded terrain spawns. 
When loading a `0.H` save in `0.I`, the savegame parser automatically deduplicates these linear predecessors, ensuring only the final generated rotation and variation is kept.
[source: references/source/Cataclysm-DDA/src/savegame.cpp#L747-L758]

## 2. Character Armor Bonus Consolidation
Legacy character saves stored flat defensive stats using separate float values (`armor_bash_bonus`, `armor_cut_bonus`, and `armor_bullet_bonus`). In `0.I`, these legacy values are intercepted and converted into the new structured `armor_bonus` dictionary (keyed by the damage type ID, e.g., `bash`, `cut`, `bullet`).
[source: references/source/Cataclysm-DDA/src/savegame_json.cpp#L3929-L3940]

## 3. Minimap (Memory Map) Serialization Upgrade
The memory map/minimap data format shifted from a raw array to a versioned JSON object (`{"version": 1, "data": [...]}`). 
During this `version < 1` migration:
- Arrays are automatically wrapped.
- Legacy vehicle part rotations (`vp_` prefix) stored as 0-360 degrees are mathematically converted to the new 0-3 tileset rotation format.
[source: references/source/Cataclysm-DDA/src/savegame_json.cpp#L4071-L4091]

## 4. Item Cables Migration
To prevent items containing cables from vanishing or causing errors, pockets specifically flag-check older legacy spool items using `CABLE_SPOOL` to smoothly import them into the new pocket systems.
[source: references/source/Cataclysm-DDA/src/item_contents.cpp#L1991]

## 5. Tailoring Action Obsolescence
The legacy crafting/tailoring action type `5` (which was used for "reinforcing" an item) has been obsoleted. If a save contains an active task attempting this, `0.I` safely catches the state and sets its difficulty to `1000000` to force a safe failure loop rather than crashing the crafting process.
[source: references/source/Cataclysm-DDA/src/iuse_actor.cpp#L3378-L3379]
