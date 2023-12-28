# Basic Attributes
A character should always have:
* Name
* A way of being represented (an image portrait, a single ASCII character a la Dwarf Fortress, something entirely different)

In the original Battle Royale, some students are braver than others, some are more cruel, some are so hopeless that they immediately kill themselves. Some possess specific skills that help them do certain things in the course of the game.

Some basic ideas for attributes:
# Continuous Attributes
Attributes that describe something about the character on a sliding scale from 0 to 1. (I'm using a scale of 0 to 1 instead of, say, 1-10 or 1-100 because it's easy to change the fidelity of the stat by just adding more places after the decimal and multiplying it by whatever factor of 10 you want. So in these examples I'm just using 10 values of differentiation, but I could easily make it 100 later and have the existing numbers still make sense).

* Bravery (0 meaning no bravery, or basically cowardly, 1 meaning the platonic ideal of brave. Most people would be in between. This scale can also basically represent if someone "fights" vs "flights" in dangerous situations)
* Kindness (0 meaning cruel, callous, "chaotic evil" in DnD alignment terms? 1 meaning so altruistic and generous it hurts. Most people are in between)
* Agreeability (0 meaning a lone wolf who will refuse to cooperate with others even if their interests align, 1 meaning a total people pleaser)
* Resourcefulness (0 meaning a total inability to improvise a response to a greeting, 1 being pure improvisational genius on Dropout.tv)

These 4 attributes probably describes a sufficiently detailed profile of a character, at least for starters. Using the Drawfee examples, Moonpaw probably has a Bravery of 0.8, a kindness of idk 0.5, agreeability of 0.5, and a resourcefulness of 0.6. Spheal probably has a bravery of 0.2, a kindness of idk 0.5, agreeability of 0.8, and a resourcefulness of 0.1. 
Since the average values are 0.5, we know that the average person has a total sum of 2.0 for their continuous attributes. We can compare to this value as a general heuristic of a character's relative strength. Moonpaw is a strong character with a total sum of 2.4 in scores, Spheal is a weak character with a total sum of 1.6. 

It may seem like Kindness and Agreeability have too much overlap, but I sort of envision the two values to mean distinct things. A high Kindness, low Agreeability character is someone who doesn't go with large groups but doesn't seek to harm weak or vulnerable people, and will err on the side of non-violence unless threatened first. Inversely, a high agreeability, low kindness character has a tendency to betray others and exploit weaknesses while hiding in the safety of a group.

Basically, I want kindness to represent how nice/cruel you are, and agreeability to represent the likelihood you form alliances and cooperate with others, and these two things are not the same.

# Why not use the attributes from something like DnD?
I don't want to use attributes that are too static in their meaning. I want this to be fuzzy and give somewhat unpredictable, or nondeterministic, results when running the simulator. I want to be able to describe some of the fuzzier parts of characters and then just spit out some results and it feel like it at least kind of makes sense. Something like "Intelligence" is not a useful descriptor in my mind, because in the world of Battle Royale, most of the students had at least some sort of cursory knowledge about a bunch of different things that helped and hurt them during the competition. A word like "Resourcefulness" captures what I want out of something like INT or WIS in 5e, I want it to give a way to quantify the different possible ways a character demonstrates resourcefulness. If they do that through book smarts or improv doesn't matter to the simulation so long as they have that characteristic.

Also using a scale of 0-1 means we can do some basic mathematical operations on these skills to manipulate the probabilities of success and failure. For example, we can use a score in a linear equation if we think a linear correlation between the skill value and success makes sense. But we could also use an exponential or logarithmic equation if we want to add more complexity to the math. Those kinds of differences probably only matter if you run like a bulk batch of simulations (a possible feature idea??) but it's fun to have the option of doing so.

## Discrete Attributes
Some attributes about a character really are discrete true/false values, or can be simplified as such for the purposes of this game. Some possible discrete attributes:
* Proficient in (Tool)
* Proficient in (Language)
* Wounded/Poisoned/Injured (This is time specific!)
* Awake/Asleep (this is time specific!)

In general, I want to start with a limited amount of discrete attributes as they can easily add dimensions of complexity that scale exponentially. Many discrete attributes are probably better considered as an adjustment on a continuous attribute, or as a combination of existing discrete attributes. For example, Rowan from the Drawfeeverse is a gay assassin type twink character. Instead of an attribute that's "Is gay assassin twink", the actual meaning of this attribute is probably equally summed as "Proficient in <most/all weapons?>", a higher than average Resourcefulness score, and possibly a lower than average Bravery score.

