# Fire Mechanics and Spreading

Fire in Cataclysm-DDA is a highly volatile and dynamic system. While essential for cooking, crafting, and warmth, a fire that escapes its containment can rapidly destroy buildings, items, and the player.

## Fire Spread Conditions
Fire (`fd_fire`) spreads organically based on its intensity, environmental factors, and the physical properties of the tiles it touches.

### 1. Intensity Levels
Fire exists in three stages of intensity, which dictate how it behaves:
- **Intensity 1 (Small Fire):** Cannot spread to adjacent tiles. It simply burns the fuel on its current tile. If sufficient fuel is present, it will grow to Intensity 2.
- **Intensity 2 (Moderate Fire):** Can spread horizontally. It will randomly ignite adjacent tiles if they contain flammable terrain, flammable furniture, spider webs (`fd_web`), or flammable items dropped on the ground.
- **Intensity 3 (Raging Fire):** Spreads rapidly horizontally. Uniquely, a raging fire can also **spread vertically** to the z-level above you if the ceiling is flammable or if there is no floor above.

### 2. Environmental Factors
- **Wind:** Fire is heavily influenced by wind. Wind direction determines which adjacent tiles the fire is most likely to jump to. High wind power also acts as a natural bellows, feeding the fire oxygen, increasing its duration, and generating much more smoke.
- **Pits:** A fire built inside a pit (`t_pit`) is semi-contained. It cannot spread horizontally to adjacent non-pit tiles.
- **Sealed Containers:** If an item is inside a sealed container that does not allow field effects, the fire cannot consume it.

### 3. Total Containment (Safe Fires)
Fire will **never** spread if it is ignited on a tile or furniture piece possessing the `FIRE_CONTAINER` flag. Examples include:
- Braziers
- Wood Stoves
- Ovens
- Stone Fireplaces
*Note: Dropping highly explosive items into a contained fire can still destroy the container, releasing the fire.*

---

## Eligible Tiles and Burn Flags
When a fire occupies a tile, it checks the underlying terrain and furniture for specific JSON flags to see if it can feed on them and spread.

| Flag | Behavior | Examples |
| :--- | :--- | :--- |
| `FLAMMABLE` | Feeds the fire rapidly. Has a high chance of igniting and a high chance of being completely destroyed if the fire reaches intensity 2+. | Wooden walls, wooden doors, wooden fences. |
| `FLAMMABLE_ASH` | Burns rapidly and is easily destroyed, but leaves behind an ash field (`f_ash` or `item("ash")`) when consumed. | Primitive floors, thatch roofs, log walls. |
| `FLAMMABLE_HARD` | Harder to ignite and burns slower than standard flammable materials. However, prolonged exposure to a raging fire will still destroy it. | Treated wooden floors, waxed floors, palisade walls. |
| `NO_FLOOR` | If a raging fire (Intensity 3) is beneath a tile with this flag (an open air tile), the flames will physically jump up a z-level. | Open air, ledges. |

---

## ⚠️ Base Building Warning Table ⚠️
When constructing your own base, be highly aware of the materials you use. Many standard player-built structures will allow a fire to spread and completely destroy your hard work if a fire is lit outside of a safe container.

| Player-Built Structure | Flammability Level | Risk |
| :--- | :--- | :--- |
| **Wooden Floor** (`t_floor`) | `FLAMMABLE_HARD` | Moderate. Will eventually catch fire and burn away if exposed to an open flame. |
| **Primitive Floor** (`t_floor_primitive`) | `FLAMMABLE_ASH` | High. Burns quickly and collapses into ash. |
| **Wooden Wall** (`t_wood_wall`) | `FLAMMABLE` | High. Excellent fuel for a fire; will quickly spread horizontally and vertically. |
| **Log Wall** (`t_log_wall`) | `FLAMMABLE_ASH` | High. Massive fuel source that leaves behind ash. |
| **Wooden Doors & Windows** | `FLAMMABLE` | High. Often the weakest link in a brick or stone building, allowing fire to jump inside. |
| **Palisade Walls** | `FLAMMABLE_HARD` | Moderate. Sturdy against attacks, but a raging fire nearby will still ignite them over time. |
| **Dirt Floor** (`t_dirtfloor`) | **None** *(but the roof is flammable!)* | Low. The dirt itself won't burn, but a raging fire could ignite the wooden roof overhead. |

**Best Practice:** Always build your indoor fires inside an Oven, Wood Stove, or Brazier. If you must build a fire on the ground, dig a pit (`t_pit`) first and ensure there are no items, webs, or wooden walls directly adjacent to it.
