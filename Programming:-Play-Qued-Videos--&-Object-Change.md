## Plan
Create a method for tutorial videos to play upon user interaction with certain objects. In lieu of complicated movements to pull off complicated actions, the videos will be substituted and the object being held will switch to a model reflecting the completed task.

## Execution
_Disclaimer: Tasks are currently being added and evaluated in line with the needs and desired results of the rest of the team_

This project is split up into a few different parts:

**Video Player**: Basically the screen space that the video will be playing on including implementation, placement, and triggers as well as formatting.

**Object Switching**: This is the controllers that handle intractable objects state switching between models when necessary to convey the completion of a task or in this case, when the tutorial video plays.

**UI Setup**: The most ongoing part of the project that involves the implementation of these systems to attach to the proper objects and video players. This is also the part that involves the most co-ordination with UI tweaking and pipeline(ing...), so this is either subject to change and updates.

### Video Player

_initial plan_: Create canvas to place in the scene that will handle the video that can be moved and oriented properly to get the players attention and not hurt their eyes.

_Execution_: Simple plan and simple implementations as well. Unity has a Video Player Component that is pretty intuitive and easy to manage. I set up a small canvas in the scene and set it near the counter to test. From what I researched, the video player can attach to a **Render Texture**, so I added a UI_Image to the canvas which takes a **Material** attachment. So to break it down:

1- Find a desired _.MP4_ video

2- Import video with audio attached (usually a default action)

3- Create a Render Texture (right click in project folder and select Render Texture)

4- Create a Material out of the Render Texture (Right click on the Render Texture and go to Create > Material

5- Attach the video to the albido of the Material (Select the Material and at the top in the inspector, add the video Render Texture to it)

6- **Switch on Emission** and **turn off everything under Forward Rendering Options** (Still within the Material Inspector, turning on the Emissions will allow the video to self-illuminate and turning off the other options makes it so that light does not affect the canvas so that we can have consistent lighting on the video)

7- Create a Canvas and add a Video Player Component and a UI > Image Component to it (The video player needs to have **Play On Awake, Wait for First Frame, and Loop turned Off**)

8- Add the raw .MP4 file into the Video Player (add it to Video Clip, make sure the source on the player is set to Video Clip)

9- Add the Material we created to the Image Component

At this point we have created a way for the video to play (Video Player Component), created the screen for the video to play on (Canvas and the UI Image Components), created a way to attach the video to the canvas (the Material that says that the video is the Texture), and we have linked them together in the inspector. 

**From this point on, Video Player will be referring to the whole structure we have just created as we will be creating general controls for all of it.**

**_Scripting_**: The goal for the script is to create a method for hide/un-hide as well as start/stop the video player so that it will only activate and play when triggered by the player interacting with certain objects. First thing we need to do is make sure that our script has access to all the components it needs: 

`

    public VideoPlayer videoPlayer;      //Creates a slot in the inspector that allows us to drag and drop the
 
    public Canvas canvas;                //component we want to use. One for the video player, Canvas, and the

    public GameObject asset;             // GameObject (model) we want to interact with to get it to work.

                                         // This is the same as creating variables with type names
    void Awake ()             
    {
        videoPlayer.GetComponent<VideoPlayer>();                //this code assigns the components to the variables we

        canvas.GetComponent<Canvas>();                          //created so that we can use each of their data.

        asset.GetComponentInChildren<SwapObject_Cntrl>();       // <-- Here we are actually getting information from 

                                                                // another script that I attached to this game object.
    }`

This code assigns the components as well as tells the the program to assign them first thing before the program runs.
Moving on:

` private void Start()                            //Code that runs at the very start before anything else

    {

        videoPlayer.Pause();                   //video player understands by default _.Pause_ to pause the video   
                                                                
        canvas.enabled = false;                //again, simple default code that hides the canvas in the scene

    }`

Then:

`  private void Update()
    {

        if(SwapObject_Cntrl.objectTriggered == true)      //Bool I set up in the Objects code that is triggered when 
        {                                                 //the user picks up the linked object (more on that later)

            canvas.enabled = true;                        //Unhides the canvas (this being first is important)

            videoPlayer.Play();                           //Starts playing the video

        }
    }`

The only challenge this presented was getting the trigger right, but that will be covered later.

**Future Goals**:

-Currently im working on attaching this canvas to the camera to move around with the user view. Problems with proper scaling are stalling progress.

-Creating interactive buttons for start/stop/rewind the video

_Goals are currently under review for implementation. Updating when decision is made._

### Object Switching

The idea for getting this done was to attache 2 objects to on another and have them switch depending on what triggers were activated. The plan finally boiled down to needing to create a separate object that had all the components of an interactive object, with the mesh's parented underneath that object stripped down to their transform and their mesh render components. 

To test I took 2 similar in size objects ( knife and a bottle opener) and tried to get them to move the same way. A simple parenting did the trick but I needed them to both be parented to the same object so that they were both equal. At this point I just parented them under the same empty GameObject. 

Within that empty GameObject, I put in all the handles for VRTK that I got from one of the knives into the empty GameObject so that VRTK would think to grab the box collier on the GameObject instead of the mesh's. I Had to make sure the mesh's lined up nicely with each other because the transition between models would require them to be right on top of each other to work smoothly.




## Result
_Leave a detailed explanation of what happened when tested. How many things broke? How did they break? Give specific examples. Be thorough._

## Issues
_What specific bugs were discovered with your code? What are some guesses as to what caused the issue? Please number your issues so that they can be correlated with the fixes below._

## Fixes
_List any potential fixes, ideas for fixes, or what have you. Highlight the fixes that worked in some way. Please number the fixes to reflect the issues above._

## BUGS 

