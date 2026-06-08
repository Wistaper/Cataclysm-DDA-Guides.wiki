# Fungal Infection

Fungal Infection (mechanically represented by the `fungus` and `spores` effects) is a dangerous status effect in Cataclysm-DDA that represents parasitic fungal spores taking root in a living host.

[source: references/source/Cataclysm-DDA/data/json/effects.json#L2306-L2322]

## Quick Navigation
- [Player Characters](#player-characters)
- [Monsters & NPCs](#monsters--npcs)
- [Fungalization Map](#fungalization-map)

## Player Characters

### Trigger
Players can contract a fungal infection in several ways:
- **Spore Exposure:** Being caught in a spore cloud or being attacked by a spore-emitting monster can apply the `spores` effect. If the player is not immune, these spores have a chance to take root and convert into a full `fungus` effect.
- **Physical Attacks:** Fungal monsters possess special attacks (such as barbed tendrils) that can inject spores directly into the bloodstream upon dealing damage.
- **Consumption:** Eating certain raw or contaminated fungal matter can directly apply the infection.
[source: references/source/Cataclysm-DDA/src/fungal_effects.cpp#L42-L100]
[source: references/source/Cataclysm-DDA/src/player_hardcoded_effects.cpp#L141-L149]

### Development & Symptoms
The infection progressively worsens over time, grouped into three distinct phases based on its intensity:

1. **Intensity 1 (0-6 hours):** The host begins coughing and feeling nauseous, accompanied by the persistent smell and taste of mushrooms.
2. **Intensity 2 (6-12 hours):** The infection takes a severe physical toll. The host will experience violent spasms that cause torso damage and action point loss. The host frequently vomits a thick, gray goop, which causes severe hunger, thirst, and further torso damage (mitigated slightly by high Strength).
3. **Intensity 3 (12+ hours):** The terminal stage. The host begins vomiting live spores that actively fungalize the surrounding terrain. Eventually, the infection causes the host's arms to violently bulge and burst open with fungal stalks, instantly breaking both arms permanently.
[source: references/source/Cataclysm-DDA/src/player_hardcoded_effects.cpp#L187-L270]

### Prevention & Cure
- The `M_IMMUNE` (Mushroom Immune) trait prevents contracting the infection entirely.
- The `POISRESIST` trait slightly resists and slows down the progression of the infection.
- **Antifungal Drug** (`antifungal`): This is the primary and direct medical cure. Taking medications that grant the `antifungal` effect will reverse the progression of the fungus, eventually curing it entirely. [source: references/source/Cataclysm-DDA/data/json/items/comestibles/med.json]
- **Blood Filter CBM** (`bio_blood_filter`): Activating this bionic can purge the infection from the bloodstream. [source: references/source/Cataclysm-DDA/data/help/texts.json]

*(Note: Certain items like Concentrated Acetic Acid (`acetic_acid`) and Triffid Antifungal Sac (`triffid_antifungal`) describe themselves as antifungal agents but require chemistry refinement to craft actual drugs before medical use.)*

## Monsters & NPCs

Monsters interact with fungal spores entirely differently than the player. They do not slowly succumb to a progressive effect.

### Trigger & Procedure
When a monster is exposed to spores (e.g., via `fungalize` triggers):
1. The game checks if the monster is made of susceptible materials (`flesh`, `hflesh`, `veggy`, `iflesh`, or `bone`). Mechanical or anomalous creatures (like robots or blobs) are unaffected.
2. The game checks if the monster has the `NO_FUNG_DMG` flag. If so, they are immune.
3. If susceptible, the game checks for a `fungalize_into` property in the monster's JSON definition.
   - **If present:** The monster instantly transforms (polymorphs) into its fungal variant (e.g., a standard zombie instantly becomes a fungal zombie).
   - **If missing:** The monster resists the immediate transformation but suffers 25-50 torso damage and is stunned for 1-3 turns. Repeated exposure can quickly kill these monsters outright.
[source: references/source/Cataclysm-DDA/src/monster.cpp#L3296-L3324]
[source: references/source/Cataclysm-DDA/src/fungal_effects.cpp#L45-L54]

## Fungalization Map

When monsters are successfully fungalized, they polymorph into specific fungal variants. The relations (`fungalize_into`) are mapped below:

```mermaid
flowchart LR
    %% Humans & Zombies
    Zombies["Standard Zombies<br/>(mon_zombie, mon_zombie_cop, mon_zombie_hulk, etc.)"] --> mon_zombie_fungus
    Children["Child Zombies<br/>(mon_zombie_child, mon_zombie_creepy, etc.)"] --> mon_zombie_child_fungus
    Boomers["Boomers<br/>(mon_boomer, mon_boomer_huge)"] --> mon_boomer_fungus
    Gasbags["Gasbags<br/>(mon_zombie_gasbag, etc.)"] --> mon_zombie_gasbag_fungus
    Skeletons["Skeletons<br/>(mon_skeleton, mon_skeleton_electric)"] --> mon_skeleton_fungus
    SkelBrute[mon_skeleton_brute] --> mon_skeleton_brute_fungus
    SkelHulk[mon_skeleton_hulk] --> mon_skeleton_hulk_fungus
    Crawler[mon_zombie_crawler] --> mon_zombie_crawler_fungal
    Fat[mon_zombie_fat] --> mon_zombie_fat_fungus
    Rot[mon_zombie_rot] --> mon_zombie_rot_fungal
    Tough[mon_zombie_tough] --> mon_zombie_tough_fungal
    Runner[mon_zombie_runner] --> mon_zombie_runner_fungal
    Smoker[mon_zombie_smoker] --> mon_zombie_smoker_fungus
    Wretch[mon_zombie_wretch] --> mon_fungal_wretch
    Beekeeper[mon_beekeeper] --> mon_beekeeper_fungal

    %% Feral Humans
    FeralPipe[mon_feral_human_pipe] --> mon_feral_human_pipe_fungal_infected
    FeralCrowbar[mon_feral_human_crowbar] --> mon_feral_human_crowbar_fungal_infected
    FeralAxe[mon_feral_human_axe] --> mon_feral_human_axe_fungal_infected
    FeralCop[mon_feral_cop] --> mon_feral_cop_fungal_infected

    %% Animals
    Dogs["Zombie Dogs<br/>(mon_zombie_dog, etc.)"] --> mon_zombie_dog_fungus
    Zoose[mon_zoose] --> mon_zoose_fungus
    Zougar[mon_zougar] --> mon_zougar_fungus
    Zhorse[mon_zombie_horse] --> mon_zombie_horse_fungus
    Ziger[mon_ziger] --> mon_ziger_fungus
    Zeer[mon_zeer] --> mon_zeer_fungus
    Zeindeer[mon_zeindeer] --> mon_zeindeer_fungus
    Raptor[mon_spawn_raptor] --> mon_fungal_raptor

    %% Insects & Spiders
    Spiders["Giant Spiders<br/>(mon_spider_cellar_giant, mon_spider_widow_giant, etc.)"] --> mon_spider_fungus
    Ants["Ants<br/>(mon_ant, mon_ant_soldier, etc.)"] --> mon_ant_fungus
    Bees["Bees<br/>(mon_bee, mon_bee_small, mon_bee_mega)"] --> mon_bee_fungus_variants["mon_bee_fungus (and variants)"]
    Wasps["Wasps<br/>(mon_wasp, mon_wasp_queen, etc.)"] --> mon_wasp_fungus_variants["mon_wasp_fungus (and variants)"]

    %% Triffids
    Triffids["Triffids<br/>(mon_triffid, mon_triffid_young, mon_triffid_queen)"] --> mon_fungaloid
```
[source: references/source/Cataclysm-DDA/data/json/monsters/]
