## Plan
_I want a detailed plan, like, what sort of approach did you use. Explain what you intended if you can._

Well step one was to make my own texture with at least 9 different version of the spray and utilizing the animation tab on the particle effect. So go into photoshop and make a 768 x 768 pixel file and enable the grid. Have a black background and create new layer and work in new layer. Once in new layer change brush color to white and find a good brush that is a little splatter and could pass off as fine particles. Then add a Gaussian blur slightly like .2  - .4 or so, up to you. and then go back in with the brush and add in a couple fine particles with brush. Lastly soften up the edges with the eraser tool with the opacity knocked down immensely. It'll tone down the FX so its less intense in engine. so make sure it is 32 bit when saving as targa or png(maybe). And then plan to fix particle is mess with size over lifetime and speed of the spray.

## Execution
_Explain what you actually did. Use sample/snippets of code. How was this implemented? Where did you put the code?_ 

no code to show, well executed my plan as seen above and went through a couple iterations of targa files and fixing up the texture along with finessing the particle effect values.

## Result
_Leave a detailed explanation of what happened when tested. How many things broke? How did they break? Give specific examples. Be thorough._

Looks a lot better and more so realistic in water look than it did before. It is way more of a light kind of spray mist. 

## Issues
_What specific bugs were discovered with your code? What are some guesses as to what caused the issue? Please number your issues so that they can be correlated with the fixes below._

1. Finding a way to tone it down(later found out with the eraser tool and lowering the opacity scroll bar down to like 8-35 or so.
2. The finessing of the values in the particle effect, tedious but got it done.

## Fixes
_List any potential fixes, ideas for fixes, or what have you. Highlight the fixes that worked in some way. Please number the fixes to reflect the issues above._

1. Any fixes would probably be the texture and making it look better along with the number of particles being released with each burst, maybe having them smaller particles like on the png and increasing the # of them at start may look more realistic? Still a work in progress but it is at a good point for right now.

## BUGS 