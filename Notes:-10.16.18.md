# Assets and Placement:

## General:
* Objects move through each other (like the drawers, doors on the cabinets)

* Objects, hands and player can penetrate through the walls

* Ceiling feel a little low

* Lights come on/off when switch is interacted with, but in some cases a source is not represented. Where are the lights coming from?

* The hall with the cart feels a little narrow

## Cart:
* Red bucket is jittery when attempted to be picked up

* Add vacuum

## Kitchen:
* The red bucket in the kitchen can float when turned over and walks itself down the side of the counter when nudged too close to the edge

* If a bottle is placed in the red bucket it penetrates through the bottom of the bucket. 

* It’s also tricky to remove out of bucket. 

* The light switch at the doorway is floating off the wall

* Faucet functionality and visual need to be fixed

* Functionality (grab-ability) needs to be added to:

* The bottle and sponge at the sink

* Utensils once added back in 

* The coffee pot

* The blender

* Any and all plates, pots, bowls, etc

* Racks in the oven

* Drawers in the fridge

* Objects with transparency need to adjusted for cleaner visual

* The glasses in the cabinet float over the top of each other

* Kitchen light needs to be added in and textured

## Living room:

* Couches, end tables and ironing board need to be scaled up

* Patio door needs to be scaled down

* Does the fan spin when a switch is on? I thought we had that in there…. Maybe I just missed it.


# To Add to the List Above

* clip boards?

* Windows look like mirrors

* Some Drawers aren't working (?)

* Glasses are floating

* Light switch is floating

* Door isn't working for washer/dryer

* cabinet doors clip when both are opened

* drawers clip when both are opened

* Dishwasher clipping

* Vacuum placement

* Glass items need to be more opaque 

* A door needs to be placed in a space in the wall (?) - at the end or the entrance?

* Feels like the user is very tall (in all cases)

* objects clipping through the kitchen counter top

* ceiling textures need to be placed

* blender textures are turning white (?)

* spray bottles clip through the bottom of the bucket - they are distorting physics (probably through clipping as well as the snapping)

* glass door to scale

* Door texture needs fixed

* Coffee Maker

* Fridge Texture

* Oven Texture

* Floor needs a higher texture resolution

* Glass Door Handle

* Ironing board scale

* runners on the wall

* Crown molding

* casserole dish needs textures

* shelves on the lower cabinets

* couch to scale

* paper towels are super shiney

*texture errors on cabinets


# Functionality

* Teleporting
> * can we add more locations to teleport to?

* Sink Faucet needs to be tightened

* particles in sink

* clipboard needs to be updated

* Teleporting with stuff in your hands can be problematic because the laser collides with the geometry in your hands

* When picking up a bottle off the floor, the spray bottle is at the bottom of the hands

* Issues getting spray bottles out of bucket (taking the red bucket out crashed the app)

* Pushing objects through walls looses them altogether (walls are not collision objects)

* warping to an area that has a door / drawer open causes bounds out clipping

* putting knives into the knife drawer makes them hard to pick up again

* warping to the lower counter / dining bar clips you on top of the stage

* teleporting to corners will clip you out of the room and make you fall(corner of the room near couches and in the kitchen on the left side of the sink)

* broom needs 2 hands(vrtk has a different component/scrtipt)just needs to be updated
clipboard implementation

* when dishwasher is open and you try to warp to it, it bounces you back and sometimes you fall off the world

* Possibly set grabbable objects to ignore collision with players body so they cant stand on them

* Kitchen drawers difficult to pull out

* Rotation seems to also move the player slightly

* Difficult to get to the exact position you want even on highlighted positions

* moving hand by ceiling fan pushes your hand away

* cannot open microwave

* couch intractability

## Teleporting & Movement:
* Right hand laser pointer feels cleaner and more natural. I would make both hands like that. 

* When teleporting near certain objects that are open, like the dishwasher door and pull- out drawers to the left of the oven, the player gets launched out of the room.

* Teleporting near corners of the room also launches the player out of the room

* Occasionally there’s a little bit of ‘slide’ that happens when moving near objects

> * When you try to open cabinets and doors, occasionally the user slides backward

* The thumbs don’t appear to be an active (or are only occasionally) so making a fists to grip objects isn’t as natural feeling.

* Is there a way that we can add an indicator that the user needs to turn back toward the sensors – like it does in Robo Recall?


# UI

* Thumbstick movements need instructions

* Player can get turned around easily, possibly notify player they're facing the wrong way
holding something blocks teleporting

