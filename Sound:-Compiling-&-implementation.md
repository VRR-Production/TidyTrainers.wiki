## Plan
_Using C# OnCollisionEnter method I will implement a combination of Oculus and Unity Sound systems to achieve 3D spatial sound that will enable the user to differentiate between sounds that are louder in their left/right ear. 

## Execution
_Create a script "playOnCollision.cs". Main code uses OnCollisionEnter method:
`void OnCollisionEnter(Collision collision) {
GetComponent<AudioSource>().Play();
nextPlayTime = Time.time + coolDownTime;
}
`
## Result
_Initial tests didn't include the cooldown timer. This caused the sound to loop continuously sometimes when the colliders were just touching for just a few seconds. This led to the inclusion of the coolDownTime function to prevent unnatural loops. 

## Issues
_Collision style elements require cooldowns to prevent looping.

## Fixes
_List any potential fixes, ideas for fixes, or what have you. Highlight the fixes that worked in some way. Please number the fixes to reflect the issues above._

## BUGS 