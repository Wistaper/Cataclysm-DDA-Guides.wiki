# Missing Calories: Understanding Faction Camp Food Distribution

Players often notice a frustrating issue when trying to deposit food into the faction camp larder: the game will show a success message like *"You distribute 4743 kcal worth of food to your companions"*, but checking the bulletin board reveals that the larder's calorie count hasn't increased at all. 

This is most commonly observed when comparing food cooked by the player versus food cooked by an NPC companion (e.g., a player's *cooked meat (hot)* vs an NPC's *cooked meat (fresh)*).

## The Cause: The "Same-Day" Expiration Bug

The core reason for this discrepancy lies in how the basecamp calculates food expiration when converting deposited food into the larder's internal records.

When perishable food is added to the basecamp, the camp must record when that food will rot. However, to simplify internal tracking, the game **truncates the expiration time down to the start of the day (midnight)**. 

Take a look at the basecamp food rot calculation logic in `src/faction_camp.cpp`:

```cpp
static time_point rot_time( const item &it, item *const container )
{
    // ... (Code handling non-perishables and containers omitted)
    
    const time_duration rots_in = ( it.get_shelf_life() - it.get_rot() ) / spoil_mod;

    // truncate to nearest day (gross)
    return ( ( calendar::turn + rots_in ) / 1_days ) * 1_days;
}
```

Because of this truncation, if the food you are adding is going to expire *sometime today*, truncating its expiration to midnight causes the game to evaluate the food as **already expired** at the moment it was deposited! The basecamp logic essentially thinks, "This food spoiled at 12:00 AM this morning," and silently discards the calories—even though it just passed the freshness check and generated a success message in your message log.

## Player-Crafted vs. NPC-Crafted Food

Why does this happen to the player's food but not the NPC's?

**Player-Crafted Food:**
When you craft food (such as frying frozen meat from a fridge), the resulting meal **inherits the age and rot** of its ingredients. Because the ingredients aren't perfectly fresh, the final meal has a significantly shortened shelf life. This reduced lifespan frequently means the food will expire later that exact same day, causing it to fall victim to the truncation bug.

**NPC-Crafted Food:**
When you order an NPC to cook food via a basecamp mission, the game generates the food *at the exact moment they leave for the mission*. This food is generated perfectly `(fresh)` with zero inherited rot. Because it has its absolute maximum shelf life, its expiration date extends well into the following days. It easily survives the midnight truncation math and is successfully credited to the larder upon returning to camp.

## Workarounds
Until this mathematical quirk is patched, you can ensure your food is successfully counted by following these tips:
1. **Let NPCs do the cooking:** Basecamp cooking missions generate fresh food that ignores the rot of the components used.
2. **Deposit non-perishable foods:** Dehydrated meat, canned goods, flour, and other non-perishables bypass rot calculations entirely (`rot_time` immediately returns `calendar::turn_zero`) and are always safely deposited.
3. **Use perfectly fresh ingredients:** If you must cook the food yourself, use freshly butchered or perfectly preserved ingredients to maximize the shelf life of the resulting meal so it survives past the current day.
