dan\_khh\* - head positions
dan\_khs\* - other positions

* animation state phase name
* index of person we'll be aiming at
* the body part bone to aim at
* snap the top bone to aim target, producing a "telescope"
* 0 - apply transforms, ~0 - dont apply
* list of 0 or more transforms, 7 fields each:
	* shape index from body sliders (0 - height, 1 - breast sz..)
	* minpos x,y,z
	* maxpos end x,y,z
the transform works same as for animation keyframe correction to body sliders
- lerp between mipos and maxpos as *position* vector (there's no rotation).


for range < 0.5:
vector += lerp(range) between 0..minpos
else range range >= 0.5:
vector += lerp(


the transforms can be chained to produce complex final vectors based
on body shape

