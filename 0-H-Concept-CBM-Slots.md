# Bionic Slots (CBM Capacity)

In Cataclysm-DDA, the human body has a finite amount of internal space. When installing Compact Bionic Modules (CBMs), they consume **bionic slots** within specific body parts. If a body part runs out of free slots, no further CBMs can be installed in that area.

## Base Body Part Capacities
Every biological body part has a strictly defined maximum number of bionic slots. The base capacities for a standard human are as follows:

- **Torso:** 80 slots
- **Legs (Left/Right):** 30 slots each
- **Arms (Left/Right):** 20 slots each
- **Head:** 18 slots
- **Feet (Left/Right):** 7 slots each
- **Hands (Left/Right):** 5 slots each
- **Eyes:** 4 slots
- **Mouth:** 4 slots
[source: references/source/Cataclysm-DDA/data/json/body_parts.json]

## Slot Consumption
Each CBM defines its space requirements via the `occupied_bodyparts` property in its JSON definition. 
- A simple bionic (like an upgraded battery) might only consume 4 slots in the torso.
- A complex, full-body bionic (like Titanium Skeletal Bracing) will consume slots across multiple body parts simultaneously (e.g., Torso, Arms, and Legs).

When attempting to install a CBM, the game calculates if there are enough free slots in **all** required body parts:
```cpp
const int lacked_slots = elem.second - get_free_bionics_slots( elem.first );
```
If `lacked_slots > 0` for any required body part, the installation is blocked.
[source: references/source/Cataclysm-DDA/src/bionics.cpp#L2787-L2789]

## Modifying Slot Capacity
While base slots are static, biological mutations can alter your body's internal space through the `bionic_slot_bonus` property.
- **Physical Alterations:** Mutations that drastically change your anatomy (such as extreme insectoid or cephalopod traits) may penalize your bionic slots, representing an incompatible biology.
- **Size Changes:** Mutations that increase your overall bulk or body part size may grant bonus slots.

The total slots for any given body part are calculated as:
`Base Body Part Slots + Mutation Bonuses`
[source: references/source/Cataclysm-DDA/src/bionics.cpp#L2802]

### Game Options
Players who prefer not to deal with these spatial limitations can disable them entirely. The world setting `CBM_SLOTS_ENABLED` (enabled by default) governs this system. If toggled off in the game options, characters can install an unlimited number of CBMs without capacity restrictions.
