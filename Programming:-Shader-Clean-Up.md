## Plan
_I want a detailed plan, like, what sort of approach did you use. Explain what you intended if you can._
Building off what Stephen made I modified the shader to no longer lerp between 2 textures and instead use a Render texture as an alpha channel for the textures. Wherever the render texture is green the dirt texture becomes completely transparent.

## Execution
_Explain what you actually did. Use sample/snippets of code. How was this implemented? Where did you put the code?_ 
Code coming soon

## Result
_Leave a detailed explanation of what happened when tested. How many things broke? How did they break? Give specific examples. Be thorough._


## Issues
_What specific bugs were discovered with your code? What are some guesses as to what caused the issue? Please number your issues so that they can be correlated with the fixes below._
* position of the cloth and erased area don't match up correctly.
* moving the cloth too fast causes gaps in the Render texture

## Fixes
_List any potential fixes, ideas for fixes, or what have you. Highlight the fixes that worked in some way. Please number the fixes to reflect the issues above._
possibly Render texture or camera settings need some adjustment.
## BUGS 
