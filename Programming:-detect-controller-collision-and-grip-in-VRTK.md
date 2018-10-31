This script detects the controller and when its grabbed, **Customizable** way of interacting with game objects.

Use it with VRTK_Interactable_Object script but uncheck "Is Grabbable", you can also use it with VRTK_InteractObjectHighlighter script if you want to highlight it.

```css

/// <summary>
/// Name
/// Script that does this.....
/// </summary>
namespace VRTK.Examples
{
    using UnityEngine;
    namespace WestgateVRTS
    {
        public class ScriptForVRTKcol : VRTK_DestinationMarker
        {
            private bool lastUsePressedState = false;

            public void OnTriggerStay(Collider collider)
            {
                VRTK_ControllerEvents controller = (collider.GetComponent<VRTK_ControllerEvents>() ? collider.GetComponent<VRTK_ControllerEvents>() : collider.GetComponentInParent<VRTK_ControllerEvents>());
                if (controller != null)
                    Debug.Log("Do something when controller touches the gameobject");
                {
                    if (lastUsePressedState == true && !controller.triggerPressed)
                    {
                        Debug.Log("Do something when controller touches the gameobject and grabbed");
                    }
                    lastUsePressedState = controller.triggerPressed;
                }
            }        
        }
    }
}
````