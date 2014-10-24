Asharena is an action semi-realtime turn-based SRPG game, that involves time passing whenever you move a unit (and possibly it's followers) during it's turn. When time passes, enemy reaction attacks can be triggered on those moving units, similar to Valkyria Chronicles. Unlike Valkyria Chronicles though, anytime there's no player movement of units, the game is essentially paused (despite idle animations being played, there are no triggers). The moment a "strike" is deemed to have occured on the player units that move on that turn, the rolled results of crit/hit/miss are already pre-determined in most circumstances except for a few special cases (more on that later). Ranged reaction attacks from enemies do not deal critical damage.

At the start of every turn of a player's unit which consist of around six seconds of movement time units on average, the player is given a certain amount of athletic-based stamina points proportional to the amount of health percentage the unit currently has multiplied over the movement time units available for him for that turn. This stamina is used for determining the maximum duration allowance of any athletic activities like jumping/tumble/sprinting, etc. If the player get hit on that turn, the player unit is considered supressed and the unit loses all stamina temporarily on that turn and can no longer sprint/jump/tumble on that turn. They can only jog at the most. On the next turn, they'll have less health due to the hit and thus less stamina. Thus. a wounded unit at the start of it's turn will be unable to sprint/jump/tumble as effectively. They can also lose a certain amount of movement time units when they get hit, if the weapon has stunning/stopping power properties.

The involvement of the player is in being able to take any given route to an intended location on his turn, while at the same time trying to avoid getting hit by enemy fire.

To help him, the character has 3 basic defensive stats. These stats often range between 0-1, but can extend beyond 1 to something "beyond exceptional". 

1. Evade
2. Block
3. Parry

These stats is affected accordingly based on the type of character, training, and combination of equipment he uses. For example, holding and training with a shield can provide more block for the character. Carrying and training with a parrying type of weapon can improve parry. Training via reflexes/dodging/acrobatics can help improve the characters's evade. Certain type of heavy equipment like tower shields can obviously limit evade ability due to their size and weight, but provides huge amounts of block. Different characters have varying balances between evade/block/parry accordingly, therefore determining the kind of movement tactics they would often best adopt in combat.

If enemy attacks is triggered while you are doing quick movements like jogging, sprinting, quick-strafing, quick-back-peddling, jumping or tumbling, Evade is used. If your movement is slow like cautious-walking or crouch-walking or side-stepping/back-stepping, than Block is used. In such circumstances, your blocking mechanism (eg. a shield) is often raised up already, and doesn't require much blocking movement reaction on your part.

However, blocking while moving requires you to face the enemy's direction of attack (at the point where the enemy's strike was triggered) for it to work. You always receive over x2 block defense bonus against enemies in such a situation, . As such, if you want to block while approaching directly straight towards an enemy, you have to use cautious movement. So, you cannot see a view an incoming projectile and quickly turn to face it to block it in this game, since the projectile/swing was already pre-rolled to either hit/miss accordingly. You'd have to adopt a cautious moving blocking strategy beforehand in order to successfully block, otherwise, evasion will be used.

The formula for blocking against melee or ranged attacks (while standing ground or in the midst of attacking) is based off the typical formulas of combat:

effectiveBlock = block * clamp(timeTillImpact);

effectiveEvade = evade * clamp(timeTillImpact);

effectiveParry = parry * clamp(timeTillImpact);

The formula for blocking against ranged attacks while moving is as follows:

effectiveBlock = 2*block * clamp(timeTillImpact);  

Note that the sheer penetrative power of certain attacks can negate block. 

Clamp is to limit the value between 0-1 second by default. Thus, the time of the swing/projectile-travel till impact will affect the unit's ability to respond in a succesful defended against a possible hit. If he sucessfully defended against the strike, then it's considered a "miss".

