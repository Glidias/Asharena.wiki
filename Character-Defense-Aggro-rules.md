Asharena is a semi-action turn-based game, that involves some of time passing whenever units move on your turn. When time passes, enemy reaction attacks can be triggered on those moving units, similar to Valkyria Chronicles. Unlike Valkyria Chronicles though, anytime there's no movement of units, the game is essentially paused (despite idle animations being played, there are no triggers). The moment a "strike" is deemed to have occured on the player units that move on that turn, the rolled results of hit/miss are already pre-determined in most circumstances except for a few special cases (more on that later).

A character has 3 basic defensive stats. These stats often range between 0-1, but can extend beyond 1 to something "beyond exceptional". 

1. Evade
2. Block
3. Parry

These stats is affected accordingly based on the type of character, training, and combination of equipment he uses. For example, holding and training with a shield can provide more block for the character. Carrying and training with a parrying type of weapon can improve parry. Training via dodging/acrobatics can help improve the characters's evade. Certain type of heavy equipment like tower shields can obviously negatively affect evade due to their size and weight, but provides huge amounts of block. Different characters have varying balances between evade/block/parry accordingly, therefore determining the kind of movement tactics they would often best adopt in combat.

During movement and enemy reaction attack triggers, only Evade or Block is used. If enemy attacks is triggered while you are doing quick athletic movement like jogging, sprinting, jumping or tumbling, Evade is used. If your movement is slow like cautious-walking or crouch-walking or side-stepping, than Block is used.

Block while moving requires you to directly face the enemy's direction of attack to be effective. You always receive a x2 block defense bonus against ranged enemies (and a 1.5x block defense bonus against melee enemies) in such a situation. As such, if you want to block while approaching directly straight towards an enemy, you have to use cautious movement.

Evade while moving doesn't require you to directly face the enemy's direction of attack, but instead requires you to move in the direction PERPENDICULAR to to enemy's direction of attack (simulating a "moving" target that is harder to hit) to have effect. The quicker you move in that direction (eg. via sprinting/tumbling) instead of jogging, the more effective the evade is. If you move directly along the direction of enemy's attack, than it won't be as effective.

The formula for this is as follows:

effectiveEvade = lerp(.25*evade, evade, 1 - dotProduct(movementDirectionVectorNormalizedToJoggingSpeed, enemyNormalizedAttackDirection) );

To put it simply, between 25% of your evade ability and 100% of your evade ability while in jogging speed, is how much you jog in opposition (perpendicular) to the enemy direction of fire. Thus, jogging sideways/zig-zagging against an enemy attack will provide better evasion. Doing this at a speed faster than jogging speed via sprinting or tumbling, will allow you to dodge fire from the enemy better (beyond 100% of your evade ability). 

As you can see, blocking is much easier than dodging/evasion for the average individual, albeit it's slower due to having to move cautiously towards an enemy while blocking with a shield. If a character runs towards an enemy directly without strafing/zig-zagging, he needs to train 4 times as hard to be equally effective in evading enemy's fire while doing this. 

Evasion is also subjected to the speed of the projectile or weapon swing. As such, if it's a bullet, you can't really dodge it effectively either.

Triggering attacks on targets
------------------------------
Units that move on their turn can trigger attacks on targets by going to Target mode with the "Z" key by default, so long as they are within range, line of sight to those targets.

Parry may only end up being used when attempting to attack a melee enemy that has already triggered a reaction attack on you beforehand, and is about to strike you in the process of you also attempting to attack that melee enemy by triggering an attack on him. Depending on the timing of both sides' melee attack triggers their swings, and training, either Evade, Block or Parry could occur. Rules of this is determined is yet to be finalised. In any case, there can be margins of time where certain stats (eg. Parry) are forced to be used, and if your character lacks profeciency/ability/equipment in that, he'll lose out in that situation. There are no bonuses to evade, block or parry in such a situation while you are attacking a target.

Reaction Clamour:
--------------------------
After a player-triggered attack is made on an enemy target, the target will attempt to retailiate if possible. After which, there's a surrounding "reaction-clamour", where other enemies will attempt to react within the margin of time used to trigger that attack by striking at the player attacker if possible. At the same time, up to 2-3 (and maybe up to 5) allies that are near enough to the player attacker , will attempt to support-strike (aka. assist strike) and attempt to injure the target further, similar to Valkyria Chronicles. Unlike Valkyria CHronicles though, all other surrounding enemies can also react. So, it's a 2-way exchange of fire in many circumstances. During reaction-clamour, you only receive 1.5x defensive bonuses for block (instead of x2) and no bonus for evade, since you are stationery in the midst of recovering from the attack you just made and not fully focused on defense.