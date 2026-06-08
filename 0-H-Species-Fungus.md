# Species: FUNGUS

## Overview
`FUNGUS` is a distinct biological species definition within Cataclysm-DDA representing all fungal-aligned creatures and infected hosts.
[source: references/source/Cataclysm-DDA/data/json/species.json::FUNGUS]

## Fear Triggers
Like many creatures, fungal entities have specific behaviors when threatened. Members of the `FUNGUS` species typically fear:
- `HURT`
- `FIRE`
[source: references/source/Cataclysm-DDA/data/json/species.json#L80-L85]

## Notable Monsters
Various entities are classified under or acquire the `FUNGUS` species tag:
- **Pure Fungal Entities**: Fungaloids, fungal fighters, spore clouds, and other native fungal organisms.
  [source: references/source/Cataclysm-DDA/data/json/monsters/fungus.json]
- **Fungal Zombies**: Undead that have been completely overrun and assimilated by fungal spores.
  [source: references/source/Cataclysm-DDA/data/json/monsters/fungus_zombie.json]
- **Infected Feral Humans**: Some variants of feral humans have succumbed to the infection, extending their species with `FUNGUS` and gaining resistance to fungal damage (`NO_FUNG_DMG`).
  [source: references/source/Cataclysm-DDA/data/json/monsters/feral_humans.json]

## Terrains & Furniture
The fungus drastically alters the environment, covering it with biological structures:
- **Terrain**: Includes fungal walls, fungal floors, fungal mounds, and assimilated trees. Fungal walls often structurally support themselves and can be reduced to ash if ignited.
  [source: references/source/Cataclysm-DDA/data/json/furniture_and_terrain/terrain-fungal.json]
- **Furniture**: Includes fungal blossoms, tendrils, and impenetrable clumps.
  [source: references/source/Cataclysm-DDA/data/json/furniture_and_terrain/furniture-fungal.json]

## Locations
The fungus heavily populates specific overmap areas, typically referred to as fungal zones. Notable overmap terrains include:
- Fungal Tower (`fungal_tower`)
- Fungal Bloom (`fungal_bloom`)
- Fungal Flowers (`fungal_flowers`)
[source: references/source/Cataclysm-DDA/data/json/overmap/overmap_terrain/overmap_terrain_fungal.json]

## Fungal Infection
The `fungus` effect represents an active fungal infection within a host body. On the player character, it causes an itchy sensation, decreases speed, strength, and dexterity, and will progressively worsen over time. The infection can be cured by the `antifungal` effect (usually granted by medication) and is slightly resisted by the `POISRESIST` trait. 

*(A more detailed guide on the mechanics of fungal infection on the player and other species is covered in a separate, upcoming entry).*
[source: references/source/Cataclysm-DDA/data/json/effects.json#L2306-L2322]
