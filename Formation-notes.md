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


0 - left hand man
1 - right hand man
2 - rear guard

List of all Formations:

1) Line
2) Column
3) Staggered Column
4) Wedge-Line
5) Diamond-Line
5) Wedge-Fill
6) Diamond-Fill
7) Eschelon-Left
8) Reverse-Eschelon-Left
9) Eschelon-Right
10) Reverse-Eschelon-Right
11) Phalanx  (specify total in row)


Line: r=0
[0,-1/1] x total in row
[0,-1] x total in row
[0,1] x total in row


Column/staggered-Column: r=2   (can be straightened/snaked accordingly)
[r++,0]

Wedge-Frontline: r=0
[0,-1/1] x total in row

Diamond-Frontline: Same as Wedge-Frontline but total number of people divide by 2 and mirror
Vee-Frontline: Wedge in reverse

Eschelon-Left: r=0
[0,-1] x total in row
 
Eschelon-Right: r=0
[0,1] x total in row

Phalanx: r=0
[r++,-1/1] x total in row
[r++,-1] x total in row
[r++,1] x total in row

Wedge-Fill: r=0, t=frontline total in row until t is 1 men on left and right (2 men total on flanks)
[r++,-1/1] x t-=2
Vee-Fill: Wedge-Fill in reverse 

Diamond-fill: Same as Wedge-Fill but total number of poeple divide by 2 and mirror