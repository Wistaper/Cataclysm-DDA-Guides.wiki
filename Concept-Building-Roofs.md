# Building Roofs: Wooden Floors vs Dirt Floors

When building shelters in Cataclysm-DDA, players often notice two distinct construction recipes that seem to do the same thing: **Build Roof** and **Build Roof Over Dirt Floor**. While their names might suggest they are duplicates, they serve very different mechanical and resource-management purposes.

## 1. What is the difference and why do resource requirements differ?
In Cataclysm-DDA, building an indoor structure abstracts both the floor you walk on and the ceiling above your head into a single terrain tile on your current z-level.

*   **Build Roof (`constr_floor`)**: This recipe builds **both** a wooden floor underfoot and a wooden ceiling overhead. The resulting terrain is a standard finished wooden floor (`t_floor`). Because you are building both the floor and the roof, it requires significantly more resources (wood panels, wood sheets, 2x4s, and 40 nails).
*   **Build Roof Over Dirt Floor (`constr_dirtfloor`)**: This recipe **only** builds the wooden ceiling overhead. The ground you walk on remains exposed, tamped earth (`t_dirtfloor`). Because you are skipping the wooden flooring, it requires drastically fewer resources (only 1 wood panel, a few 2x4s, and 20 nails).
[source: references/source/Cataclysm-DDA/data/json/construction.json#L1604-L1614]
[source: references/source/Cataclysm-DDA/data/json/construction.json#L1651-L1662]

## 2. Does it create a floor on the z-level above?
**Yes.** Cataclysm-DDA is a 3D game. Both terrain definitions include a hardcoded `roof` property and the `INDOORS` flag. 

*   When you **Build Roof**, the current tile becomes a wooden floor (`t_floor`), and the game engine automatically generates a treated wood roof (`t_wood_treated_roof`) on the z-level directly above you.
*   When you **Build Roof Over Dirt Floor**, the current tile becomes an indoor dirt floor (`t_dirtfloor`), and the game engine generates a shingle flat roof (`t_shingle_flat_roof`) on the z-level directly above you.

In both cases, you gain the benefits of being indoors (weather protection, temperature insulation, and blocking line-of-sight from flying enemies), and you can physically climb to the z-level above to walk on the roof you just built.
[source: references/source/Cataclysm-DDA/data/json/furniture_and_terrain/terrain-floors-indoor.json#L506-L517]
[source: references/source/Cataclysm-DDA/data/json/furniture_and_terrain/terrain-floors-indoor.json#L593-L604]

## 3. Intended Mechanics vs Duplicates
These are **not** duplicate recipes; they are fully intended features designed to offer players a choice based on their situation:

*   **Early-Game Survival:** Finding enough nails and processed wood to build a fully floored cabin can take days. Building a roof over a dirt floor allows you to quickly enclose a space and escape the rain or winter cold with minimal scavenging.
*   **Resource Conservation:** If you are building a barn, a garage, or a simple storage shed, you don't need a finished wooden floor. A dirt floor with a roof serves the purpose perfectly while saving your precious nails for more important tasks.
*   **Aesthetics:** A dirt floor still possesses the `DIGGABLE` flag, meaning you can still dig shallow pits or plant indoor crops, which is impossible on a finished wooden floor.
