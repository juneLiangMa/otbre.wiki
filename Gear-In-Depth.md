# Gear Basic Properties
All gear should have a name, approximate size, and basic description.
All gear should provide at least 1 specific function.

# Sizes
Items should all fit into the canvas bag the characters start with. Some items require 2 hands. Some require hands and eyes (like the tracker, which is useless if you aren't putting your face down to it and looking at it, leaving you vulnerable to attack!)

In effect, what this means is items have these discrete properties with respect to size:
* 2-handed (true/false)
* Requires Vision (true/false)
* Pocketable aka Concealable (true/false) (in Battle Royale, one of the kids has a fucking crossbow. This is an example of something you cannot put in your pockets)

So the crossbow is 2-handed True, Requires Vision False (you have to use your eyes to aim and shoot it, but it's not something you read like a map or a tracker display), and Concealable False.
The Throwing Knives are 2-handed false, requires vision false, concealable true
The poison vials are 2-handed false, requires vision false, concealable true
The tracker is 2-handed true, requires vision true, concealable false

# 1 Specific Function for Weapons
All weapons in Battle Royale have an intent or design to kill. Guns, crossbows, and throwing axes all kill at range. Knives, swords, and power tools kill in close range.

Recall that characters don't have "hit points". They usually die from actually being hit by a weapon in combat, because real life humans are little meat creatures and are pretty fragile. When something doesn't kill, it should leave a specific injury (that will greatly increase the chance of death soon after).

What this means is that for weapons, it may be as simple as categorizing them into how they kill with the following related discrete categories:
* Lethal Range Melee/Near/Far
* Concealable T/F

And the following continuous attributes:
* Charges/Uses/Capacity/Ammo
* Detection probability (to model how loud a kill might be)
* Ammo Recoverable Probability

So for example, poison pills would be: Lethal Range Melee (you don't beat people with pills but the victim has to be close enough to be force fed or tricked into eating them, which is for our purposes considered "melee"), Concealable Lethal T, Charges (some number, however many are in the bottle), detection probability 0 (poison is tricky, maybe this should be modeled a different way?), Recoverable probability of 0. 

But a Uzi might be Lethal Range M, Concealable False (up for debate, maybe you can hide this in your bag or coat and still have access to it? But I would lean False), Charges 2 clips of 60 rounds (or whatever you make up to be in the bag, maybe it's a gun with only 1 bullet!), Detection probability of 0.9 (even far away, a gunshot will ring out and people will know there's a gun involved), recovery probability of 0

And a crossbow might be Lethal Range Far, Concealable F, Ammo 5 bolts, Detection probability 0.3 (it's pretty quiet but the death is violent), ammo recovery probability is 0.4 (not guaranteed, it might go through the body, it might be unusable after striking the victim, etc.)

# 1 Specific Function for Non-Weapons
All non-weapon items in Battle Royale do something specific. The tracker device shows where nearby enemies are. The map enumerates the various coordinates that are being called out as danger zones. The paper fan...is a paper fan (in this simulation this might be the null case where an item has no specific use).

For these items, probably there aren't that many universal categories to organize their function. We probably just need to custom code the behavior per item.

There is the possibility of stat-boost type items, but I think those are pretty boring. Since everything is probabilistic, it may be unsatisfying to get a boost to something and still fail a roll. If it doesn't have 1 unique function, it probably doesn't deserve to be in the simulation.

This might also mean some items interact with other items. If you have both the tracker and signal jammer, that is a unique interaction. If you have the body armor, that interacts with all guns...once. These behaviors, again, probably just need to be specifically curated and coded to be unique enough to justify existing in the game.