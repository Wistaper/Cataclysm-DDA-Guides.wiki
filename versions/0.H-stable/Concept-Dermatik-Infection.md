# Dermatik Parasitic Infection

Dermatik Parasitic Infection (mechanically represented by the `dermatik` effect) is a gruesome status effect in Cataclysm-DDA where a player is injected with parasitic insect eggs that incubate beneath the skin before violently hatching.

## Trigger
The infection is typically contracted when a player is attacked by dermatik insects (such as the standard `mon_dermatik`). These insects possess a special attack that stings the player and directly injects eggs into their body.
[source: references/source/Cataclysm-DDA/src/monattack.cpp#L2401]

## Incubation & Symptoms
The infection operates on a timer and progresses through several increasingly debilitating stages until the eggs hatch:

1. **Formication & Itching (0 - 24 hours):** Throughout the incubation period, the player has a chance to develop the `formication` effect. This causes intense phantom itching, described as "insects crawling under the skin". Scratching the itch forces the player to lose action points (moves), suffer pain, and take minor physical damage to the affected body part.
2. **Nausea (Up to 24 hours):** As the larvae grow, the player occasionally vomits.
3. **The Hatching (At 24 hours):** After 24 in-game hours, the larvae mature and violently chew their way out of the player's flesh. 
   - The player suffers immense pain and takes significant torso damage.
   - 1 to 3 Dermatik Larvae (`mon_dermatik_larva`) will spawn adjacent to the player. The exact number scales with the player's maximum Strength. 
   - Interestingly, there is a 1 in 3 chance that each hatched larva will imprint on the player as a friendly pet.
   - Upon hatching, the infection effect is removed.
[source: references/source/Cataclysm-DDA/src/player_hardcoded_effects.cpp#L1245-L1302]

## Prevention & Cure
- **Antiparasitic Medication:** Consuming items with the `antiparasitic` use action instantly kills the incubating eggs, removing the `dermatik` effect and curing the formication. The prompt reads: *"The itching sensation under your skin fades away."*
- **Immunity Traits:** Mutations such as Parasite Immune (`PARAIMMUNE`) or Acid Blood (`ACIDBLOOD`) make the host entirely inhospitable to the eggs. If a player gains these traits while infected, the infection is immediately purged.
[source: references/source/Cataclysm-DDA/src/iuse.cpp#L772-L775]
[source: references/source/Cataclysm-DDA/src/character.cpp#L10839-L10856]
