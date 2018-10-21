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




## Result
_Leave a detailed explanation of what happened when tested. How many things broke? How did they break? Give specific examples. Be thorough._

## Issues
_What specific bugs were discovered with your code? What are some guesses as to what caused the issue? Please number your issues so that they can be correlated with the fixes below._

## Fixes
_List any potential fixes, ideas for fixes, or what have you. Highlight the fixes that worked in some way. Please number the fixes to reflect the issues above._

## BUGS 