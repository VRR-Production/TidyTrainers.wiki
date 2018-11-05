>Previously assigned to Kailani Piñon | Last Updated: Monday 11-05-2018

**REASSIGNMENT(S) PENDING** | ALL UPDATES SINCE POST-PRODUCTION STARTED ARE [**ON THE PROGRAMMING TRELLO**](https://trello.com/c/YID6RXt2/120-import-assets-apply-textures-layout-for-the-rest-of-post)

If you'd like greater insight on the types of thing that are being added, changed, and updated week by week, the linked Trello card above would be the resource used to provide that insight.

***

## Responsibilities (Brief)
Updating and managing the main project involves a handful of sub-tasks (best split up among multiple people). Unfortunately, given our production size, the distribution of these tasks have been funneled to a single person. Consider this an opportunity to better split up tasks should you choose to do so, otherwise here is a list of newly vacant roles (and further elaborated upon after the brief list):

**PRIMARY ROLES**
> These are tasks that the main project manager ought to concern themselves with above all else.
* Importing Assets
* Level Design: Environment Layout
* Project Status Reports
* Providing Accessibility to Updated Unity Project Files

**SECONDARY ROLES**
> In a more ideal situation, these tasks would have been handled by another team mate.
* Material Set Up & Application
* Prefab Calibrations
* Public Relations: Deliverable & Sprints
* Communication Management: Asset Oriented Discussion
* Instructional Documentation

>Kailani: Tertiary roles that don't pertain to updating and maintaining the main project also include: (1) graphic user interface (concept artist and design), (2) graphic user interface (sprite assets), (3) user interface in-engine layout, (4) user [interface] experience (interface intentions),  (5) user [interface] experience (programming), (6) level design: world interaction concepts, (7) reviewing and rephrasing Trello tasks to make programming-friendly, (8) team mental checks (health and life reminders), (9) pre-class file + software updates + preparations. Redistribute and re-evaluate roles as you so choose, but I am not writing new wiki pages for these.
***
## Responsibilities (Elaborate)

**A. Importing Assets** | To collect, import asset files (.fbx, .tga, .png, .mp3, .unitypackage).

**Recommendations:**
* Organized file management
* Openly communicates with team regarding asset updates & issues
* Clearly and concisely articulates and records asset issues
***
**B. Level Design: Environment Layout** | To drag, drop, and place engine-ready assets into the world environment.

**Recommendations:**
* Time management
* Self-motivation
* Attention to detail
* Acute familiarity with available references
***
**C. Project Status Report** | To regularly share project updates with the team, via written, verbal, and visual communication.

**Recommendations:**
* Time management
* Clearly and concisely articulate latest updates
***
**D. Providing Accessibility to Updated Unity Project Files** | To upload & update the project file weekly via the Instructor Drive and GitHub

**Recommendations:**
* Time management
* Consistent sharing schedules
* Communicating accessibility updates to team
* Consider zipping Sunday evenings or Monday mornings
***
**E. Material Setup and Application** | To funnel appropriate textures into material slots and apply appropriate materials to game objects.

**Recommendations:**
* Focus and self-motivation
***
**F. Prefab Calibration** | To minimally adjust variables that may need it dependent on the particular asset.
>Additional Note(s): Ideally, your programmers will be making prefabs both drag-and-drop-friendly and team-friendly, but should there be some minor calibrations that have to occur, request that the programmer let you know ahead of time.

**Recommendations:**
* focus and self-motivation
* patience
***
**G.Public Relations: Deliverable & Sprints** | To build & share executable files via Google Drive and the Instructor Drive. Also expected to provide screenshots & footage for deliverables.

**Recommendations:**
* Focus and self-motivation
* Time management
* Heightened understanding of image composition
* Heightened understanding of video editing
* Actively seeks, receives, considers, and acts upon feedback
* Understanding how to create Unity builds: ***file --> build settings --> BUILD***
* zip builds and deliver to Google Drive (Sunday or Monday) and the Instructor Drive (before class)
***
**H. Communication Management: Asset Oriented Discussion** | To be especially involved and aware of progress and discussion revolved around pending assets.

**Recommendations:**
* Flexible Schedule
* Strong communication skills
* Promptly respond to comments, questions, and concerns directed towards you
* Heightened awareness of all aspects of the project
***
**I. Instructional Documentation** | To create, direct to pre-existing, or otherwise provide resources to team mates regarding the main project.

**Recommendations:**
* Strong communication skills
* Time management
***
**-------------[end of roles]-------------**
## Plan
### End-of-Sprint Asset Retrieval Deadlines: Friday 11:59pm
_Assets are expected to be received in a timely manner for sufficient time to implement them. Assets received before Friday (11:59pm at the end of a sprint) are the most ideal. The sooner the better. Anything received afterwards is less likely to be implemented until the following week._

_If submitted to GitHub by the end of Friday (or sooner), the assets are then ready to be accessed by Saturday morning. This provides a 2 day window (Saturday and Sunday) to import, set up, place, and most importantly -TEST- the appropriate assets in the scene.The Friday deadline is especially important given the volume of assets and the varying types of assets being received. The following assets are roughly received each week and require time to set up and place:_

1. 10+ models [requires texture application + scene placement (fair ammount of scaling + matching reference images/videos]
1. 30+ textures [require material setup, particularly Unity's Render Mode settings (metallic or albedo)]
1. 8+ sprites [requires Unity Texture Type adjustments set to "Sprite (2D & UI)" + scene placement]
1. 2+ prefabs [requires placement + testing]
1. audio TBD

Time breakdown (specially related to how the main project is updated):
1. importing assets to Unity **1-4 minutes per import session** (typically importing 2-3 times a week, 3-12 minutes)
1. model placement (scene layout / level design) **2-6 minutes per asset** (20-60 minutes)
1. texture + material setup and application **2 minutes per material** (12-20 minutes)
1. sprite setup **1-4 minutes laying out** depending on assets received (4-20 minutes)
1. recording issues **1-4 minutes each** (20-60 minutes a week)
1. active communication with team regarding issues + requests **5-20 minutes per message** (8+ messages a week, 40-160 minutes)
1. attempts to fix issues **5-40 minutes per issue** (5+ addressed a week, 25-200 minutes)
1. audio TBD
1. main project updates **10-30 minutes** (usually Saturdays, 30 minutes)
1. sharing main project via GitHub **6 hours** (15-60 minutes to zip, 4-6 hours to upload)

I typically EXCLUDE the upload time from my hours, as I don't consider it active working time, although I might note 15 minutes meant to include the initiation of the zip, the commit, pushing, and posting upload notices via Discord.
***
### Project Hierarchy & Organization
_All our custom content is sorted in categorized folders in **ASSETS/RESOURCES**, **ASSETS/SCENES**, and **ASSETS/SCRIPTS**._

**ASSETS** (default) contains:
* OculusPlatform
* OVR
* OvrAvatar
* Plugins
* Resources
* Scenes
* Scripts

> OculusPlatform, OVR, and OvrAvatar had originally been intended to be nested inside Resources/Libraries, but was left inside the Asset folder when VRTK was implemented (16 October, week 3). 

**RESOURCES** contains all our custom assets. It contains the following folders, most of which are self explanatory:
* Animations
* Fonts
* Libraries (contains VRTK and was intended to hold other 3rd party resources)
* Materials
* Models
* Particle Effects
* Post Processing Profiles
* Prefabs
* Render Textures
* Shaders
* Sprites
* Textures

**SCENES** contains our 1-bedroom deluxe, the initial tutorial bathroom, and a test scene for asset testing that might not want to occur in the main 1-bedroom deluxe scene

**SCRIPTS** contains our custom written scripts.

As long as the programming team are using a version of the project main project (and not their own new Unity project), Unity should recognize where things are being save. If the programmer is saving things in their appropriate places, you shouldn't have to worry about re-organizing. If they don't save a prefab in the prefabs folder, or a particle effect int he particle effects, or what ever it may be, be sure to let them know. A messy Project Asset tab impedes your job.
***
### Scene Hierarchy & Organization
The one-bedroom deluxe hierarchy is categorized by empty game objects that serve as organizational folders:
* **[Oculus_VRTK]** | contains player
* **LightSources** | contains ambient real-time light(s), and baked lights (for static objects)
* **Blueprint** | periodically changes as updates are made, contains room walls, floors, and ceilings
* **Utilities** | electrical plating and other loose devices
* **Hallway** | cart and other hallway game objects
* **BathroomTutorial** | currently disabled, contains the initial bathroom tutorial scene
* **DestinationPoints** | outdated, contains game objects used for VRTK_DestinationPoint (currently have entire floor enabled for teleportation) NOTE: EVERYTIME THE FLOOR IS UPDATED, MAKE SURE THAT THE TELEPORTATION TAG IS ACTIVE
* **Bedroom** | bedroom game objects
* **RenderTextures: Clipboard Maps** | render texture cameras
* **ReflectionProbes: Disabled** | outdated, not particularly VR-friendly, NOTE: CONSIDER RENDER TEXTURE (NO ONE HAS REALLY HAD TIME TO ADDRESS IT, OTHER THAN THE ISSUE BEING BRIEFLY NOTED BY TOBY, JERRYD, AND KAILANI)
* **GlamCams** | Used for PR-related content, feel free to use, add, or alter the cameras. For animated panning cameras, I would record a maximized game window after disabling other cameras and playing the animation (not playing the game) from the animation window. You can re-purpose and change these cameras however you choose.
* **UNSORTED--TO BE EDITTED** | broken, or unorganized game objects might temporarily be placed here
* **WorldUI** | objective, instructional, and other world UI go here (it's easier to grab rather than nesting the UI to each specific object, but that doesn't mean you can' do both depending on what the asset is)
***
### ~~Quality Assurance: Artist → Programmer → Main Project~~
>11-05-18: This section is outdated. It's been expressed that the main project as a whole is preferred each week rather than smaller pieces on a need-as-necessary basis. Feel free to re-evaluation how assets are received and processed, but this section will remain here (striked out), as reference.

~~_Assets will be funneled through the appropriate programmer to ensure that the appropriate scripts and components are applied before being imported as prefabs into the main project. Assets that haven't been tested and set up with their bare minimum components or transform adjustments (if necessary) will not be added to the main project. These components and adjustments are typically the following:_~~
* ~~models: colliders, scripts, textures (if available at the time), scale adjustments (if necessary)~~
* ~~sprites: pre-positioned on canvas world space (or blocked out for later drag & drop), scripts~~
* ~~audio: to be determined~~

~~_Messages may be sent out as necessary requesting specific assets that may have been past due or are soon to be expected. If necessary, the appropriate team mates will be contacted (Discord or in-person) if complications occur or in order to better ensure that their assets behave as they intended to within the main project._~~
~~> Note: Previously, we've occasionally skipped the programming setup and dropped the visual assets directly into the project. This added a bit of confusion regarding what the most up-to-date assets were and would sometimes lead to duplicated items.~~

~~_Moving forward, I'm requesting that the assets pass from an artist and then a programmer before being passed to the main project for implementation. I don't mind being assigned set-up, but I won't be setting it up in the main project. I have a separate test project dedicated specifically for adding components and adjusting transform information. This is to avoid duplicating assets and to better track and remove outdated assets._~~

~~_For assets that I may be responsible for setting up, I will attach the necessary components, save the item as a Unity prefab, export packages to GitHub for storage purposes, and import into the main project. I expect the same from the entire programming team. Each prefab should be an individual item, and not a collection of items (unless it's is absolutely necessary). I should be able to drag and drop the desired object without adding a whole mess of unnecessary assets. It's completely acceptable to have multiple prefabs exported in a single unity package, but I don't want multiple objects associated with each other in a single prefab if they shouldn't be._~~
***
## Execution: Setting Up the Assets
_My goal is to lay out the scene as the assets and sprint goals are intended. My primary focus is placing the assets in the appropriate location in the scene. I mainly use 4 resources for location decisions:_
1. [Westgate Resorts Reference Videos](https://drive.google.com/open?id=1z-q1_1dFbQpF-KwOIi6ouMOwz8wED5cP)
2. [Westgate Resorts Reference Images (via Trello)](https://trello.com/b/Hnkk9Xmb/vrr-art-team)
3. [Westgate Resorts: One-Bedroom Deluxe Villa 360 Tour](https://www.westgateresorts.com/hotels/florida/orlando/westgate-lakes-resort/accommodations/one-bedroom-deluxe-villa/)
4. [Westgate Resort Blueprints](https://drive.google.com/open?id=1xCdfWtz_R2Beo_6Iad7_DsFrP9j0NBF4)

_Although an asset should have been funneled through another programmer for quality assurance, my second objective is still to double check if the asset truly behaves as the team agreed upon. If it doesn't behave as intended, I'll contact the appropriate team mates and make note of issues according to their kind (bugs, texture issues, design issues, etc)._

The following branches are reviewed regularly (Tuesdays, Thursdays, Saturdays). I'd like to be mostly download prefabs from the Programming branch, but I'll also be keeping an eye on the other branches throughout the week should I need something or to gently remind another team mate that a particular asset is available.
* [Modeling](https://github.com/VRR-Production/TidyTrainers/tree/Modeling)
* [Programming](https://github.com/VRR-Production/TidyTrainers/tree/Programming)
* [UIDesign](https://github.com/VRR-Production/TidyTrainers/tree/UIDesign)
* [SoundFX](https://github.com/VRR-Production/TidyTrainers/tree/SoundFX)
***
## Saving & Accessing the Main Project: Zipping at 4:00pm (Tuesdays)
**Tuesdays:**
_I'll start zipping up progress made to the project during class by 4:00pm. Zipping and distributing the latest project can take anywhere between 15 - 60 minutes._
_The latest zip will then be placed into the instructor's drive, and the previous week's project will be removed. Peers may take a copy if they so choose, although I don't expect them to require the newest project to accomplish their assigned assets._
~~_I'll have a test project with the bare minimum content available on GitHub that still retains the asset hierarchy -- thus hopefully reducing some organization time. So long as their assets are being placed in their designated spots in the test project, they should also be imported in those same folders when I attempt to (re-)implement them to the main project._~~
 >11-05-18: This portion of the section is outdated. It's been expressed that the main project as a whole is preferred each week rather than smaller pieces on a need-as-necessary basis. The test project is still available in GitHub, but has been voiced to be less preferred than the most up-to-date project. Feel free to re-evaluation how assets are received and processed, but this section will remain here (striked out), as reference.

~~>Less content, particularly assets not relevant to a programmer's particular assignment, is intended to reduce download time and reduce clutter that may otherwise confuse the team mate.~~

~~Absolutely necessary content included in the test project:~~

~~* a textured one-bedroom-deluxe blueprint (framework; no furniture or smaller objects)~~

~~* Oculus Virtual Reality files (OVR)~~

~~* Virtual Reality Tool Kit files (VRTK)~~

~~_If they require certain assets, they will be available through GitHub in the Programming branch as prefabs. This way they only take what they need and don't have to sift through a bloated scene and asset hierarchy._~~

**Wednesdays:**
_Additionally, I will push the zipped project at home Wednesday mornings. It typically takes 2-6 hours to push, but they should be available sometime before Wednesday evening just in case someone wasn't able to take a copy home at the end of class on Tuesday. A notice will be posted in the Programming channel in Discord._
***
## Weekend Visual Updates
_Visual update reports will then be recorded in some fashion (.jpg, .gif, .mp4, etc) and shared through Discord (general channel) over the weekend (day dependent on that week's workload)._
***
## Sprints & Deliverables: Demonstrating Progress to Client
_A zipped deliverable package will be available at the end of every 2-week sprint. The packages will consist of a parent folder (Sprint#) that contains the following:_
* a folder entitled mmddyy_Demo_R#
* a folder entitled GameProduction_TidyTrainers_Data (required for .exe)
* a folder entitled Mono (required for .exe)
* an executable file called GameProduction_TidyTrainers.exe
* an executable file called UnityCrashHandler64.exe
* a dynamic link library file called UnityPlayer.dll (required for .exe)

Deliverable Only:
* a folder entitled Screenshots (with 5+ images)
* a folder entitled Footage (with 1+ videos)
>Deliverables: Nov 5, Dec 11

The Unity Project will be delivered separately.
***
## BUGS 
_Assets may occasionally conflict or misbehave with other assets they didn't account for or expect. Active issues are noted on the following page:_

~~> [Programming: Known Bugs & Fixes](https://github.com/VRR-Production/TidyTrainers/wiki/Programming:-Known-Bugs-&-Fixes)~~
>11-05-18: Bugs page outdated. Use [Issues](https://github.com/VRR-Production/TidyTrainers/issues) page instead

***
**Additional Miscellaneous Notes:**
* I try not to engage in conversations about the project after 6:00pm. I make exceptions for the group calls, but if you have a question regarding the project, I'll likely respond the next morning. 
* Excluding the class session, I mostly spend the first half of the week planning and preparing for upcoming deadlines and expectations. This includes checking if Trello objectives are completed and up-to-date, reviewing and re-visiting documentation and resources provided by client, re-viewing VRTK documentation, and transferring new files onto my home computer.
* The second half of the week (Thursday onward) is spent implementing assets and contacting team mates via the necessary communication channels should I have any comments, questions, or concerns about collected content.
* I greatly appreciate when I receive Discord notifications regarding newly uploaded assets.
* I try to conclude weekly contributions by Sunday afternoons. I'll zip it over the weekend and bring a copy with me on Tuesday.
* Sunday 7:00, Programming Group Calls | Monday 6:00, UI Group Calls