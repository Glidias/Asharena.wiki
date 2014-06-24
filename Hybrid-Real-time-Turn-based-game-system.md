If a phase based system is used, within a team's phase, an active third-person player (and optionally any surrounding followers), are chosen to move as part of their turn within a phase. Turns are provided within the phase based on the amount of command points available. 

THE TURN-BASED ASPECT:
-------------------
Time doesn't pass unless the active leader player on their turn moves. This will deplete the Time Unit bar on the HUD. The amount of time being moved forward by the leader will translate to his followers. If in situations where the squad followers needs further time to move into exact formation positions given the obstacles that get in the way, a key can be pressed (or auto-enabled) to order men to "move into" formation, but this will deplete time as well while the fellow men moves about to their intended formation positions.

When time passes, enemy aggro attacks/reactions can be triggered.

Every unit has their own persistent time fuel meter. Thus, a unit in the formation with less time fuel will break off earlier during the movement (this is due to the unit having took a turn before).

Every activated unit in a turn can execute at least 1 Action (usually a basic attack on the enemy...), though there can be other special type of actions.

Cycling of units can be done to determine the pointman, or permanently break out of the formation.

Each turn in combat usually lasts 5 seconds.


THE REAL-TIME CHALLENGE:
---------------------------------
Anytime there are aggro ranged projectiles travelling indepedantly, time traverses in real-time, and time unit bar turns red and will deplete down in real-time;
or
Anytime there are agroo melee swings, time traverses in real-time, and time unit bar turns red and will deplete down in real-time;

So long as player is being attacked by aggro, time will pass in real time.  Basically, any real-time movement ingame that affects the battle, will cause the time unit bar to deplete.

Anytime real-time is triggered, the remaining amount of time in the Time unit bar, is broken down to equal-sized time unit slices.

Rolling against player occurs at the state when the attack was triggered in relation to the current facing of all characters when time passes. For projectiles that take time to travel, based on the projectile travel time based off the distance against the angle from which the player was facing and from which it was launched, it may still be possible for the player to turn and face towards the direction of the incoming projectile to block it (either manually or through a Target Mode action). The same rule also applies to Melee weapons, based off the strike time to target.

To deal with the intensity of a real-time "under-attack" situation, a pause handicap is available:

HANDICAP FOR PLAYER:
Tactical auto-triggered pauses occur when any of the following is done:
- Player is in target mode.
- Player presses a special key to enable this option for once (ie. to pause at the next time unit) 
- Player presses a special key to toggle this option on always.
- Player holds the special key to enable this option while the key is held.
Anytime tactical pause auto-triggering is enabled, a smaller time unit bar for the enemy is shown on the HUD that indicates the possibliity that a pause might occur once a smaller enemy reaction time unit has run out.

Once a pause occurs, the character jumps to Target Mode if he isn't in Target Mode already. All animations including moving projectiles are frozen with the exception of any non-significant animations like idle-breathing animations of the player, which can still be kept. The player, while in target mode, can orbit and look around himself to view the surrounding environment before unpausing, or taking any specific actions (if available) while in target mode and even switching between active units.

THE HANDICAP IS MERELY A TURN-BASED APPROACH TO ALLOWING THE PLAYER TO REACT AT THE NEXT-AVAILABLE TIME UNIT:
Tactical pauses are snapped to be paused at the next available time unit when real-time was triggered. (A timeoutbar is shown to indicate when pause will fully occur) So, you can't pause at a floating point ratio of time, thus, the game isn't a race to see how fast one can trigger a pause action (or any real-time action) and abuse the option of constantly pausing at the "perfect time" to execute a perfectly timed action. Depending on when real-time mdoe was triggered, the time units are divided accordingly based off the remaining time left in the bar. Thus, pauses and all actions are restricted and snapped to the reaction time unit. If a player jumps to Target Mode, it doesn't automatically pause the game until next lower time unit is reached. Any actions that occur, take place at the targeted time unit. Thus, some "luck" and uncertainty is involved and there is no such thing as "the perfect time", just like in real life. Each time unit is set to a certain fraction of a second, depending on the player avatar's alertness. 


Thus, a typical turn consist of:
1) Moving active players that are chosen (with a main leader player), that traverse time forward when they move, depleting the active player's Time Unit bar.
2) Reaction enemy aggro units, that, upon triggering due to the passing of time, can deal time-based attacks that will always deplete the Time Unit bar throughout the duration of the given attack, in real-time. 
3) The ability for the active player to enable an auto-pause at each and every given time unit in response to enemy aggro, and take actions accordingly in response to them.


What this means?
-----------------
When a turn starts, time doesn't pass yet. Nothing can be triggered until movement occurs from the player to force time forward.

During a turn, if the active player gets under attack by support aggro ranged units or melee units, time will pass in real time based off the projectile/weapon-swing movements, which means only tactical pauses and actions on the active player's part is restricted to the time unit snap. Even though each time unit is rather small and only exists as a fraction of second, it can mean the difference between life and death, especially when the enemy aggro pressure is high. When enemy aggro pressure is high (eg. lots of ranged units firing arrows in volleys, real-time passes for longer, which means you are restricted to being able to act only on the given time-unit snaps, which can disadvantage you a bit compared to if no aggro is occuring at a given time. Thus, even though bullet (or fast velocity) weapons have an advantage of being impossible/hard to dodge/block after it is launched on target, it doesn't give as much aggro-time pressure, compared to slower-moving projectiles. 

