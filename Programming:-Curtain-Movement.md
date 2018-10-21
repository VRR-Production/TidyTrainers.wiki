## Goal
Create a curtain for the sliding doorway that could be interactively drawn to gain access to the door.

## Plan
Use tethers on cloth to be able to hold select parts of the cloth in a static position, then program the interaction of the player to trigger the tethers to squish closer together to create a dynamic deformation in the non-static elements of the cloth.

## Execution
The first goal was to get my system working as well as acquire a working copy of the project. To sum up the first couple weeks of my work, Oculus only works with windows 10 and AMD is frustrating.

**Phase 1:**
The first real task at hand was to figure out how Unity handled its cloth mechanics. I was looking for a couple key attributes that would define the course of this project;

**1.1**-How well the cloth interacts with itself and the environment

**1.2**-If/how cloth can be tethered to the scene and what I would need to do to manipulate the tethers

**1.3**-What level of coding would be required to create the curtains

**1.4**-How would Oculus handle interacting with the cloth itself

**1.1** The cloth system turned out to be nicely component based and wouldn't be a problem to implement onto the plane that would become the curtain. The simplest way to add it would be to **select your object**, go to **Components on the top bar**, drop down **Physics** and select **Cloth**. It comes with a long list of customizable attributes that will help us later make the cloth move more realistically. 

**1.2** Looking into Unity's cloth system, I was pleased to find that there was a tether system in place within engine. Tethers are a system that allows the user to take an object that has physics applied to it and lock or freeze certain elements of that object so that it is not effected by the same motion that the rest of the object has. The importance of this system is that a curtain is hanging off of a rod with rings or chains allowing the rest of the cloth to drape off of those points attached to the rod, that is what our tethers will represent. A quick test of the tethers running in the scene allowed me to play with manipulating the scale sliders to be able to move the tethers the way I needed them to.

**1.3** In this phase, I was exploring options for what would be the best approach for creating the cloth between having a static animation vs. dynamic physics based movement. It was immediately clear that the animation route would be more time intensive and would require much more implementation, the real question was which would be more effective.

**1.4** I took inspiration from previous code that was implemented as well as some documents that I had found about how it was handled. In the end, the coding examples were more helpful because the system we have in place isn't the exact default for oculus but it did help explain some on the devices capabilities.

**Phase 2:**
Implementation of the cloth, the physics, and the code used to control the direct interaction.

--This section is shattered as far as productivity as oculus had broken on my system and mu8ch of my time was spent trying to get my system up and running again. In the end, the majority of implementation and testing was done in the last 2 days of the sprint.--

**2.1**- Create the plane that would become the cloth.

**2.2**- Set up cloth in engine to handle physics and scale

**2.3**- Rig tethers and tweak values to create the most believable interaction possible

**2.4**- Implement code for the user interaction 

**2.1** My goal for this was to create a plane that would be able to interact like a proper cloth but not be 1000 tris to get it to work right. I first imported to doorway to properly size out the curtain (the new build altered the size of the door but its inconsequential). The tether system in unity uses verts as their anchor points to become static, so when creating the plane, I needed to keep in mind the positioning of the verts and the poly count so that I would be able to set it up properly in unity. **Tests** included different ratios of horizonal to vertical divisions to the plane to see what reactions the physics system gave. With the goal of having as few polys as possible and taming as much erratic physics interaction as possible, I've landed on a plane with 100 horizontal divisions. 


**2.2** The testing involved constantly setting up new models and adjusting them in the editor. Once a model is imported through an FBX, apply the cloth component to the model after placing it in the scene and add in the tethers by pressing the **edit cloth constraints** button (Button that looks like a shirt with a pin). 

**2.3** To apply tethers, each vert is represented as a ball and you are now able to select large groups of them with your mouse. There is a check box called **Max Distance**. When checked on, any tethers selected will inherit the value listed in that box as well as the color associated with it. The number value is the maximum distance from the tether point that the cloth can stretch. Set to 0, the cloth will remain attached statically to that point. I tethered 2 verts every 4 verts on the top to 0 so that they would not move. Through testing, it became beneficial to control the motion of the bottom of the cloth, I tethered every 8th vert to a 0.2 constraint to allow a little motion so that it appears to move more fluidly. lastly, tweaks to the bending/stretching stiffness as well as the dampening are constantly needed to make sure the model runs smoothly.

**2.4** For the coding, I apply it step by step. The first step is to simply transform the scale of the cloth:

void Start () {
       transform.localScale -= new Vector3 (1.0f, 0.0f, 0.0f );
	}

Success, the Scale is reduced on the X axis by 1 when the program runs. Step 2 is to create the collision interaction for us to have a trigger for the scaling to happen. Using options from other code, interaction is done through this code: 

         (OVRInput.Get(OVRInput.RawButton.LIndexTrigger) || OVRInput.Get(OVRInput.RawButton.RIndexTrigger)

This code lists its triggers as the left and right index fingers. Next I add in the function that will be called with the interaction. I also add in a switch to make sure that the scale isn't constantly decreasing:


bool pullTrigger = true;


if (pullTrigger == true)

{

     transform.localScale -= new Vector3(4.0f, 0.0f, 0.0f);

     pullTrigger = false;

}




## Result

The curtain is now able to move when the finger buttons are pressed and the curtains properly constrain to the side of the window.

## Issues
-For whatever reason, the collision interaction is also based upon the teleport beam. Meaning that if the teleport beam is aimed and hitting the curtain, the collision is recognized as hitting the curtain and will subsequently activate.

 **Fixing:** need to try to figure out and separate collisions of hands and beam.

-The curtains as of right now don't draw, they simply and instantly translate from one side to the other. The transition is instant and the physics freak out briefly but then return to normal.
 
**Fixing:** Need to set the action on a timer that moves the curtain slowly.

-Curtain scales only from the center. The Axis point cannot be altered from the center point so that the curtain can scale and move from left to right.

_Fixed:_ Created the plane with the axis set to the side already and imported with those settings.
