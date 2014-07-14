Define Formation Shape:
----------------------------
1. Straight-File  
2. Wedge/Diamond 
3. Vee (an inverted wedge/diamond)

----------------------------------

Spend CP for:

* 1 pointman in formation
* 1 action from any member in formation

Define Start Formation Shape & direction:

Fall-in to formation instructions for each men:
---------------------------------------------

* "Behind/in-front-of pointman's"
* "To pointman's row left"
* "To pointman's row right"
* "To nth row left"
* "To nth row right"


BIAS-Setting:
-----------
* Formation-Bias (raycast from formation position to column position) - Will try to stick to actual formation always regardless of obstacles.
* Column-Bias (raycast from column position to formation position) - Will try to stick to column formation as priority in areas obstacled areas.


___________________________

Procedure:
- Column fill footsteps 
- Form-up men from column


1. - left hand man
2. - right hand man
3. - rear guard

List of all Formations:

1. Line
2. Column
3. Staggered Column
4. Wedge-Line
5. Diamond-Line
6. Wedge-Fill
7. Diamond-Fill
9. Eschelon-Left
10. Reverse-Eschelon-Left
11. Eschelon-Right
12. Reverse-Eschelon-Right
13. Phalanx  (specify total in row)


Line: r=0
*[0,-1/1] x total in row
*[0,-1] x total in row
*[0,1] x total in row


Column/staggered-Column: r=2   (can be straightened/snaked accordingly)
*[r++,0]

Wedge-Frontline: r=0
*[0,-1/1] x total in row

Diamond-Frontline: Same as Wedge-Frontline but total number of people divide by 2 and mirror
Vee-Frontline: Wedge in reverse

Eschelon-Left: r=0
*[0,-1] x total in row
 
Eschelon-Right: r=0
*[0,1] x total in row

Phalanx: r=0
*[r++,-1/1] x total in row
*[r++,-1] x total in row
*[r++,1] x total in row

Wedge-Fill: r=0, t=frontline total in row until t is 1 men on left and right (2 men total on flanks)
[r++,-1/1] x t-=2
Vee-Fill: Wedge-Fill in reverse 

Diamond-fill: Same as Wedge-Fill but total number of poeple divide by 2 and mirror


Large-Squad Follow the Leader AI positioning approach
--------------------------------------------------------
2 DIfferent columns to use:

1) Straight Column(s): From rearGuard to the person he is following that leads to leader (otherwise revert to snake column always), 
 or From winger to leader
2) Snake Column:  

For a basic column formation, player can choose between snaking or a straight column, ignorign the below algorithm. For such column-only formation, an attempt can be made to stagger it if possible, given a player setting.


The algorithm to fill up obstacled zone of formation spots with >3 or >4 men:
---------------------------------------------------------------
Currently, there's a party Diamond/Wedge/Vee formation  gizmo for 4 man-parties to navigate through obstacled environments. But what happens when dealing with larger squads >3/>4 that use custom formations that isn't a column/snake? Basically, squads that can potentially be as large as Rome Total War units.

Fallback Column consist of straight column + snake positions:
 Any posiion along straight column removes any touchign position along snake position column.
This forms up the entire set of candidate reference positions to fallback on if default formation position isn't valid enough. Raycasting is done from this position to origianlly intended formation position to get a valid position to fill in the event the default formation position lacks direct environmental LOS towards leader position or can't fit within the environment.

Optional boundShape of formation to remove away all column spots along snake trail..
For any unavailble spot, raycast to target position from next availble trail spot. WIll hit boundShape, bounding spots, and any blocking obstacles that are in the nevionrment that form part of the default formation.

Any added newly added raycasted positions along column becomes a contigent blocking obstacle. Basically, it doesn't itnertrupt raycast but if final position lies within such contigent blocking obstalces, re-recast against continent blocking obstacle and repeat until clear.

Is final recasted position touching existing position from where it was recasted from? If so, then need to move to next available position along column trail, else consider reusing back same casting source position. 

If no more positions are lfeft, then those remainign troops have to keep still until more reference positions are available (or they are manually commanded to move into a specifc position). "?" HUD alert must show on top of these men to indicate men that aren't movign yet but feel a bit "lost".

Another problem with this approach is that the final contingent raycasted positions may somehow lack LOS to leader permanetnly if it seals off the team. In such a case, they should have stuck to the column (eg. 1 way-entry doorawys to a given zone such as a single room in a house). Perhaps, such areas have to be tagged to avoid using the filling algorithm, but always stick to the column for anyone outside the zone. Or perhaps, there's no choice but to manually command everyone to fall into column position for such areas. Another way is to have an option enabled to always ensure all final raycasted positions must have LOS towards leader -or- else it has to be binary subdivided down until column position is used at the last resort.,, but this would most likely revert most positions to column in such a case.