# Moving with Heavy Objects

## Plan
_I want a detailed plan, like, what sort of approach did you use. Explain what you intended if you can._

## Execution
_Explain what you actually did. Use sample/snippets of code. How was this implemented? Where did you put the code?_ 

## Result
_Leave a detailed explanation of what happened when tested. How many things broke? How did they break? Give specific examples. Be thorough._

## Issues
_What specific bugs were discovered with your code? What are some guesses as to what caused the issue? Please number your issues so that they can be correlated with the fixes below._

## Fixes
_List any potential fixes, ideas for fixes, or what have you. Highlight the fixes that worked in some way. Please number the fixes to reflect the issues above._

## BUGS 


# Sweeping / Mopping / Vacuuming

## Plan
_I want a detailed plan, like, what sort of approach did you use. Explain what you intended if you can._

## Execution
_Explain what you actually did. Use sample/snippets of code. How was this implemented? Where did you put the code?_ 

## Result
_Leave a detailed explanation of what happened when tested. How many things broke? How did they break? Give specific examples. Be thorough._

## Issues
_What specific bugs were discovered with your code? What are some guesses as to what caused the issue? Please number your issues so that they can be correlated with the fixes below._

## Fixes
_List any potential fixes, ideas for fixes, or what have you. Highlight the fixes that worked in some way. Please number the fixes to reflect the issues above._

## BUGS 

# Folding / Unfolding Complex Items

## Plan
Make a script to hold the position of a handle object and the object's initial position. It will then get the distance between the two as a variable that will be used to control the animation state of an object. The longer the distance between the handle and its initial position the farther the animation will play out.

## Execution
The following script controls unfolding objects.
`namespace WestgateVRTS
{
    public class Unfolder : MonoBehaviour
    {


        public Animation anim;
        public float animationStep;
        public float dist;
        public GameObject handle;
        public GameObject handleStart;


        private void Start()
        {
            //anim = this.GetComponent<Animation>();
        }
        void GetAnimationStep()
        {
            animationStep = dist;
        }

        // Update is called once per frame
        void Update()
        {
            dist = Vector3.Distance(handleStart.transform.position, handle.transform.position);
            GetAnimationStep();

            anim["BedTest|ArmatureAction.001 (1)"].time = animationStep;
            anim["BedTest|ArmatureAction.001 (1)"].speed = 0.0f;
            anim.Play("BedTest|ArmatureAction.001 (1)");
        }

    }
}`
By setting the distance "dist" to the animation step "animationStep" the animation can be controlled by moving the handle object.

## Result

Everything seems to work as intended considering it's a fairly simple script. Setting it up was a bit of an issue though as the animations imported needed to be set to "Legacy" in the inspector to work.

## Issues
1. Prefab object is not yet working with Oculus controllers.

## Fixes
1. Set up grabbing with VRTK.

## BUGS 
none known as of now.

# Heavy Physical Object Interactions

## Plan
_I want a detailed plan, like, what sort of approach did you use. Explain what you intended if you can._

## Execution
_Explain what you actually did. Use sample/snippets of code. How was this implemented? Where did you put the code?_ 

## Result
_Leave a detailed explanation of what happened when tested. How many things broke? How did they break? Give specific examples. Be thorough._

## Issues
_What specific bugs were discovered with your code? What are some guesses as to what caused the issue? Please number your issues so that they can be correlated with the fixes below._

## Fixes
_List any potential fixes, ideas for fixes, or what have you. Highlight the fixes that worked in some way. Please number the fixes to reflect the issues above._

## BUGS 