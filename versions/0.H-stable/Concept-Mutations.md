# Concept: Mutations & Mutagens

Mutations in Cataclysm-DDA allow characters to break past human limitations by altering their genetics, gaining access to powerful traits—but often at the cost of monstrous drawbacks. Mutagens are the primary mechanic to trigger these changes.

## Overview
Mutations are profound genetic alterations that provide the player with unique perks or penalties, changing how they interact with the world. While some mutations can occur naturally (e.g., from radiation exposure), the most reliable and profound mutations come from intentional consumption of **Mutagens**.

Mutations are grouped into different **Categories** (also known as Lineages). As players undergo more mutations, they become closer to specific lineages, potentially crossing thresholds into post-human states.

## Mutagens and Vitamins
The mutation system relies on the **vitamin system** under the hood. Mutagens provide specific "mutagen vitamins" (e.g., general `mutagen`, or category-specific ones like `mutagen_beast` or `mutagen_alpha`).

### The Catalyst and Primer System
To safely and intentionally mutate, players generally need a combination of primers and catalysts:
1. **Mutagenic Primer**: Directs the mutation toward a specific category or lineage (e.g., Beast, Bird, Alpha). Consuming these gives you the lineage-specific vitamin.
2. **Mutagenic Catalyst**: The engine of the mutation process. It gives you the base `mutagen` vitamin. 

When your base `mutagen` vitamin level reaches a sufficient threshold (typically around `450`), your body initiates the **CHANGING** state. During this time, every few hours, the body will consume some of the mutagen vitamin to forcefully mutate a trait. If you have a specific primer in your system, the mutation will try to select a trait from that specific lineage.

> [!WARNING]
> Mutagens have a high addiction potential and drastically lower your health stat. Overdosing or constantly injecting mutagens will severely compromise your immune system and stamina regeneration.

## Mutation Categories (Lineages)
There are dozens of mutation lineages available. Some of the most notable include:
* **Alpha**: The peak of human potential. Enhances baseline stats symmetrically without turning you into a monster. 
* **Medical**: Built for survival. Reduces pain, enhances healing, and grants immunity to many diseases, but deadens emotions and physical senses.
* **Beast**: Embraces wild animalistic traits. Provides strength, fur, and enhanced senses, but imposes dietary restrictions and psychological changes.
* **Lupine**: Wolf-like mutations. Excellent pack hunters, good cold resistance, and high stamina.
* **Ursine**: Bear-like mutations. Enormous strength, bulk, and hibernation traits, but requires massive caloric intake.
* **Bird**: Avian traits. Grants high speed, perception, and potentially the ability to fly or glide, at the cost of frailty and weight restrictions.
* **Slime**: Amorphous blob mutations. High environmental resistances and physical flexibility, but equipment fitting becomes extremely difficult.

*Note: There are many more, including Insect, Spider, Rat, Cephalopod, Feline, Plant, and Troglobite.*

## Thresholds
If you consume enough mutagens of a specific lineage and gather enough traits from it, you may eventually hit a **Threshold**. Threshold mutations permanently lock you into that lineage, preventing you from crossing the threshold of any other lineage. 

Threshold mutations are incredibly powerful, defining features of a lineage (such as growing full wings to fly or becoming fully integrated into the Mycus). However, passing a threshold often strips away your remaining humanity.

## Purifier
If you receive unwanted mutations or wish to cure your genetic instability, you can use a **Purifier**. Purifiers actively remove mutation traits and drain your mutagen vitamin levels, pushing you back toward a baseline human state. However, they cannot reverse threshold-locked mutations.