For Evade while moving against ranged units, it doesn't require you to directly face the enemy's direction of attack, but instead requires you to move in the direction PERPENDICULAR to to enemy's direction of attack (simulating a "moving" target that is harder to hit) to have greater effect. The quicker you move in that direction (eg. via sprinting/tumbling) instead of jogging at the time the weapon was triggered to fire or strike, the more effective the evade is. If you move directly along the direction of enemy's attack, than it won't be as effective (down to half of your evasion ability). Good evaders often make good flankers.

The formula for evading ranged attacks while moving is as follows:

effectiveEvade = lerp(.5*evade, 2*evade, 1 - abs(dotProduct(movementDirectionNormalized, enemyAttackDirectionNormalized)) ) * currentSpeed/joggingSpeed * clamp(timeTillImpact);

To put it simply, between 50% of your evade ability and 200% of your evade ability while in jogging speed, is how much you jog in opposition (perpendicular) to the ranged enemy direction of fire. Thus, jogging sideways/zig-zagging against an enemy attack will provide better evasion. Doing this at a speed faster than jogging speed via sprinting or tumbling, will allow you to dodge fire from the enemy better (possibly beyond 200% of your evade ability). 

As you can see, blocking while facing a ranged enemy is much easier than dodging/evasion for the average individual, albeit it's slower due to having to move cautiously towards an enemy while blocking with a shield. If a character runs straight towards an enemy directly without strafing/zig-zagging, he needs to train around 4 times as hard in evasion (50% bonus x 4) to be equally effective in evading enemy's fire while doing this, compare to just holding a shield and moving forward slowly (200% bonus). Training requires discipline and skill, compared to the use of equipment which often gives the bonus automatically. However, having high evasion (at least training double effort on it) is often good in many circumstances where a shield or frontal awareness is not available (eg. such as retreating) from ranged enemies.

Triggering attacks on targets
------------------------------
Units that move on their turn can trigger attacks on targets by going to Target mode with the "Z" key by default, so long as they are within range, line of sight to those targets. There is a possibility to hit and deal critical damage accordingly. Other actions besides attacks can be made on specific targets.

Parry may only end up being used when attempting to attack a melee enemy that has already triggered a reaction attack on you beforehand, and is about to strike you in the process of you also attempting to attack that melee enemy by triggering an attack on him. Depending on the timing of both sides' melee attack triggers their swings, and training, either Evade, Block or Parry could occur. Rules of this is determined is yet to be finalised. In any case, there can be margins of time where certain stats (eg. Parry) are forced to be used, and if your character lacks profeciency/ability/equipment in that, he'll lose out in that situation. There are no bonuses to evade, block or parry in such a situation while you are attacking a target.

Reaction Clamour:
--------------------------
After a player-triggered attack is made on an enemy target, the target will attempt to retailiate if possible. After which, there's a surrounding "reaction-clamour", where other enemies will attempt to react within the margin of time used to trigger that attack by striking at the player attacker if possible. At the same time, up to 2-3 (and maybe up to 5) allies that are near enough to the player attacker , will attempt to support-strike (aka. assist strike) and attempt to injure the target further, similar to Valkyria Chronicles. Unlike Valkyria CHronicles though, all other surrounding enemies can also react. So, it's a 2-way exchange of fire in many circumstances. During reaction-clamour, you don't receivbe any defensive bonuses for block (instead of x2), since you are stationery in the midst of recovering from the strike you just made and not fully focused on defense. Reaction-clamour attacks from both sides do not deal critical damage, whether it be melee or ranged.


Overall Chance to get hit is based off:
------------------------------------

* Facing awareness factor 75% - 100% (base percentage value from fully-aware to unaware facing)
* Character's defense stat against time till impact 
* Ranged Weapon Accruacy Cone if any (usually neglible once upclose)
* Cover obstacles (% of body exposed to fire)
* Crouching/prone while moving? (75% or 50%)

All percentages are multiplied over the base percentage value to give the final chance to hit.

When a character is standing ground:
--------------------
If character is fully defending, 200% of block ability  may be used (or 100% of evasion ability) depending on which is higher.
If character is not fully defending (ie. in the midst of attacking), 100% of block/parry/evade ability may be used, depending on the timing and the character's training.