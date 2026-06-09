# Radiation & Rad Sickness

Radiation in Cataclysm-DDA is an invisible environmental hazard. Accumulating radiation (tracked internally as `radiation` or "rads") leads to Acute Radiation Syndrome (Rad Sickness), spontaneous genetic mutation, and eventually death.

## Accumulation
Characters accumulate radiation when exposed to radioactive materials (like plutonium), specific artifacts, highly irradiated monsters, or specific map tiles (such as nuclear craters). The game tracks this via the `get_rad()` function.
[source: references/source/Cataclysm-DDA/src/character.cpp#L10682-L10693]

## Symptoms & Effects
Radiation sickness is processed systematically over time. The effects become increasingly severe as the player's rad count rises:

- **Mild Exposure (Rads > 50):** The player has a low, recurring chance to vomit. Vomiting purges a minuscule amount of radiation (1 rad).
- **Immune Suppression:** If rads are above 0, the player's hidden daily health modifier takes a significant penalty, making them highly susceptible to ordinary illnesses (like the common cold).
- **Severe Exposure (Rads > 200):** The player begins to suffer continuous physical breakdown. They will periodically take raw damage across all body parts (`hurtall(1)`) while the radiation slowly dissipates.
[source: references/source/Cataclysm-DDA/src/suffer.cpp#L1140-L1190]

## Spontaneous Mutation
One of the most dangerous side effects of radiation is uncontrollable genetic mutation. The game checks every 15 minutes for a spontaneous mutation trigger. 
- The chance scales linearly with the player's current rad level.
- At 100 rads, there is a 1% chance every 15 minutes.
- At 1000 rads, it jumps to 10%.
- At 2000 rads (the hard cap), there is a 20% chance to spontaneously mutate every 15 minutes.
[source: references/source/Cataclysm-DDA/src/suffer.cpp#L1147-L1155]

## Radiogenic Healing
The `RADIOGENIC` mutation fundamentally flips the mechanics of radiation. A character with this trait no longer suffers health decay from radiation. Instead, radiation acts as an accelerated healing factor, continuously restoring health points while slowly draining their accumulated rads.
[source: references/source/Cataclysm-DDA/src/suffer.cpp#L1163-L1174]
