dan\_khh\* - head positions
dan\_khs\* - other positions

* animation state phase name
* index of person we'll be aiming at
* the body part bone to aim at
* snap the top bone to aim target, producing a "telescope"
* 0 - apply transforms, ~0 - dont apply
* list of 0 or more transforms, 7 fields each:
	* shape index from body sliders (0 - height, 1 - breast sz..)
	* minpos vector(x,y,z)
	* maxpos vector(x,y,z)

the transform works as two keyframe interpolation between minpos to
maxpos vectors for input 0..1 range taken from given body slider index.
