## Plan
_I want a detailed plan, like, what sort of approach did you use. Explain what you intended if you can._
Tried looking up some tutorials and I found this waterfall particle effect walkthrough and I used that video as some reference.
https://www.youtube.com/watch?v=XhSp8nFLUi4&fbclid=IwAR1adeScqgKRwo_lnSJ4BX4Sl9RE4WPYoRTrim6-q1u6jfPkyBs-gnleE90

Then I started to look up what kind of texture/material for the water would look like. So googled some reference images to base an idea off of.


## Execution
_Explain what you actually did. Use sample/snippets of code. How was this implemented? Where did you put the code?_ 

I took the existing particle effect running water and started to look at the values and settings. I started to mess with the size over lifetime and the color values and had it more set to be a hint of blue, instead of just blue. I also reduced the alpha channel on the color so it would look more like clear water. Then I made a material, then went into photoshop to make a targa image for the water, 2 of them, one for the more stream, other more mist like. The put those images into the project and put them on the material, that was then put into the renderer setting of the particle effect. Added some light noise(not sound), along with the duplicated particle effect but used the 2nd material on that one. 

## Result
_Leave a detailed explanation of what happened when tested. How many things broke? How did they break? Give specific examples. Be thorough._

It works and looks better than the original running water PFX. It more looks like spraying water out of the sink but with improvement. I would say it needs more work though in all honesty.

## Issues
_What specific bugs were discovered with your code? What are some guesses as to what caused the issue? Please number your issues so that they can be correlated with the fixes below._

Having good texture files to work with helps your particles look a lot better, also making them yourself is the best way to get quick results fast. Which working in photoshop is helpful but sometimes confusing if you need something but not sure what it is called exactly. Looking at reference images and creating them can be helpful but a challenge in itself. 

## Fixes
_List any potential fixes, ideas for fixes, or what have you. Highlight the fixes that worked in some way. Please number the fixes to reflect the issues above._

1. I think the best solution for running water is to get get a cylinder with the top and bottom mesh taken off, like in maya or 3ds max, then shove that into unity. Make a shader that does an animation using ex.(sin() and _Time) and have the texture as additive and fix the color on it with a slight hint of blue(additive will apply the transparency(used a lot when doing particle effects, since png and targas are used)). Then at the bottom of the cylinder put the particle effect and have it be used for slight splashing of fine water particles like mist. 

## BUGS 