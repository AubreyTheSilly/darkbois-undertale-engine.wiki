**IMPORTANT: make sure to save your scene under "res://rooms/"! if it is not in this location _THE ROOM WILL NOT LOAD!_**
# SETUP
first create your scene as a Node2D and save it. open data.gd and go to line 11. this should be an array called "rooms"! add your scene's filename there without the tscn. e.g. room_flowey.tscn is "room_flowey"
# THE MAP
in the project folder there should be a file called tilemap.tres, drag that into a new TileMapLayer node's Tilemap property.
then use it like a normal tilemap. Make collisions on a seperate TileMapLayer using the collision tileset, then make the Layer invisible.
**NOTE: MAKE SURE TO SET THE ROOT NODE'S Y-SORT PROPERTY TO TRUE!!! IF NOT THE LAYERING WILL BE OFF AND OBJECTS MAY BE INFRONT OF THE PLAYER WHEN THE PLAYER SHOULD BE IN FRONT!!!!!!!!!!**
# ADDING PLAYER
drag "res://objects/obj_player.tscn" into your scene! the location of your player is where they will appear when entering the room without a door (e.g. loading save or godot's play this scene)
## CAMERA
if your room has a moveable camera, create a Camera2D node and attach the script "res://scripts/scr_camera.gd" (or load "res://objects/obj_camera.tscn"). set the bounds to whatever you want the bounds of the camera to be
# EXITS/DOORS
this is a bit confusing so put ur thinking cap on\
remember data.gd's "rooms" array? yeah this is where that comes in. you gotta drag in "res://objects/obj_portal.tscn" and place it, resize it etc. when the player touches this they will be teleported to another room. go to the rooms array in data.gd it should look something like this:\
`var rooms = [
   "room_fall",
   "room_flowey",
   "room_entrance"
]`\
let's say our room is "room_fall". we get the ID of the room by counting from zero. room_fall = 0, room_flowey = 1, room_entrance = 2, and so on. we want to teleport the player to room_flowey. so we enter 1 into the id value of the portal object. then the target position is the position of the player when they appear in the new room.
# THE END
and that's how you make a room