Thus, a tactical pauses in this game is different from what you have in games like Dragon Age, which allows you to pause at anytime down to a millisecond. In this game, you can only pause at each given time unit only, simulating human imperfection when it comes to reacting under pressure and being able to receive orders. In high intensity enemy aggro situations, the game progresses in real-time, but with the option for the player to press a key beforehand to enable a tactical pause according to the given time unit, in anticipation of running a turn-based decision making process. This does work somewhat similar to how Valkerie CHronicles do not seem to instantly pause the AI action/movement when one goes into target mode until a split second later (well, at times, it "appears" to be). 

Thus, if a given turn provides 5 seconds for a given player/squad to move, and within that 5 seconds, slower enemy projectiles are flying throughout that could be avoided/blocked by the player, it's possible for an entire turn to occur in real-time, albeit with the option to tactically pause at each given time unit. The purpose of using time units and snapping pause actions to a given time units, is to only allow actions to be taken at a specific time unit, else not taking action (ie. indecision) will mean losing that 1 time unit. Depending on the granularity of time units, sometimes, players may be forced to make decisions at specific times, simulating urgency and the lack of luxury in being able to pause anytime within the game (eg. "now-or-never" kind of situations, especially with the last available time unit). Also, unlike Valkerie Chronicles though, there's moving projectiles (ie. non-instant bullet resolve) in this game which forces players to have to move and evade (or stay put to block them) while the game traverses in real time. In that sense, dodgable arrows may have advantage over instant bullets, in the sense that arrows add time-pressure to player which bullets do not have (especially when fired in volleys). With such a given system, real battles can be simulated with arrows hampering the advance of units.

Game inspirations:
------------------------
This system combines the likes of:
	
	1) Valkerie Chronicles' third person view real-time action with target-mode pauses
	2) Dragon Age's tactical pauses
	3) Rome Total War real time unit formation movement and rain of arrows
	4) Rogue-likes auto-paused system



Rule/Aesthetic variations that can be included in optionally:

0) Aesthetic: Player chooses/activates units to become "active" in the current turn. All other inactive units for that phase turn remain in a crouched defensive position against nearby enemies. This visually looks more interesting because it makes the standing players (ie. the active ones) appear more prominent and the focus of attention among the enemy aggro.


1) Auto-attacking Rule: All enemy aggro also reacts at turn end (ie. they haven't reacted yet), against any nearby units whether they are active or not (ie. even aginst those crouching inactively)! Thus, it may encourage players to move out of the enemy's vincity before ending the turn to prevent any enemy reactions on end-turns to prevent conflict.

 a) Based on the time taken for the enemy's action, enemy will be inactive for that amount of time in the next turn against any active units.

 b) All crouching(ie.inactive) friendlies also can retailiate against any enemy aggro that attacked them.

 c) All crouching (ie.inactive) friendies can also react against any nearby enemies that attacked them, not necessarily out of retailiation only, but their stance will be defensive always and they'll resort to defensive autoattacks. Enemie aggro will always turn to face any given enemy that pose the most danger to them.

In short, every end-turn can result in an exchange of reaction blows among all sides as time will pass for a short among of time. This is shown one-by-one in a sequential manner to the player or can occur all simulatenously (if the player so wishes to save time). This means that choosing to activate a given unit for a current turn, is done specifically to help "change" the situation or move them out of danger zones where their health is too low or they are too weak already to deal against reaction attacks. You could simply skip and end turns quickly with the press of a button, and autoattacking will occur accordingly if you have option c enabled with no one changing their positions yet. The use of a unit's explicit turn is used to move 1 or more units strategically while the enemies momentarily react/focus on those units that is making that strategic movement. However, every end-turn will still result in time-passing for a bit, with various reaction-blow exchanges occuring through basic aggro reaction AI between both sides among the units that were inactive and didn't move throughout the turn, but will still auto-attack. Part of the strategy with turns is to simply gather surroudning men (via verbal communication) to move into a different position, than let autoattacks occur once per turn. This autoattack mechanic allows for a turn-based game without the repetition of having to manually re-activate the unit again and re-attack the same target. It can potentially allow phases to resolve faster, or at least have auto-attacks occur in between turns among inactive units to avoid trivial manually re-attacks. Using this system can also cover the rule of chain/support fire attacks as well. It also makes each phase more eventful as well because auto-attacks occur at the end of every given turn, simulating a chaotic ongoing battle.


Aggro Reaction stances can either be defensive or counter-aggressive or very-aggressive.
----------------------------
Defensive: Only attack if within range, will have defenseive bonus if being attacked while out of weapon range and can't retailiate..

Defensive/retailatory-aggressive: Will charge up to attack out of retailiation.

Defensive/interceptory-aggressive: Will charge up to attack if out of retailiation range.
Very-aggessive: Will charge up to attack if <= 1.5(or more) weapon range or in any of the above cases.


Aggro orders can include:
-------------------------
Pursue: Reaction chases against activated units.

Unit orders/abilities can include:
--------------------------
Suppression Fire: Works against enemies behind cover by forcing them to crouch behind while arrows/bullets are being fired at them throughout the duration of someone else's turn, so they themselves can't deal reaction fire. Anytime, suppression fire is triggered, time will pass in real time and the enemies under the effect of suppression fire can still react against ANY unit, particular those dealing suppression fire, by turning towards them to block with shields, crouching bheind cover, or attempting to retreat out of range.

Taunt: etc.