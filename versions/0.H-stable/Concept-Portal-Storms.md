# Portal Storms

Portal Storms are localized, reality-bending weather anomalies in Cataclysm-DDA. Unlike conventional weather, Portal Storms tear at the fabric of reality, causing severe environmental distortions and allowing Nether creatures to pour into the world.

## Trigger & Frequency
Portal Storms occur on a cyclical schedule governed by internal effect-on-condition (EOC) variables (`ps_min_woc` and `ps_max_woc`). Naturally, a storm will trigger randomly every **5 to 18 in-game days**. 
[source: references/source/Cataclysm-DDA/data/json/effects_on_condition/nether_eocs/portal_storm_effect_on_condition.json#L26-L27]

## Progression
A Portal Storm operates in distinct phases:

1. **Early Portal Storm (Warning Phase):** The sky changes and the atmosphere becomes oppressive. Players who are outdoors and awake will receive ominous, escalating messages (e.g., *"Reality is breaking!"*). This phase provides a narrow window for the player to find shelter.
2. **Portal Storm (Main Event):** The storm reaches its peak. During this phase, distance to the `portal_storm_center` is calculated. The severity of the storm's effects scales based on how close the player is to the epicenter.
3. **Cancellation:** When the duration ends, the storm abruptly ceases with the message: *"As suddenly as it began, the portal storm fades. Reality returns to normal. Hopefully the scarring is minimal..."*
[source: references/source/Cataclysm-DDA/data/json/effects_on_condition/nether_eocs/portal_storm_effect_on_condition.json#L205-L232]

## Mechanics & Survival
- **Line of Sight & Shelter:** The core mechanics of a Portal Storm constantly check if the player is outdoors (`u_is_outside`), awake, and can see. 
- **Consequences of Exposure:** Standing in a Portal Storm continuously spawns Nether anomalous creatures (such as the Person, memories, or floating polyhedrons). The environment can shift drastically, and the player will be subjected to intense psychological and physical trauma.
- **Survival:** The primary method of surviving a Portal Storm is to stay indoors, away from windows, and preferably sleep through the duration. The storm's EOCs explicitly ignore characters who are sheltered or asleep.
