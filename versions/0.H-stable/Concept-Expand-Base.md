# Faction Camp: Expand Base

Once you have established a basic faction camp (using a bulletin board), your camp can grow into a massive, multi-tile settlement. Interacting with the camp bulletin board and selecting the **Expand Base** option (mission `Camp_Survey_Expansion`) allows you to designate an adjacent overmap tile (within 1 tile radius) to be developed into a specialized expansion. 

## How Expansion Works
1. Select **Expand Base** from the bulletin board.
2. Send an idle NPC companion on the survey mission.
3. They will ask you to select an adjacent map tile. 
4. The game will query the terrain of that tile. Only certain terrains (like fields, dirt roads, or farms) can be expanded into a standard modular base.
5. If the terrain is suitable, you will be presented with a list of available **Expansion Blueprints** that can be built on that tile.

## Standard Modular Expansions
When expanding onto empty fields or farmland, you will typically have access to the modular field camp expansions. Each expansion specializes in a certain aspect of survival and unlocks new basecamp recipes.

*   [Modular Canteen](Concept-Expand-Canteen) - Kitchen, dining, and water.
*   [Modular Farm](Concept-Expand-Farm) - Crop production and sheds.
*   [Modular Garage](Concept-Expand-Garage) - Vehicle storage and mechanics.
*   [Modular Livestock Area](Concept-Expand-Livestock) - Animal husbandry.
*   [Modular Storehouse](Concept-Expand-Storehouse) - Massive item storage.
*   [Modular Fabrication Workshop](Concept-Expand-Workshop) - Metalworking, welding, and crafting.

*Note: There are also specialized expansions if you build your camp inside a Mansion, Firestation, Evac Shelter, or Military Outpost. Those utilize the existing architecture instead of the modular blueprints.*

## Integrating Manually Built Structures
If you have already built structures manually on an adjacent tile (like a custom garage, walls, or a house) and you do **not** want the game to overwrite your hard work with a blueprint:

**Do NOT use the "Expand Base" mission on that tile.** 

When you survey and select an expansion blueprint, the game will run map generation scripts that forcibly overwrite the terrain with the blueprint's layout, potentially destroying your walls, roofs, and placed furniture.

Instead, you can naturally integrate your manually built structures into the camp by simply using **Zones**. The camp's bulletin board has a reach of **60 tiles** (a little over 2 overmap tiles in each direction). 

To include your manual buildings in the camp's logistics:
1. Open the Zone Manager (`Y`).
2. Place zones such as `Camp Storage`, `Camp Food`, or `Farming: Plot` inside your manually built structure.
3. Your camp companions will automatically recognize these zones, store loot there, and utilize the area without you ever needing to formally "Expand" into that tile via the bulletin board. 

If you still want to build modular expansions to unlock specific recipes, just survey a *different* empty tile for the expansion and keep your custom building for generic storage or manual crafting!
