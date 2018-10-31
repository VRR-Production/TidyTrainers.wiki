# Goal
make a button in the clipboard that teleports the user to the cart and teleport back to the previous position


## Execution
I currently have the button correctly appears with the clipboard and does teleport you next to the cart


> 

            public void OnTriggerStay(Collider collider)
            {
                VRTK_ControllerEvents controller = (collider.GetComponent<VRTK_ControllerEvents>() ? collider.GetComponent<VRTK_ControllerEvents>() : collider.GetComponentInParent<VRTK_ControllerEvents>());
                if (controller != null)
                {
                    if (lastUsePressedState == true && !controller.triggerPressed)
                    {

                        if (returnToOldPos)
                        {
                            Debug.Log("true");
                            float distance = Vector3.Distance(transform.position, oldPos.position);
                            VRTK_ControllerReference controllerReference = VRTK_ControllerReference.GetControllerReference(controller.gameObject);
                            OnDestinationMarkerSet(SetDestinationMarkerEvent(distance, oldPos, new RaycastHit(), oldPos.position, controllerReference));
                          //  oldPos.transform.SetParent(parentToDis, false);

                            oldPos.transform.parent = this.transform;
                            oldPos.transform.position = new Vector3(0,0,0);
                            returnToOldPos = false;
                        }
                        else
                        {
                
                            oldPos.parent = null;
                            Debug.Log("false");
                            float distance = Vector3.Distance(transform.position, destination.position);
                            VRTK_ControllerReference controllerReference = VRTK_ControllerReference.GetControllerReference(controller.gameObject);
                            OnDestinationMarkerSet(SetDestinationMarkerEvent(distance, destination, new RaycastHit(), destination.position, controllerReference));
                            returnToOldPos = true;
                        }


                    }
                    lastUsePressedState = controller.triggerPressed;
                }
            }
          
        }
    }
}> 

### Issues
Currently you correctly teleport to the cart and teleport back to where you were but after that when the empty game object (oldPos) gets reattached to the parent(the button) it should be positioned 0,0,0 according to this "                             oldPos.transform.position = new Vector3(0,0,0);" but it doesn't, it gets offset and when it's not zero-ed under the parent and since the parent itself is childed under the clipboard any rotation of the hand rotates the empty game object(oldPos) tremendously.

#### Fixes

used ****local**** transform to have the game object reset to 0,0,0 in relation to its parent which centered it.

                            oldPos.transform.localPosition = new Vector3(0,0,0);
