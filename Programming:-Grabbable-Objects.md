> Page Created October 22 | Last Updated Nov 8 by Kailani
## Required Components
All grabbable (specifically hold-able) objects must have the following components:

**STANDARD**
1. Rigidbody
1. Colliders

**SCRIPTS**
1. VRTK_InteractableObject
1. VRTK_SwapControllerGrabAction
1. VRTK_ChildOfControllerGrab (or VRTKFixedJointAttach)
1. VRTK_interactObjectHighlighter
1. VRTK_OutlineObjectCopyHighlighter
1. VRTK_InteractHaptics
1. VRTK_SDKTransformModify

_preferrably keep scripts in this order_

## Relevant Specifications
> 1 - Rigidbody | apply to parent
* enables Unity physics behaviors
***
> 2 - Colliders | apply to specific parts
* avoid using mesh colliders if you can
* interaction scripts dependent on colliders
* only add a collider if it's reasonable to do so (not all of the meshes in an object need it, use your best judgement)
***
> 3 - Interactable Object | apply to parent
* isGrabbable: TRUE
* allows objects to be held

https://vrtoolkit.readme.io/docs/vrtk_interactableobject
***
> 4 - Swap Controller Grab Action | apply to parent
* no alterations necessary
* enables switching objects between hands while held

https://vrtoolkit.readme.io/docs/vrtk_swapcontrollergrabaction
***
> 5 - ChildOfControllerGrab (or FixedJointGrabAttach) | apply to parent
* allows VRTK_SDKTransformModify to decide where to hold object
* place custom _snap handles_ (game objects with the transform modify script) in appropriate slots (one left, one right)
* [ChildOfControllerGrabAttach](https://vrtoolkit.readme.io/docs/vrtk_childofcontrollergrabattach) moves the game object in the hierarchy to be nested beneath the player's hand. Physics are less accurate -- for instance, bumping into counters won't cause you to drop held objects -- but the hand tracking movement is 100% aligned with the player.
* [FixedJointGrabAttach](https://vrtoolkit.readme.io/docs/vrtk_fixedjointgrabattach) provides better physics collisions, but hand tracking is less accurate and bumping game objects with collisions can forcibly not objects out of your hands unintentionally

https://vrtoolkit.readme.io/docs/vrtk_childofcontrollergrabattach

https://vrtoolkit.readme.io/docs/vrtk_fixedjointgrabattach
***
> 6 - Interact Object Highlighter | apply to parent OR specific parts you want highlighted
* Touch Color: 00E8B4 (minty green)
* decides which color to make outline
* Requires Interactable Object; if you're applying to object that isn't parent, make sure that child has VRTK_InteractableObject attached (you can leave grabbable off of the child version, but make sure it's active on the parent)

https://vrtoolkit.readme.io/v3.3.0/docs/vrtk_interactobjecthighlighter
***
> 7 - Outline Object Copy Highlighter | apply to parent
* Thickness: 0.3 (for most objects)
* Thickness: 1 (for embedded objects whose outlines are otherwise difficult to see at 0.3)
* decides how thick to make outline, necessary to show interact object highlighter

https://vrtoolkit.readme.io/docs/vrtk_outlineobjectcopyhighlighter
***
> 8 - Interact Haptics | apply to parent
* enables controller vibration
* Haptics On Grab Settings → Strength On Grab: 0.75 

https://vrtoolkit.readme.io/v3.3.0/docs/vrtk_interacthaptics
***
> 9 - Transform Modify | apply to new game objects
* allows custom gripping points on held objects
1. create & apply 2 new game object
1. rename game object to SnapHandle_Left & Snap_Handle_Right
1. make SnapHandles children of the parent object
1. orient SnapHandles how you intend for the object to be held
1. On the parent object, apply the appropriate SnapHandle to the VRTK_ChildOfControllerGrabAttach script component (Right Snap Handle, Left Snap Handle)

https://vrtoolkit.readme.io/v3.3.0/docs/vrtk_sdktransformmodify

**orientation tips:**
* LEFT: z (blue) forward, x (red) up
* RIGHT: z (blue) forward, x (red) down 
![Snap Handles Reference: Left, X up Z forward; Right, X down Z forward](https://github.com/VRR-Production/TidyTrainers/blob/Programming/Unity_Development/Kailani/snap_handles.png)
>MISTAKE NOTED:The right image should read "RIGHT: X DOWN, Z FORWARD", not "LEFT:..."

<pre>
using UnityEngine;
using VRTK;
using VRTK.GrabAttachMechanics;
using VRTK.SecondaryControllerGrabActions;
using VRTK.Highlighters; //added KP

/// <summary>
/// Written by Stephen R Ouellette
/// This script is used to get all required components
/// on an object that is grabbable
/// modified by Kailani 22 October 2018
/// </summary>

namespace WestgateVRTS {    //KP added namespace
[RequireComponent(typeof(VRTK_InteractHaptics))]                    //KP last
[RequireComponent(typeof(VRTK_OutlineObjectCopyHighlighter))]       //KP 
[RequireComponent(typeof(VRTK_InteractObjectHighlighter))]          //KP
[RequireComponent(typeof(VRTK_ChildOfControllerGrabAttach))]
[RequireComponent(typeof(VRTK_SwapControllerGrabAction))]
[RequireComponent(typeof(VRTK_InteractableObject))]
[RequireComponent(typeof(Rigidbody))]                               //KP first

[ExecuteInEditMode]     //KP
    public class VRTK_RequireComponent_Grabbable : MonoBehaviour {

        // KP automatically sets variables to the values below (remove script to change)
        void Update() {
            GetComponent<VRTK_InteractableObject>().isGrabbable = true;
            GetComponent<VRTK_InteractObjectHighlighter>().touchHighlight = new Color(0.3f, 0.909804f, 0.7058824f, 1f);
            GetComponent<VRTK_OutlineObjectCopyHighlighter>().thickness = 0.3f;
            GetComponent<VRTK_InteractHaptics>().durationOnGrab = 0.1f;
            GetComponent<VRTK_InteractHaptics>().strengthOnGrab = .75f;
        }
    }
}
</pre>