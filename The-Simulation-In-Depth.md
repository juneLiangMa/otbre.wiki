# Assumptions
We have a set of characters that have some attributes.

A set of unique gear has been assigned to each character.

Let's do the loop of the simulation!

# Basic Loop

From the example given by the Hunger Games simulator linked in the Home page, events happen in the morning and evening (plus an extra pair at the beginning for the cornocopia), and the contest takes as many days as needed before everyone is dead. For Drawfee, it took 6 days, which is 14 total events, before their initial pool of 24 contestants to be whittled down to 1 Merobiba.

This is not how Battle Royale works. In the movie, the competition is a time-bounded 72 hours. If too many people remain alive at that point, everyone dies. The fixed set of time means we have to alter our approach to tracking events.

Let's pick an arbitrary time range where stuff happens that is faster than 1 day (since a range of 1 day means only 3 sets of events occur, not enough for the level of interaction and depth we eventually want to reach).

If we say 8 hours, then that is 3 divisions per day, for a total of 9 divisions. If we say 6 hours, that is 4 divisions per day or 12 total for the game, which is more in line with the Drawfee example I am working with. Let's start with 6 hour divisions.

To simplify this doc, let's just have only 8 people in the class to start, and 24 hours for the contest. This is a 1/3 scale of the full Drawfee scenario. 

Let us assume a default set of gear that includes 
* 1 map per character
* 2 guns
* 2 melee weapons
* 2 pieces of unique technology
* 1 paper fan
* 1 special key that unlocks a cache in the far end of the map

Our characters are:
1. Naruto (0.9 Br, 0.5 Ki, 0.5 Ag, 0.6 Re)
2. ProZD as Lysanderoth (0.5 Br, 0.1 Ki, 0.7 Ag, 0.4 Re)
3. The kid from Hatchet (0.5 Br, 0.5 Ki, 0.3 Ag, 0.9 Re)
4. Sasuke (0.8 Br, 0.3 Ki, 0.3 Ag, 0.7 Re, too many male protags just have this profile...)
5. Wendy from the Shining (0.4 Br, 0.7 Ki, 0.8 Ag, 0.6 Re)
6. Keegan Michael Key as the substitute teacher (0.6 Br, 0.3 Ki, 0.1 Ag, 0.5 Re)
7. Marge from Fargo (0.7 Br, 0.5 Ki, 0.3 Ag, 0.5 Re)
8. Zenitsu from Demon Slayer (0.1 Br, 0.4 Ki, 0.5 Ag, 0.3 Re) (I don't know most of the characters very well, these are all just vibes)

First, we arrange the bags of loot such that every bag has 1 map and 1 other item. Then, map each character to 1 bag. In order, send out one character at a time and *calculate their behavior*

# Calculating character behavior
Suppose our first character is Marge from Fargo. She is pretty average in our example, but she has proficiency with all guns and happened to get a pack with a gun, in this case, a handgun (medium range). Her largest magnitude state is a tie between Bravery and Agreeability (bravery at +0.2 to average, agreeability at -0.2 to average). We randomly pick that she should make a move most in alignment with her agreeability. Her negative score means she wants to move away from other people. Since there is no one near her right now (because she is the first to leave the classroom, but we'll have to figure out how to determine proximity between players), we roll a dice to see which cardinal direction she moves and she walks to a new quadrant. Done.

Second, we have Sasuke. Oh no! His pack just has the paper fan, which he is not "proficient" in and is non-lethal. His largest magnitude score is a tie between Bravery and resourcefulness, so we make a roll to determine which primary stat will motivate this action. He gets "Bravery", so he will prioritize moving towards conflict, but he doesn't know Marge because they are from different TV shows. If he did know Marge, we would assume he would know which direction she would go and automatically go towards her. Instead, he randomly rolls a direction to walk in to a new quadrant. He happens to roll the same direction as Marge...which causes a conflict.

To make the most basic case possible, whenever characters are in the same quadrant together we will just call that a conflict. In a conflict, we make rolls with skills to determine if the conflict is violent or not, and then roll with weapons if needed to determine who dies.

Sasuke vs Marge from Fargo, let's compare how different their scores are. Sasuke is +0.1 bravery, -0.2 Kindness, tied in agreeability, and +0.2 resourceful. They do not know each other, so no existing relationship takes priority (if they did know each other as friends, they might automatically pair up to form a Group, for example).

The delta of Agreeability and Resourcefulness are tied for these two, so we roll to see which stat dominates this encounter. Kindness is selected at random. Sasuke is less kind than average, and less kind than Marge, who herself is of average kindness. We pull an encounter text from the set of encounters we have written for average kindness vs below average kindness...

The text of the encounter says something like:
"kind_avg attempts to greet kind_low. Roll agreeability test, if delta of agreeability is small, (come back to this i need to think about how this mechanically should work...)



