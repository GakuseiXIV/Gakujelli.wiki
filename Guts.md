# Guts
Guts is a mechanic added by Gakujelli that reduces the damage taken by entities when their health is lower. Each entity has a Guts rating, with players having 2 by default and mobs having 1, while passive creatures have a value of 0.
So with this in mind, if a player takes 10 damage at 20 health, they take 10 damage. But, if they take 10 damage at 10 health, they won't actually take 10 damage - instead, they'll take 8.5 damage.

## Technical

### Bonuses
#### Mob Bonus
Mobs, by default, get a base Guts rating of 1. This bonus, though, only applies to mobs that extend the MobEntity class, so not all modded mobs (and maybe some vanilla mobs) might not get this value.
#### Health Bonus
Entities with 100 health or more will automatically get an increased Guts rating. Since the Warden's max health is 500, it gains a whopping +5 points to Guts - though Guts is capped at 5, so the Warden has 5 Guts. The Ender Dragon has 200 max health, so it has a Guts bonus of 2. 
For those curious, here are all the Guts ratings of the boss mobs. 
|Boss|Guts|
|---|---|
|Ender Dragon|3|
|Elder Guardian|1|
|Warden|5|
|Wither|4|

### Damage Values

Here are the calculations for how much damage is dealt depending on health %.

|Guts|≤70% Health|≤60% Health|≤50% Health|≤40% Health|≤30% Health|≤20% Health|≤10% Health|
|----|-----------|-----------|-----------|-----------|-----------|-----------|-----------|
|0   |97%        |92%        |89%        |84%        |75%        |66%        |56%        |
|1   |96%        |91%        |87%        |82%        |72%        |63%        |53%        |
|2   |95%        |90%        |85%        |80%        |69%        |60%        |50%        |
|3   |94%        |89%        |83%        |78%        |66%        |57%        |47%        |
|4   |93%        |88%        |81%        |76%        |63%        |54%        |44%        |
|5   |92%        |87%        |79%        |74%        |60%        |51%        |41%        |

_(Note: all values have been rounded, therefore not entirely accurate)_

## Strategy
The Guts mechanic is not dictated by a linear function. So for example, if you take 10 damage at 10 health, you only take 8.5 damage, but taking the same amount of damage at 9 health still deals 8.5 damage. Because of this, it is best to deal large amounts of damage in one hit rather than more consistent damage, as small damage will increase damage reduction through Guts. 
Also, Guts will make all damage have a minimum of 1, so some attacks might actually deal more damage than before (This is subject to change).