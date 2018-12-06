Welcome to the garden tiles game wiki!


controls

debug on or off -> ctrl enter

if debug is on 
HOME: restart game
TAB: restart room
SHIFT: go into garden edit mode

otherwise

esc: right now it quits a leveel or game, but it should instaead bring up options

arrows: move
space: go into flipping mode - highlights potential tile flips - use arrow to select tile to flip or space to cancel

z: undo one step
r: undo all steps in room


main objects:
oGame - reads inputs, tracks tile path status (created on rMap on boot)
oGardenMaker - created in rMap, on creation makes an enum and array of all possible garden objects, also is the custom map editors
oGateControl - just makes the gates in the hub map, likely to be replaced
oGoat: player character, in charge of its own movement and flipping tiles


